# 计划地图

## 治理范围

本地图覆盖 CC-CX 同步审查、自动集成、评审归档和跨阶段验证。目标是让前台 Claude Code（cc）拥有业务修改权，Codex（cx）在隔离工作区只读审查，并由可信 Node.js 总控执行协议校验、归档、squash 合并和清理。

不包含后台轮询、Webhook/CI 自动触发、PR 合并模式、cx 修改业务代码或向业务分支推送。

## 计划关系

| 计划 | 类型 | 状态 | 前置依赖 | 替代/冲突 | 重叠修改点 |
|---|---|---|---|---|---|
| `docs/plans/cc-cx-collab.md` | 总路线图 | 计划中 | 5 个 ADR、7 个专项规格 | 替代根目录 `cc-cx-collab-plan.md` | 汇总以下 5 个阶段，不承载重复契约 |
| `docs/plans/00-foundation.md` | 构造计划 | 计划中 | ADR、spec、现有 Schema | 无 | npm 包、Schema、Git fixture、测试基线 |
| `docs/plans/01-review-mvp.md` | 构造计划 | 草案 | 阶段 0 | 无 | CLI、审查范围、Codex 调用、评审分支 |
| `docs/plans/02-integration-archive.md` | 构造计划 | 草案 | 阶段 1 | 无 | 验证门禁、归档、squash、推送、清理 |
| `docs/plans/03-recovery-hardening.md` | 构造计划 | 草案 | 阶段 2 | 无 | 状态机、幂等、安全校验、故障恢复 |
| `docs/plans/04-skill-distribution.md` | 构造计划 | 草案 | 阶段 3 | 无 | npm 分发、Claude Code skill、真实 E2E |

状态统一使用：`草案`、`计划中`、`实施中`、`已完成`、`已替代`、`已废弃`。

## 约束文档

| 文档 | 职责 |
|---|---|
| `docs/adr/0001-sync-review-architecture.md` | 同步调用、角色与隔离决策 |
| `docs/adr/0002-review-archive-and-auto-merge.md` | 独立评审分支、归档、自动 squash 与清理决策 |
| `docs/adr/0003-macos-node-runtime.md` | macOS、zsh 入口、Node.js 核心实现决策 |
| `docs/adr/0004-independent-controller-package.md` | 控制器独立安装及启动信任边界 |
| `docs/adr/0005-trusted-task-code.md` | 第一版可信任务代码威胁模型 |
| `docs/specs/workflow-state-machine.md` | 总控状态机、退出码、轮次发现与幂等恢复 |
| `docs/specs/review-protocol.md` | 单轮审查、Git 完整性和反馈协议 |
| `docs/specs/integration-and-archive.md` | 验证、归档、squash、远程确认与分支清理 |
| `docs/specs/validation-and-config.md` | 可信配置、6 个 Schema 和 Ajv 校验 |
| `docs/specs/input-and-safety.md` | CLI、Git ref、remote、路径边界和精确删除安全规则 |
| `docs/specs/controller-package.md` | npm CLI 包、安装、版本和目标仓库边界 |
| `docs/specs/claude-code-skill.md` | 用户需求、cc 实现循环和控制器退出码适配 |

## 推荐实施顺序

1. 阶段 0：建立 npm 包、Schema 校验、Git fixture 和失败基线。
2. 阶段 1：交付只读评审 MVP，先验证 `cc push → cx review → cc 查看结果`。
3. 阶段 2：加入自动集成、评审归档和验证后的精确分支清理。
4. 阶段 3：补齐幂等恢复、并发、异常状态和输入安全测试。
5. 阶段 4：完成固定版本分发、用户级 skill 和真实两轮端到端验证。

阶段必须按顺序通过验收门禁。阶段 1 完成后先进行实际试用；若运行反馈改变协议、状态语义或安全边界，先同步 ADR/spec/Schema 和本地图，再进入阶段 2。

## 不变量

- cc 是唯一业务代码修改者；cx 不修改仓库、不提交、不推送。
- cx 不监听 Git；每轮审查由前台 cc push 后同步触发。
- 审查范围固定为 `base_commit..reviewed_commit`，评审结果必须绑定精确 SHA。
- 控制代码、prompt 和 Schema 来自固定版本控制器包；`contract_commit` 只锁定目标仓库配置。
- 合并前后验证和归档扫描必须 fail-closed。
- 默认分支只允许 fast-forward push，禁止 force push。
- 只有远程默认分支和归档验证完成后才能删除任务及评审分支。
- 所有外部输入必须先通过 `docs/specs/input-and-safety.md`，校验失败不得修改远程或工作区。
- 第一版只支持 `trusted_task_code`，不得用于外部或其他不可信贡献。

## 变更记录

| 日期 | 变化 | 影响的计划 | 处理结果 |
|---|---|---|---|
| 2026-06-21 | 将 897 行单文件拆分为计划、ADR、spec 和 Schema | `docs/plans/cc-cx-collab.md` | 根计划作为唯一实施索引，详细契约下沉 |
| 2026-06-21 | 控制器改为目标仓库外独立安装的 Node CLI | `docs/plans/cc-cx-collab.md` | 新增 ADR-0004 和控制器包规格，Schema 迁入包根目录 |
| 2026-06-21 | 明确第一版任务代码信任模型 | `docs/plans/cc-cx-collab.md` | 新增 ADR-0005，限制为当前用户和 cc 控制的分支 |
| 2026-06-21 | 将一次性实施拆为 5 个可独立验收阶段 | `docs/plans/00-foundation.md` 至 `04-skill-distribution.md` | 总计划改为路线图，阶段 1 后设置真实试用反馈门禁 |
