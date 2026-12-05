# agentstore-oss · 五问（full 级）2026-12-04

题面：`python3 scripts/five_questions.py prompt --project agentstore-oss`（唯一载体 `.agent-memory/prompts/five-questions.md`）。
审计为主，未改项目功能代码。全部命令在 `cd '/home/liuzewen/F:\deepseek/agentstore-oss'` 下执行。

工作区事实（本机 Python 3.12.3 / pytest 7.4.4）：

```
$ python3 -m pytest -q
..................................................................       [100%]
66 passed in 4.73s
$ cat agentstore/*.py | wc -l
1377
```

---

## 第 1 节：性能 ×100 —— 不采纳（实测 11.8×，100× 需改调用契约）

**理由**：基线已测；profile 显示 73% 时间在 SQLite 每行一次 `commit` 的 fsync 上，提交合并实测端到端 **11.8×**（不是 100×），再往上必须把「单次调用即落账」的语义换成批量 API。

基线（3 次取中位，n=1500 次 `Runtime.execute`，文件库 WAL）：

```
$ python3 /tmp/fq/bench_stable.py
n=1500 runs=['1.957s', '1.539s', '1.325s'] median=1.539s -> 975 calls/s, 1.026 ms/call, 58,485 calls/min
```

瓶颈（cProfile，400 次调用共 1.191s）：

```
$ python3 /tmp/fq/bench_agentstore.py 1500
BASELINE runtime.execute: n=1500 total=2.540s  590 calls/s  1.694 ms/call
  400    0.015    0.000    0.928    0.002 agentstore/meter.py:181(record)
  400    0.874    0.002    0.874    0.002 {method 'commit' of 'sqlite3.Connection' objects}
   800    0.008    0.000    0.039    0.002 agentstore/meter.py:200(replay)
```

`commit` 占 0.874/1.191 = **73.4%**（`agentstore/meter.py:198-199` 每次 `record` 都 `conn.commit()`）。

候选改动的实测上限（不改项目，用连接代理把 commit 合并，见 `/tmp/fq/bench_batched.py`）：

```
$ python3 /tmp/fq/bench_batched.py
baseline commit-per-row   : 1.740s  862/s
group commit every   10  : 0.474s  3,163/s  speedup=3.7x
group commit every  100  : 0.154s  9,713/s  speedup=11.3x
group commit every 1000  : 0.148s  10,165/s  speedup=11.8x
```

纯 SQLite 插入路径的天花板（同 schema，逐行 commit vs 单事务）：

```
SQLITE row-commit: n=1500 1.160s (1,293/s) | single-tx: 0.009s (169,043/s) | speedup=130.7x
```

结论：**分界点在插入层（130.7×）与端到端（11.8×）之间**；剩余瓶颈是每次调用的 2 次 `replay` 查询（profile 里 800 次/400 次调用，`agentstore/runtime.py:84-90` 与 `agentstore/meter.py:189` 各查一次）、JSON 指纹与 `_load` 反序列化。100× 只能在「批量执行/批量落账」的新 API 下达到，且要放弃「成功即持久」的逐笔耐久性（group commit 的回滚点是崩溃丢最后一批）。

## 第 2 节：删一半代码保功能 —— 不采纳（可删死代码仅 2 行 = 0.15%）

**理由**：AST 全仓引用扫描只找到 2 行真死代码；1377 行包里没有 50% 的冗余可删，硬删必然伤功能面。

```
$ python3 /tmp/fq/unused_probe.py
UNREF registry.py:147-148 Registry.require_upgrade (2 lines)
TOTAL_UNREF_LINES=2
```

仓库里确实有 1377 行可删的**重复**：`build/lib/agentstore/*.py` 与源码逐字节相同（`diff -q agentstore/meter.py build/lib/agentstore/meter.py` → `diff rc=0`，9 个文件全同）。删它不减任何功能，但也不减源码维护面——按题面「保留所有功能」的口径，这不算完成第 2 条；列入待办（构建产物不该入库）。

功能面证据（删任何东西的前置）：`66 passed in 4.73s`，测试 9 个文件 66 例（`grep -c '^def test' tests/*.py`：6+2+10+7+9+12+3+6+11=66）。逐类可删项清点：死代码 2 行（上）；重复代码 = build 快照（产物）；过度抽象：`intake.py` 224 行是 MCP 清单审查器，独立 CLI 入口在用（`agentstore/cli.py` 无引用，但 `scripts/fetch_mcp_servers.py` 与 README 审查表在用，删了功能就少一块）→ 不可删。

## 第 3 节：边界与逻辑漏洞 —— 采纳（3 个真漏洞，均可复现，2 个未修）

按输入域 / 并发 / 失败注入 / 资源上限 / 时序 / 权限 六类扫。命令：`python3 /tmp/fq/holes_agentstore.py`、`python3 /tmp/fq/holes_race.py`。

**H1（真漏洞，未修）`Ledger.statement()` 不对 fee_pct 做范围校验，可产出负分成。**
CLI 层做了 0..100 校验（`agentstore/cli.py:80-87`），库层没有；README 示范的正是库层直调。

```
H1 fee_pct=150: gross=5 platform=7 developer=-2 -> REPRO negative developer
H1b fee_pct=-20: platform=-1 developer=6
```

`agentstore/meter.py:215-233`（无 `0 <= fee_pct <= 100` 断言）。修法：入口处一行断言 + 2 个测试；未修原因：本轮审计不改功能代码（改动会改变公开 API 的异常面），列入待办并已给复现。

**H2（真漏洞，未修）`statement()` 返回的 `Statement.fee_pct` 恒为 20，与实际分成比例不一致 → 账单表头写错。**

```
H4 statement(fee_pct=30): st.fee_pct= 20  platform= 1  developer= 4  header_says= 合计应付 **$0.05**（平台抽成 20%）
```

`agentstore/meter.py:220` `st = Statement(buyer=buyer)` 从没写入 `fee_pct`，而 `issue_statement` 在 `:254` 才补写；直接调 `statement()` 的用户拿到「按 30% 分账、打印 20%」的账单。修法：`Statement(buyer=buyer, fee_pct=fee_pct)` 一行。

**H3（真漏洞，未修，最严重）多 worker 同键并发：handler 被执行两次，其中一个 worker 抛裸 `IntegrityError`。**
`record()` 是「先 `replay()` 查、再 `INSERT`」的 TOCTOU（`agentstore/meter.py:189-199`），主键 `(buyer, request_id)` 只在插入时才拦；`Runtime.execute`（`agentstore/runtime.py:136`）不捕 `sqlite3.IntegrityError`。

```
$ python3 /tmp/fq/holes_race.py
exceptions=['IntegrityError: UNIQUE constraint failed: usage.buyer, usage.request_id']
results=[(True, False, '')]
usage_rows=1 handler_executions=2
```

这正是 `meter.py:18-21` 注释声称要防的场景（「重启 / 多副本 / 换 worker 后同一 request_id 会重跑 handler」）。修法：`INSERT ... ON CONFLICT DO NOTHING` 后回读，或 `record` 里捕 `IntegrityError` 转 `replay()`；再由 `Runtime` 把该分支变成 `duplicate=True`。

**已查无命中的类（判据）**：
- 权限：`KNOWN_PERMISSIONS` 白名单 + `needs ⊆ permissions`（`agentstore/manifest.py:79-87`）；用 `granted` 越权安装被 `registry.py:126-128` 拒——测试 `test_borrowed_integrity.py` 覆盖，绿。
- 价格：`Pricing.validate` 拒 0/负价（`agentstore/manifest.py:36-45`），`price()` 对 per_token 用向上取整（`meter.py:177`）——读码确认，测试 `test_store.py:106` 绿。
- 资源上限/时序：无网络/线程池/文件句柄，越界面只有 `units`（见下）。
- 输入域残余：handler 返回负 `units` 会原样入库（`units=-5` → `usage` 行 `(-5, 5)`，`charged_cents` 仍 5，`runtime.py:123-139`）；不影响 per_call 计费但会污染 `SUM(units)` 报表 → 待办（一行 `max(units, 0)` 或断言）。

## 第 4 节：无限时间重审方案 —— 采纳（3 条方案层改动，1 条最贵决定）

**最贵的决定：把「计费权威」放在逐笔 `commit` 的 SQLite 行上。** 代价已量化：1.026 ms/call 里 73% 是 fsync（第 1 节 profile），且它并没换来真正的并发正确性（第 3 节 H3：多 worker 仍双执行）。即「付了耐久性的钱，没买到并发的保险」。

如果今天重做：
1. **记账改成 append-only 事件 + 批量刷盘**：`INSERT` 进无索引的 `usage_log`，每 N 毫秒/每 M 行 flush 一次，`(buyer, request_id)` 的唯一性由 flush 时 `INSERT OR IGNORE` + 回读裁决；单笔调用延迟从 1.03ms 降到 ~0.1ms（第 1 节 batch=100 实测 9,713/s），崩溃丢最后一批由 WAL checkpoint + 对账任务兜底。迁移成本：`statement()` 读路径不变（同一视图），回滚点 = 保留旧 `record()` 开关。
2. **幂等判定只查一次**：现在 `Runtime.execute` 查 `ledger.replay`、`record` 再查一次（800 次/400 调用）。改成 `record` 返回 `(created|replayed)` 单一裁决，省掉一次往返。
3. **权限与版本快照**：`installs` 只存 version 字符串，执行时 `registry.get()` 现查并 `_load` JSON（0.067s/400 次）；可在安装时把 digest+manifest 快照进 `installs`，执行期零反序列化。回滚：保留 `get()` 路径。

与第 1/2 条交叉：方案 1 会让第 1 节的「100×」从 11.8× 提到接近插入层上限（130×，因为整条链路只剩内存操作），但**逐笔持久性语义变了**，必须写进 README 而不是偷偷换；方案 2/3 不影响第 2 条（行数大体不变）。

## 第 5 节：顶级工程师打磨 —— 采纳（5 项有判据的差距）

| # | 现状证据 | 改法 | 验证 |
|---|---|---|---|
| 1 | 库层 `statement(fee_pct=150)` 出负分成（第 3 节 H1，`meter.py:215`） | 入口断言 `0<=fee_pct<=100` | 新增 2 例 pytest（150/-20 均 raise），全绿 |
| 2 | `statement()` 返回 `fee_pct=20` 与实际分账不符（第 3 节 H2，`meter.py:220`） | 构造时传 `fee_pct` | 断言 `st.fee_pct==30 and st.to_markdown(...)` 含 30% |
| 3 | 多 worker 同键双执行 + 裸 `IntegrityError`（第 3 节 H3，`meter.py:189-199`/`runtime.py:136`） | `INSERT OR IGNORE` + 回读转 replay | 双线程/双连接并发测试，断言 `handler_executions==1` |
| 4 | 1377 行 `build/lib/agentstore/` 与源码逐字节重复（`diff rc=0`） | `.gitignore` 加 `build/` 并 `git rm -r --cached build` | `git status` 无 build 文件；`pip install -e .` 与 66 测试仍绿 |
| 5 | `Registry.require_upgrade` 全仓零引用（`registry.py:147-148`，AST 扫描） | 删除或加进公开 API 文档+测试 | 删除后 66 测试全绿 |

已具备、不需要动的好判据（给证据）：CI 四版本矩阵 + quickstart 真跑 + README 机检（`.github/workflows/ci.yml`）；README 数字机检能红能绿——`python3 scripts/check_readme.py --selftest` → `✓ selftest 全通过（9 例：6 条必红 + 3 条必绿）`，rc=0。

---

## 待办 / 未做

1. **未修 H1/H2/H3**（不改功能代码的审计约束）：H2 一行、H1 一行断言，H3 需 `ON CONFLICT` 改造 + 并发测试；均已在第 3 节给复现命令。
2. `build/` 构建产物入库（1377 行重复）→ 清出 git；`Registry.require_upgrade` 2 行零引用 → 删或补文档。
3. handler 负 `units` 入库（`runtime.py:123`）→ 加 `max(units,0)` 或断言；会污染 `SUM(units)`。
4. `meter.py:226` 的 `ROUND_HALF_UP` 实际等价向下取整（`int(Decimal('1.50').quantize(0.01))==1`）；与注释「余数归开发者」一致，但是误导性死配置 → 改成显式 `//` 或改名 `ROUND_FLOOR` 并补 5¢@30% 用例。
5. 性能第 1 条未达 100×：只到端到端 11.8×（group commit=1000）；100× 需批量 API，属方案层改动，本轮不做。
6. 未测：多进程（真跨进程）并发、`vendor` 级压测、CPython 3.13 free-threading。

**一句话**：先把 H3（并发同键双执行）修掉——它是这套「幂等计费」最核心的承诺，且修法只有几行。
