# 配置、Schema 与验证规格

## 可信来源

每轮 fetch 后锁定：

```text
contract_commit = remote/default-branch
```

从 `contract_commit` 只读取：

- `.cc-cx/config.json`

控制代码、prompt、6 个 Schema、校验器和锁定依赖来自固定版本控制器包，不能从目标仓库读取。

任务若修改这些文件，新版本只在合并后用于后续任务。

## 项目配置

`.cc-cx/config.json` 以控制器包 `schemas/config.schema.json` 为唯一字段定义。它必须包含：

- 与控制器兼容的 `protocol_version`。
- `trust_mode: trusted_task_code`。
- 非空 `validation.pre_squash` 命令数组。
- 非空 `validation.post_squash` 命令数组。
- 一个 `archive_scan` 命令。

命令只允许 `id`、`executable`、`args[]` 和 `timeout_seconds`。禁止 shell 字符串、管道、重定向和命令替换。

固定 cwd：

| 阶段 | cwd |
|---|---|
| pre-squash | detached `reviewed_commit` worktree |
| archive scan | 当前任务归档根目录 |
| post-squash | 集成 worktree |

所有命令以 `spawn(executable, args, { shell: false })` 执行。缺失、不可执行、超时、信号终止或非零退出均 fail-closed。

验证命令以当前用户权限执行，只允许用于当前用户和 cc 控制的可信任务分支。最小环境 allowlist 仅降低意外凭据暴露，不构成文件系统或网络隔离。

CLI、argv、cwd 和路径安全规则见 `docs/specs/input-and-safety.md`。

## Schema 清单

| 文件 | 权威数据 |
|---|---|
| `cx-review-output.schema.json` | cx 原始结果 |
| `review-record.schema.json` | 单轮规范化结果 |
| `task-archive.schema.json` | 任务归档索引 |
| `validation-record.schema.json` | 三阶段验证证据 |
| `workflow-result.schema.json` | 总控终态 stdout |
| `config.schema.json` | 项目门禁配置 |

共享约束：顶层 `additionalProperties: false`；派生记录 `schema_version: 1`；归档记录包含 `controller_version` 和 `protocol_version`；Git SHA 支持 40/64 位小写十六进制；时间为 UTC date-time；仓库路径为无 `.`/`..` 的 `/` 相对路径。

字段结构以控制器包 `schemas/` 中实际 JSON Schema 为唯一事实来源，本规格不复制字段清单。

## Ajv 校验器

- 使用锁定的 Ajv 8 和 `ajv-formats`。
- 安装阶段执行 `npm ci`，运行时禁止临时下载依赖。
- 校验器是控制器包内部模块，不作为目标仓库公开命令。
- 退出码：0 通过；1 数据不匹配；2 Schema、文件或校验器错误。
- Schema 通过后仍执行 Git 关系、轮次、路径存在性和跨字段语义校验。

## 验证记录

`final-validation.json` 必须记录：

- pre-squash、archive-scan、post-squash 三阶段。
- 每个命令的 ID、executable、args、状态、退出码、开始/结束时间、耗时和脱敏摘要。
- 只有全部命令退出 0 时 overall status 才为 passed。

完整 stdout/stderr 只保存在临时目录。`final-validation.md` 从 JSON 生成。

`REVIEW_REQUEST.md` 中的 `not run` 只描述审查前证据，不可替代最终门禁。

## 环境预检

首次实施和环境迁移时验证 git、node、npm、codex、Node engines、`npm ci` 和 Codex 认证。每次工作流运行还必须预检配置中的全部 executable。
