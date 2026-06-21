# 工作流状态机规格

## 公开入口

唯一公开命令：

```zsh
cc-cx run \
  --repo /absolute/path/to/target-project \
  --branch <task-branch> \
  --base-branch <default-branch> \
  --remote origin \
  --task-id <task-id> \
  --max-minutes 20
```

前台 cc 和用户不得直接调用内部模块：

- 包内 review 模块：单轮审查。
- 包内 integrate 模块：验证、归档、集成和清理。
- 包内 JSON validator：Schema 校验。

stdout 只允许输出符合控制器包 `schemas/workflow-result.schema.json` 的一个最终 JSON；进度和诊断写入 stderr。

所有公开输入必须先通过 `docs/specs/input-and-safety.md`。输入校验失败停留在 `preflight`，不得调用审查或集成模块。

preflight 必须确认项目配置声明 `trust_mode: trusted_task_code`。本流程不得用于操作者无法确认来源的任务代码。

## 状态机

```text
preflight
  -> review
     -> awaiting_changes
     -> integration
        -> remote_verification
           -> cleanup
              -> complete
        -> manual_attention
  -> manual_attention
```

稳定阶段：

| stage | 含义 | 允许动作 |
|---|---|---|
| `preflight` | 环境、输入、可信契约与配置检查 | 不修改远程 |
| `review` | 发现/复用轮次或调用 cx | 只允许创建评审分支 |
| `awaiting_changes` | 存在阻塞问题 | 返回 cc 修复 |
| `integration` | 验证、归档和 squash | 不删除远程分支 |
| `remote_verification` | 默认分支 push 后确认远程事实 | 禁止重复合并 |
| `cleanup` | 默认分支及归档已确认 | 只删除精确临时分支 |
| `complete` | 合并和清理完成 | 无 |
| `manual_attention` | 远程事实冲突或不确定 | 禁止自动修改远程 |

## 终态与退出码

| status | 退出码 | 含义 |
|---|---:|---|
| `merged` | 0 | 已合并、归档已验证、清理完成 |
| `failed` | 1 | 默认分支更新前失败，可修复后安全重试 |
| `changes_requested` | 2 | cc 修复并 push 新提交后重试 |
| `merged_cleanup_pending` | 3 | 已合并，只有精确分支清理待重试 |
| `manual_attention` | 4 | 默认分支状态不确定或远程事实冲突 |

## 自动轮次发现

远程 `refs/heads/review/<task-id>/` 是轮次事实来源，格式为：

```text
review/<task-id>/<round>-<reviewed-sha-short>
```

规则：

1. 无评审分支时下一轮为 1。
2. 当前 `reviewed_commit` 已有通过完整性校验的结果时复用，不调用 cx。
3. 当前提交尚未评审时，下一轮为最大有效轮次加 1。
4. 轮次必须从 1 连续递增，最大为 5。
5. 格式错误、缺口、同轮不同 SHA 或超过上限时进入 `manual_attention`。
6. 并发进程争抢同一分支时不 force push；失败方重新 fetch，合法则复用，否则进入 `manual_attention`。

## 幂等恢复

每次启动先恢复远程事实：

1. 默认分支已有合法 `.cc-cx/reviews/<task-id>/task.json`：视为已合并，不得再次 squash，只验证和清理。
2. 当前任务 SHA 已有评审：复用决策。
3. 默认分支 push 结果未知：重新 fetch 并校验归档；确认未合并后才能重建集成 worktree。
4. 部分清理成功：只重试 `pending_cleanup_branches` 中仍存在且属于该任务的分支。
5. 远程事实矛盾或归档损坏：返回 4，不猜测。

本地 state 文件和会话内存不能成为恢复依据。

## 模块职责

`cc-cx` bin：预检、可信配置、恢复、轮次、状态机、内部模块编排、最终 Schema 输出。

包内 review 模块：锁定 SHA、调用 cx、生成单轮产物、推送不可变评审分支。

包内 integrate 模块：三阶段门禁、归档、隔离 squash、默认分支 push、远程确认和清理。

## 超时和进程

- 总超时由 `--max-minutes` 控制，内部命令还受配置级超时约束。
- Codex 使用独立 POSIX 进程组。
- 超时先发送 `SIGTERM`，宽限期后发送 `SIGKILL`，等待进程退出后再清理。
- 临时目录清理前必须确认 realpath 位于本轮 `os.tmpdir()` 根目录下。
