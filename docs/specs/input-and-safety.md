# 输入与安全规格

## 适用范围

本规格约束公开 CLI 参数、Git ref、remote、仓库和临时路径、配置命令参数以及分支删除。任何校验失败都停留在 `preflight`，返回 `failed`/退出码 1，且不得创建、推送或删除 ref。

## CLI 解析

总控使用 Node `util.parseArgs` 严格解析：

- `strict: true`，拒绝未知选项。
- `allowPositionals: false`，拒绝位置参数。
- 每个必需选项只能出现一次。
- 输入字符串拒绝 NUL 和 ASCII 控制字符。
- `--max-minutes` 必须是十进制整数，范围 `1..120`。

必需参数：`--repo`、`--branch`、`--base-branch`、`--remote`、`--task-id`。控制器不依赖调用 cwd。

`--repo` 必须是现有绝对目录。realpath 后，在该目录执行 `git rev-parse --show-toplevel`，结果 realpath 必须与 `--repo` 精确相等；拒绝 symlink 别名、子目录和非仓库目录。

## task ID

`task_id` 必须匹配：

```text
^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$
```

额外拒绝：`.`、`..`、任何 `/` 或 `\`、绝对路径、前导 `-`。task ID 只能作为经过验证的单一路径段和 ref 片段。

## Git remote

- remote 名称必须匹配 `^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$`。
- 必须与 `git remote` 输出中的一个名称精确相等。
- 不接受 URL、路径或临时 refspec 代替 remote 名称。
- 所有网络 Git 操作使用该已配置 remote，不拼接 shell 命令。

## 分支与 ref

任务分支和默认分支必须：

1. 是非空字符串，不以 `-` 开头，不含控制字符。
2. 通过 `git check-ref-format --branch <value>`。
3. 任务分支与默认分支不相等。
4. 对应的 `refs/remotes/<remote>/<branch>` 在 fetch 后存在且可解析为 commit。

内部始终使用完整 ref：

```text
refs/heads/<branch>
refs/remotes/<remote>/<branch>
refs/heads/review/<task-id>/<round>-<sha-short>
```

动态 Git 参数以 `spawn` 参数数组传递。支持 `--` 的文件路径命令必须在路径前加入 `--`；不支持 `--` 的 ref 命令必须先完成上述 ref 校验。

## 路径边界

### 临时目录

- 使用 `fs.mkdtemp(path.join(os.tmpdir(), "cc-cx-"))` 创建本轮唯一根目录。
- 创建后保存根目录 realpath。
- 每次写入、移动或删除前，用 `path.relative(rootRealpath, targetRealpath)` 验证目标仍在根内。
- relative 为空表示根本身；以 `..` 开头或为绝对路径表示越界，必须拒绝。
- 递归删除前再次验证根路径和预期任务标识，不接受用户直接提供的删除路径。

### 仓库和归档路径

- 仓库相对路径统一使用 `/`，拒绝空段、`.`、`..`、NUL、绝对路径和反斜杠。
- 写入 `.cc-cx/reviews/<task-id>/` 前，对从 worktree 根到目标父目录的每个现有路径段执行 `lstat`，拒绝符号链接。
- Git 中检出的 symlink 不能作为归档目录、Schema、配置或控制脚本来源。
- 写入后重新 realpath 并确认仍位于集成 worktree。

## 配置命令

- 配置来自可信 `contract_commit`，并通过控制器包内 `config.schema.json`。
- `trust_mode` 必须是 `trusted_task_code`；该值是适用范围声明，不是自动来源认证机制。
- `executable` 和每个 arg 拒绝 NUL；动态任务数据不得插入 executable。
- 使用 `spawn(executable, args, { shell: false })`，不调用 `sh -c`、`zsh -c` 或 `eval`。
- cwd 由阶段固定，配置不能覆盖。
- 不把完整环境变量、认证信息或原始命令输出写入归档。
- 验证和扫描子进程仅继承控制器定义的最小环境 allowlist，例如 `PATH`、`HOME`、`TMPDIR`、`LANG`、`LC_ALL`；明确移除 `SSH_AUTH_SOCK`、常见 token、云凭据和 Codex/API key 变量。
- 环境收缩不是沙箱；可信任务程序仍拥有当前用户的文件系统和网络权限。

## 精确分支删除

删除前必须构造并冻结精确 allowlist：

1. 一个经过验证的任务分支完整 ref。
2. 从远程枚举、通过命名和评审完整性校验且 task ID 精确匹配的评审分支完整 ref。

禁止：

- glob、正则批量删除或前缀直接展开为删除命令。
- 删除默认分支、当前未确认归属的分支或 allowlist 外 ref。
- force push 覆盖 ref。

每次删除一个精确 ref；删除后重新查询远程。部分失败只返回剩余 allowlist，幂等重试不得扩大集合。

## 安全测试矩阵

至少覆盖：

- `task_id` 路径穿越、绝对路径、控制字符和前导选项。
- 非法 branch、默认分支伪装、任务/默认分支相同。
- 未配置 remote、把 URL 当 remote、恶意 refspec。
- 归档父目录 symlink、临时目录 realpath 越界和清理竞态。
- 配置参数包含 shell 元字符，验证其只作为普通 argv 传递。
- 验证子进程未收到已知凭据变量，但仍明确记录其拥有用户级文件系统权限。
- 伪造评审分支混入删除前缀，确认不会进入 allowlist。
- 部分删除失败后重试不删除新增或无关分支。
