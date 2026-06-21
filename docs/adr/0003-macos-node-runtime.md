# ADR-0003：macOS + Node.js 核心运行时

- 状态：已接受
- 日期：2026-06-21

## 背景

目标环境切换为 macOS Terminal.app 和默认 zsh。原 PowerShell 5.1 方向会引入路径、进程树、命令转义和运行时差异。

## 决策

- 核心流程使用 Node.js ESM，版本由 `.nvmrc` 和 `package.json#engines` 固定。
- zsh 只启动公开入口，不承载状态机。
- 外部命令使用 `spawn(command, args, { shell: false })`。
- 临时路径使用 `os.tmpdir()`/`fs.mkdtemp()`，路径使用 `node:path`。
- JSON Schema 使用 Ajv 8 和 `ajv-formats`，依赖由锁文件固定。
- 文件统一 UTF-8、LF。

## 后果

- 主要实现可复用于 Linux/Windows，macOS 只需处理 POSIX 进程组终止。
- 超时必须先终止 Codex 进程组，再清理经过 realpath 边界验证的临时目录。
- 不依赖 Bash/GNU 专用命令。

## 被否决方案

- Windows PowerShell 5.1 核心：跨平台成本高且缺少内置 JSON Schema 校验。
- 大量 zsh 脚本：动态参数转义和幂等状态机维护困难。

