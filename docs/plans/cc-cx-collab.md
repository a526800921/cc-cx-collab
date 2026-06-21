# CC-CX 协作实施计划

## 元数据

- 类型：总路线图
- 状态：计划中
- 上游决策：`docs/adr/0001-sync-review-architecture.md`、`docs/adr/0002-review-archive-and-auto-merge.md`、`docs/adr/0003-macos-node-runtime.md`、`docs/adr/0004-independent-controller-package.md`、`docs/adr/0005-trusted-task-code.md`
- 前置依赖：7 个专项规格和 6 个 JSON Schema
- 替代关系：替代根目录 `cc-cx-collab-plan.md`

## 目标与证据

建立前台可见的协作流程：cc 实现并 push 任务分支，可信总控同步调用只读 cx 审查；需要修改时返回 cc，批准后自动完成验证、归档、squash、远程确认和分支清理。

最终证据是一个至少包含两轮评审的小型真实任务，其默认分支同时包含业务改动、全部评审轮次和最终验证记录，且远程临时分支已清理。

## 范围

- 包含：Claude Code 用户级 skill、独立安装的 macOS Node.js CLI、zsh 入口、Codex 非交互审查、Git 分支协议、JSON Schema、验证门禁、评审归档、自动 squash、幂等恢复。
- 不包含：后台轮询、Webhook/CI 触发、PR 合并、普通 merge/rebase、cx 修改业务代码、Windows 专用实现、外部 PR/fork/第三方不可信代码。

## 不变量

- 角色、可信来源、审查 SHA、fail-closed 门禁和远程确认规则以 `docs/PLAN_MAP.md` 为准。
- 前台只调用固定版本的 `cc-cx run --repo <target>`；不执行目标任务分支中的控制脚本。
- stdout 只输出符合 `workflow-result.schema.json` 的最终 JSON，进度写入 stderr。
- 任何无法确认的远程状态都不得通过猜测继续自动合并。
- 第一版验证命令以当前用户权限执行，仅适用于 `trusted_task_code`；不宣称提供 OS 级隔离。

## 分阶段实施

| 阶段 | 计划 | 可交付结果 | 进入条件 |
|---|---|---|---|
| 0 | `docs/plans/00-foundation.md` | 可重复执行的包、Schema 和 Git 测试基线 | ADR/spec/Schema 已可用 |
| 1 | `docs/plans/01-review-mvp.md` | 手工调用 CLI 完成只读评审闭环 | 阶段 0 验收通过 |
| 2 | `docs/plans/02-integration-archive.md` | approved 后自动验证、归档、squash 和清理 | 阶段 1 试用结论已记录 |
| 3 | `docs/plans/03-recovery-hardening.md` | 异常、重复调用和并发下可安全恢复 | 阶段 2 验收通过 |
| 4 | `docs/plans/04-skill-distribution.md` | 用户通过 cc 需求对话驱动完整流程 | 阶段 3 验收通过 |

阶段 1 是第一个可用版本。完成后必须使用真实任务试运行，并将反馈作为阶段 2 的门禁；不得为了提前实现自动合并而跳过该验证。

各阶段只记录范围、实施顺序和验收证据。角色边界、字段、状态机及 Git 协议继续以 ADR、spec 和 Schema 为唯一事实来源。

## 公共契约与迁移

- 状态机和退出码：`docs/specs/workflow-state-machine.md`
- 审查和反馈：`docs/specs/review-protocol.md`
- 自动集成和归档：`docs/specs/integration-and-archive.md`
- 配置、Schema 和校验：`docs/specs/validation-and-config.md`
- CLI、Git 和路径安全：`docs/specs/input-and-safety.md`
- 控制器分发和信任边界：`docs/specs/controller-package.md`
- Claude Code 对话适配：`docs/specs/claude-code-skill.md`
- 字段结构的唯一事实来源：控制器包 `schemas/*.schema.json`

根目录旧计划不保留兼容副本，避免双重事实来源。后续语义变化必须先更新对应 ADR/spec/Schema，再同步本计划状态。

## 验证

- 自动化测试：待实现后由 `.cc-cx/config.json` 固定。
- 真实样本：至少两轮评审，其中第一轮 `changes_requested`、第二轮 `approved`。
- 回归范围：Schema、轮次恢复、并发 push、超时、完整性校验、三阶段门禁、归档、默认分支竞态、部分清理失败。

## 完成条件

- [ ] Step 0 fixture 在未实现状态失败，在完成实现后通过。
- [ ] 6 个 Schema 均有正反例并通过 Ajv 校验。
- [ ] 从 npm tarball 安装的控制器可运行，且不会加载目标任务分支中的同名脚本、Schema 或 prompt。
- [ ] `cc-cx-workflow` skill 只负责编排 cc 和控制器，不复制或绕过控制器状态机。
- [ ] skill 对退出码 0/1/2/3/4 的处理均有场景测试。
- [ ] cx 只读边界和评审提交白名单有自动化测试。
- [ ] `0/1/2/3/4` 五类终态及幂等恢复均有测试。
- [ ] 非法 CLI、ref、remote、路径穿越、symlink 和伪造删除分支均在任何远程修改前失败。
- [ ] 配置和归档明确记录 `trust_mode: trusted_task_code`，不可信来源会在 preflight 被拒绝或由操作者停止。
- [ ] pre-squash、archive scan、post-squash 任一失败都会阻止合并。
- [ ] 真实任务的全部评审轮次和验证证据进入默认分支。
- [ ] 默认分支远程验证完成后，任务和评审分支被删除。
- [ ] `PLAN_MAP.md`、spec、Schema、实现和验证证据保持同步。
- [ ] 剩余风险和后续工作已记录。
