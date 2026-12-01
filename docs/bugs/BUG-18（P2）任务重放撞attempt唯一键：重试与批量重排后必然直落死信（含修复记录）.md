# BUG-18（P2）任务重放撞 attempt 唯一键：重试/批量重排后必然直落死信

> 级别：P2（BUG-06 修复的重放功能对一切可重试任务实际失效）
> 环境：生产 39.96.13.112 @ 1.1.55，v3 新库；发现于 2026-12-01 BUG-01 充值后复验会话（同日修复）
> 关联：[BUG-06 修复记录](./BUG-06%20%E4%BF%AE%E5%A4%8D%E8%AE%B0%E5%BD%95.md)、[BUG-01~18 生产回归记录](./BUG-01~18%20%E7%94%9F%E4%BA%A7%E5%9B%9E%E5%BD%92%E8%AE%B0%E5%BD%95%EF%BC%881.1.55%E2%86%921.1.56%EF%BC%8C2026-12-01%EF%BC%89.md) §2 第二轮——首轮回归"真实重排未执行"挂账，本次执行即暴露本缺陷

## 1 现象（生产实测）

智谱 embedding 充值（换 key）后，用 `POST /api/v1/tasks/retry-batch`（`dry_run=false`）重放 4 条
dead_letter embedding 任务（1bb10bce / 9135720f / b76c77ac / e777b139）：

- 接口层完全正常：`matched=4, requeued=4, skipped=0`，死信数瞬时归零，`attempt_count` 清零——
  **BUG-06 的重排 SQL 语义本身没有问题**；
- 但重放后任务在 **11~18 毫秒**内全部回到 dead_letter（对照组：新提交的冒烟 embed 任务同 key
  235ms 真调用成功出 1024 维向量——排除 key/余额因素）；
- 任务无新增 attempt 行、无 result；`llm_service.log` 每任务 2~3 条
  `Safety-net fail for task …` + 异常栈：
  ```
  psycopg.errors.UniqueViolation: duplicate key value violates unique constraint
  "agent_llm_attempts_task_id_attempt_no_key"
  DETAIL:  Key (task_id, attempt_no)=(…, 2) already exists.
  ```
- `max_attempts=3` 的任务退避后重来两轮、`max_attempts=2` 的两轮——重试次数被"空转"烧光，
  最终 `attempt_count` 恰好回到旧值（2/3）落死信。

## 2 复现（确定性，100%）

前置：任一 `failed`/`dead_letter`/`cancelled` 任务（按定义必有 ≥1 条历史 attempt 行）。

1. `POST /api/v1/tasks/{task_id}/retry` 或 `POST /api/v1/tasks/retry-batch`（`dry_run=false`）；
2. 等待 worker 认领（秒级）；
3. 任务回到 dead_letter，日志出现上述 UniqueViolation 栈。

## 3 根因

两个重试端点重排时 `attempt_count=0` 但**不删历史 `agent_llm_attempts` 行**；worker 执行侧
`attempt_no = attempt_count + 1`（`llm_service/runtime/worker.py:224`）从 1 重新编起，
`INSERT INTO agent_llm_attempts (…, attempt_no, …)`（worker.py:228，chat/rerank/embedding
三类执行器同构）撞 `(task_id, attempt_no)` 唯一键 → 异常冒泡到 `_execute_task` 的安全网
`_mgr.fail("worker_error")`（worker.py:145-152）→ 每次"执行"烧掉一次重试次数 → 耗尽回死信。

**为何 BUG-06 单测没抓住**：`test_retry_batch.py` 用 Fake DB 只锁定重排 SQL 的字段语义
（queued / attempt_count=0 / 清三时间戳），从未在带历史 attempt 行的库上**重新执行**重放后的
任务——契约测试管不到"重排之后 worker 能不能跑"这一跳。此前生产回归也只做了 `dry_run`
预览与筛选 400（回归记录 §1 BUG-06 行），真实重排一直挂账。

**不受影响的路径**：`LeaseRecovery`（worker.py:494-522）走 `_mgr.fail()` 递增
`attempt_count`，attempt_no 只会前进，不重置不回绕——崩溃恢复无此问题。唯一病灶是两个
手工重试端点（`llm_service/api/tasks.py` 的 `retry_task` 与 `retry_batch_tasks`）。

## 4 修复（2026-12-01，同日实施）

两个端点的重排 UPDATE 与**删除历史 attempt 行**放进同一事务（同一连接）：

| 文件 | 改动 |
|---|---|
| `llm_service/api/tasks.py` | `retry_task`：UPDATE + `DELETE FROM agent_llm_attempts WHERE task_id = %s` 同事务；`retry_batch_tasks`：守卫 UPDATE `RETURNING id` 命中后 `DELETE … WHERE task_id = ANY(%s)` 同事务——**只清真正重排成功的任务**，圈定后漂移到 running 的任务保留自身 attempt 记录 |
| `llm_service/tests/test_retry_batch.py` | Fake 连接分派 DELETE；dry_run 断言不清行；真实重排断言 DELETE 只圈 RETURNING 命中者；新增 BUG-18 回归锚 `test_real_run_clears_historical_attempts_for_requeued_tasks` |
| `llm_service/tests/test_retry_task.py` | 新建：单任务重试 UPDATE/DELETE 同事务、非可重试 400 不动库、404 |

事务正确性：UPDATE 对重排任务行持锁至提交，worker 的 claim（对同一行的 UPDATE）必然阻塞
到提交后，DELETE 先于任何新 attempt INSERT 执行——无竞态。事件表
（`agent_llm_events`）不动，完整历史仍可审计；可重试任务按定义无成功 result 行，无需清理。

## 5 验证

- 单测：`python -m pytest llm_service/tests -q` → **157 passed + 5 既有 skip**
  （基线 153+5，新增 4 例全过：批量清行锚 1 + 单任务 3）。
- **生产复验（2026-12-01，1.1.56 apply 后）**：重放 4 条死信语料——
  `9135720f / b76c77ac / e777b139` 即刻 `succeeded`（attempt=1、向量 1024 维、
  旧 1113 attempt 行已清）；`1bb10bce`（generic 域）首轮仍回死信但**性质已从"撞键秒死"
  变为真实业务失败**（3 次新 attempt 均为 59~102ms 真调用、部署后零 Safety-net 日志），
  定性为 generic 域覆盖内联旧 key 所属账户无余额（与全局新 key 指纹不一致，embedding+
  rerank 两段同源）——按运维决策删除 `llm_service.domains/generic.yaml` 的
  embedding/rerank 段回落全局（备份服务器 `/root/generic.yaml.bak-20261201`），
  `reload-config` 热生效后再次重放 `succeeded`（3 条 1024 维向量）。**死信最终清零，
  BUG-06 真实重放闭环**。

## 6 相关文件（行号按修复后 master）

| 文件 | 位置 | 说明 |
|---|---|---|
| `llm_service/api/tasks.py` | `retry_task` / `retry_batch_tasks` | 修复点：同事务 DELETE 历史 attempt 行 |
| `llm_service/runtime/worker.py:224-233` | `attempt_no = attempt_count + 1` + INSERT | 撞键现场（三类执行器共用的编号约定） |
| `llm_service/runtime/worker.py:145-152` | 安全网 fail | 把 UniqueViolation 吞成"烧一次重试"的放大器 |
| `llm_service/runtime/task_manager.py:126-153` | `fail()` 的 attempt_count 递增 | LeaseRecovery 安全的原因（对照） |
| `llm_service/pg_schema.py` | `agent_llm_attempts_task_id_attempt_no_key` | 唯一约束（守正确性的那条，不该动） |
