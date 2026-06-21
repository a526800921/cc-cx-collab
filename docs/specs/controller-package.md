# 独立控制器包规格

## 包形式

控制器是一次性 Node.js CLI，不是 daemon、监听器或后台服务。

```text
cc-cx-collab/
  package.json
  package-lock.json
  .nvmrc
  bin/
    cc-cx.mjs
  src/
    workflow.mjs
    review.mjs
    integrate.mjs
    git.mjs
    security.mjs
    validate-json.mjs
  schemas/
    *.schema.json
  prompts/
    review.md
  skills/
    cc-cx-workflow/
      SKILL.md
```

`package.json` 通过 `bin` 暴露 `cc-cx`，并通过 `files` 明确包含 bin、src、schemas、prompts 和 skill 源文件。

## 安装与版本

开发阶段：

```zsh
npm install -g /absolute/path/to/cc-cx-collab
# 或在控制器仓库中 npm link
```

发布后固定精确版本：

```zsh
npm install -g @your-scope/cc-cx@1.0.0
```

禁止在自动流程中安装未固定版本、使用动态 `latest` 或临时 `npx` 下载。总控从自身 `package.json` 读取 `controller_version`，协议常量提供 `protocol_version`。

## 公开命令

```zsh
cc-cx run \
  --repo /absolute/path/to/target-project \
  --branch task-123 \
  --base-branch main \
  --remote origin \
  --task-id task-123 \
  --max-minutes 20
```

`--repo` 必须是现有绝对目录，realpath 后必须精确等于目标 Git 仓库根目录。控制器不依赖调用 cwd。

## 可信边界

控制器包拥有：

- 状态机、Git 操作、Codex 调用和进程管理。
- prompt、6 个 Schema、Ajv 校验器和协议常量。
- 归档渲染和安全校验实现。

目标仓库拥有：

- 默认分支中的 `.cc-cx/config.json`。
- 任务分支中的 `.cc-cx/REVIEW_REQUEST.md`。
- 默认分支中的 `.cc-cx/reviews/<task-id>/` 归档。

控制器从目标 `contract_commit` 读取配置并用包内 `config.schema.json` 校验。任务分支对控制器文件、Schema 或 prompt 的同名文件不产生影响。

## 协议兼容

- `schema_version`：单个 JSON 文件结构版本。
- `protocol_version`：控制器与目标项目配置/归档协议版本。
- `controller_version`：控制器 npm 包版本。

目标配置的 `protocol_version` 必须被当前控制器支持；不兼容时 fail-closed。升级流程必须显式更新控制器、目标配置和必要的归档迁移说明。

第一版控制器只支持 `trust_mode: trusted_task_code`，详见 `docs/adr/0005-trusted-task-code.md`。控制器隔离自身代码与目标仓库，但不为目标测试代码提供 OS 级沙箱。

## 发布验证

- `npm pack --dry-run` 验证发布文件清单。
- 从生成的 tarball 安装到临时 prefix，而不是从源码目录直接执行测试。
- 验证 `cc-cx --version`、6 个 Schema、prompt 和内部模块均来自安装包。
- 在独立目标 fixture 中运行，确认任务仓库同名脚本/Schema 不会被加载。
- 验证用户级 `cc-cx-workflow` skill 与当前 controller/protocol 版本兼容；skill 不从目标任务分支加载。
