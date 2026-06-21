# ADR-0004：控制器独立安装于目标仓库之外

- 状态：已接受
- 日期：2026-06-21

## 背景

从任务 worktree 执行 `node ./scripts/cc-cx.mjs` 会先运行任务分支可修改的代码，再尝试验证控制代码来自可信提交，形成启动信任循环。

## 决策

- `cc-cx-collab` 发布为一次性 Node.js CLI 包，命令名为 `cc-cx`。
- 控制器安装在目标仓库之外，版本明确固定。
- 控制代码、prompt、6 个 Schema 和校验器随控制器包发布。
- 目标仓库只持有 `.cc-cx/config.json`、任务请求和长期归档。
- `contract_commit` 只锁定目标仓库配置，不再作为控制代码或 Schema 来源。
- 归档和工作流结果记录 `controller_version`、`protocol_version`。

## 后果

- 当前任务不能通过修改脚本、prompt 或 Schema 改变当前审查。
- CLI 需要 `--repo` 指定目标仓库。
- 控制器升级和项目协议迁移必须显式进行；不自动使用“最新版本”。
- 同一用户权限下的恶意本地进程仍可修改安装目录；本决策隔离目标仓库输入，不构成 OS 级安全沙箱。

## 被否决方案

- 从任务 worktree 直接运行控制器：存在启动信任漏洞。
- 临时创建默认分支 worktree 后运行：仍需可信外部 bootstrap，流程更复杂。

