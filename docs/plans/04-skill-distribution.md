# 阶段 4：Claude Code Skill 与分发

## 元数据

- 类型：构造计划
- 状态：草案
- 上游决策：ADR-0003、ADR-0004、Claude Code skill 和控制器包 spec
- 前置依赖：`docs/plans/03-recovery-hardening.md`
- 后续阶段：无

## 目标与证据

将已稳定的控制器封装为固定版本安装包和用户级 `cc-cx-workflow` skill，使用户只需向 cc 提需求即可完成实现、评审循环和最终集成。

## 范围

- 包含：npm tarball 安装验证、macOS Terminal/zsh 启动、用户级 skill、五类退出码适配、真实两轮端到端任务和使用文档。
- 不包含：目标仓库内 skill、后台 daemon、CI/Webhook、不可信外部贡献。

## 不变量

- skill 只负责编排，不复制状态机、Schema 校验或 Git 写入逻辑。
- 控制器、prompt 和 Schema 来自固定安装版本，不从任务分支加载。
- cc 仍是唯一业务代码修改者。

## Step 0：失败证据

1. 固定未安装控制器、各退出码和反馈读取场景。
2. 证明当前用户无法通过单一需求对话驱动完整流程。
3. 固定真实任务的两轮评审、归档和清理预期。

## 实施步骤

1. 从 npm tarball 验证独立安装和版本记录。
2. 按 `claude-code-skill.md` 创建并验证用户级 skill。
3. 覆盖退出码 0/1/2/3/4 的对话行为。
4. 在 macOS Terminal 默认 zsh 中执行真实两轮任务。
5. 同步安装、使用、故障处理和限制文档。

## 公共契约与迁移

skill 不新增协议字段。若交互需要新的机器状态，先在控制器状态机和 Schema 中定义，再由 skill 消费。

## 验证

- 自动化测试：tarball 安装、skill 静态验证、退出码场景和反馈读取完整性。
- 真实样本：第一轮 changes_requested、第二轮 approved，并完成归档与清理。
- 回归范围：安装边界、版本来源、对话编排、完整控制器流程。

## 完成条件

- [ ] 用户仅通过 cc 需求对话即可驱动完整流程。
- [ ] skill 不复制或绕过控制器状态机。
- [ ] macOS Terminal 默认 zsh 的真实两轮任务通过。
- [ ] 默认分支归档完整，远程临时分支已清理。
- [ ] `PLAN_MAP.md`、spec、Schema、实现、使用文档和验证证据同步完成。
