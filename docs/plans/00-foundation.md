# 阶段 0：测试骨架与协议基线

## 元数据

- 类型：构造计划
- 状态：计划中
- 上游决策：5 个 ADR、7 个专项规格、`schemas/*.schema.json`
- 前置依赖：无
- 后续阶段：`docs/plans/01-review-mvp.md`

## 目标与证据

建立可重复执行的 Node.js 包、Schema 校验和临时 Git 环境，使后续行为都能通过固定提交图和 fixture 验证，而不是依赖手工仓库状态。

## 范围

- 包含：`.nvmrc`、npm ESM CLI 骨架、锁文件、Ajv 校验器、Schema 正反例、bare remote、目标仓库 fixture、测试命令。
- 不包含：调用 cx、创建评审分支、自动合并、归档、skill。

## 不变量

- fixture 不得依赖真实业务仓库或真实远程。
- Schema 仍以包根目录 `schemas/` 为唯一字段事实来源。
- 测试固定提交关系和可观察结果，不依赖长期有效的行号或临时路径。

## Step 0：失败证据

1. 固定一个包含默认分支、任务分支和 bare remote 的最小场景。
2. 证明当前尚无可安装的 `cc-cx` 包、统一测试入口和可执行 Git fixture。
3. 固定后续预期的提交图、分支名、退出码和 JSON 样本。

## 实施步骤

1. 创建 npm 包和测试入口。
2. 为 6 个 Schema 添加正反例并接入 Ajv。
3. 创建可按测试隔离生成和销毁的 Git fixture。
4. 固定目标仓库 `.cc-cx/config.json` 的可信配置样本。

## 公共契约与迁移

本阶段不改变协议语义。若 fixture 暴露 Schema 与 spec 不一致，先修正对应事实来源并记录到 `PLAN_MAP.md`。

## 验证

- 自动化测试：由本阶段建立统一的 `npm test` 入口。
- 真实样本：不适用，使用隔离 Git fixture。
- 回归范围：Schema 解析、内部 `$ref`、Git 提交图、远程 refs、配置样本。

## 完成条件

- [ ] Step 0 在实现前失败、完成后通过。
- [ ] 6 个 Schema 均有正反例。
- [ ] Git fixture 可重复运行且不污染工作仓库。
- [ ] npm 包可从本地 tarball 安装并执行占位 CLI。
- [ ] 验证证据和剩余风险已同步到 `PLAN_MAP.md`。
