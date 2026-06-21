# 阶段 1：只读评审 MVP

## 元数据

- 类型：构造计划
- 状态：草案
- 上游决策：ADR-0001、ADR-0003、ADR-0004、ADR-0005
- 前置依赖：`docs/plans/00-foundation.md`
- 后续阶段：`docs/plans/02-integration-archive.md`

## 目标与证据

打通首个可用闭环：cc 推送任务分支后，操作者手工调用 `cc-cx run`，cx 只读审查精确提交范围，控制器推送不可变评审结果分支并返回终态。

## 范围

- 包含：CLI 参数、preflight、配置锁定、merge-base、只读 Codex 调用、原始输出校验、反馈文件生成、评审提交及推送、`approved`/`changes_requested`。
- 不包含：自动合并、默认分支归档、临时分支清理、并发恢复、Claude Code skill。

## 不变量

- cx 不修改、提交或推送仓库。
- 评审结果绑定精确 `reviewed_commit`、`contract_commit` 和 `base_commit`。
- 评审提交只有一个父提交，且只改变协议白名单文件。

## Step 0：失败证据

1. 使用阶段 0 fixture 表达一轮 approved 和一轮 changes_requested。
2. 在 review 模块不存在时固定失败结果。
3. 固定评审分支、提交父关系、文件白名单和输出 JSON 预期。

## 实施步骤

1. 实现输入校验和远程 SHA 锁定。
2. 通过 stdin 以只读、无审批、ephemeral 模式调用 Codex。
3. 校验 cx 原始 JSON，生成规范 JSON 与 Markdown。
4. 创建不可变评审提交并以 no-force 方式推送。
5. 输出机器可读终态，并提供读取反馈的精确 Git 命令路径。

## 公共契约与迁移

遵循 `review-protocol.md`、`input-and-safety.md` 和现有 Schema。本阶段不得通过删减字段形成临时协议分支。

## 验证

- 自动化测试：Schema、CLI、Git 完整性、Codex 子进程桩和评审分支集成测试。
- 真实样本：至少手工运行两轮评审；第一轮 changes_requested，第二轮 approved。
- 回归范围：SHA 锁定、白名单、超时、非零退出、无效 JSON、push 冲突。

## 完成条件

- [ ] 手工执行 CLI 可以完成两轮只读评审。
- [ ] cx 无仓库写权限，控制器是唯一 Git 写入者。
- [ ] 自动合并、归档和清理仍未启用。
- [ ] 真实试用反馈已记录，阶段 2 的进入条件已重新确认。
- [ ] 验证证据和剩余风险已同步到 `PLAN_MAP.md`。
