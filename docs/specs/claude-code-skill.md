# Claude Code 工作流 Skill 规格

## 定位

`cc-cx-workflow` 是 Claude Code（cc）的用户级对话适配层。它负责把用户需求转成任务分支实现，并调用独立 `cc-cx` CLI；它不实现审查、状态机、合并、归档或分支清理。

第一版只安装到用户级 skill 目录，不从目标任务仓库加载，避免任务分支修改当前工作流指令。

## 触发

description 必须覆盖以下意图：

- 用户要求由 cc 实现、修复或重构代码，并通过 cx 审查后自动合并。
- 用户显式调用 `cc-cx-workflow`。
- 用户要求继续处理上一轮 `changes_requested`。

纯解释、只读代码审查、规划讨论或用户明确禁止修改/合并时不得触发。

## 必要前提

- `cc-cx` 已安装且版本与目标项目协议兼容。
- 目标仓库默认分支含可信 `.cc-cx/config.json`。
- 用户确认任务代码属于 `trusted_task_code` 范围。
- 远程、默认分支和目标仓库可由 `cc-cx` preflight 验证。

## 对话流程

1. 确认功能/修复目标、范围、非目标、约束和已知验证方式。
2. 检查工作区和当前分支；保留用户已有改动，阻塞时询问处理方式。
3. 创建唯一任务分支。
4. 实现代码并执行适当的提交前检查。
5. 写入 `.cc-cx/REVIEW_REQUEST.md`，其中不保存自身 commit SHA。
6. 只暂存本任务路径和请求文件，commit 并 push。
7. 调用 `cc-cx run --repo ...`，按退出码处理。

用户在开始时已授权门禁通过后自动合并；skill 不在最终合并前重复询问确认。

## 控制器调用

使用参数数组调用，不拼接 shell 字符串。等价命令：

```zsh
cc-cx run \
  --repo /absolute/path/to/target-project \
  --branch task-123 \
  --base-branch main \
  --remote origin \
  --task-id task-123 \
  --max-minutes 20
```

只把 stdout 当作 `workflow-result.schema.json` JSON 解析；stderr 作为用户可见进度，不从自由文本推断状态。

## 退出码处理

| 退出码 | skill 行为 |
|---:|---|
| 0 | 报告默认分支提交、归档位置和清理完成，不再执行 Git 合并 |
| 1 | 停止自动流程，报告失败阶段和可操作错误；修复后才重试 |
| 2 | 读取已验证反馈，修复阻塞问题，更新请求，commit/push 后再次调用 |
| 3 | 不重复实现或合并；幂等重跑控制器，只处理剩余清理 |
| 4 | 停止所有远程写操作，向用户报告需要人工判断的远程事实 |

最大评审轮次由控制器执行，skill 不维护自己的 round 计数。

## 读取反馈

退出码 2 时，skill 使用 workflow JSON 中的 `review_branch`、`review_commit` 和 `reviewed_commit`：

1. fetch 精确评审 ref。
2. 确认远程 ref 指向 `review_commit`。
3. 确认唯一父提交是 `reviewed_commit`。
4. 使用 `git show <review_commit>:.cc-cx/REVIEW_FEEDBACK.md` 读取，不 checkout 或 merge 评审分支。

完整规则引用 `docs/specs/review-protocol.md`，skill 不自行发明较弱校验。

## 禁止行为

- 不直接调用 Codex CLI；只调用 `cc-cx` 控制器。
- 不自行 merge、squash、push 默认分支或删除分支。
- 不监听 Git，不启动后台 cc/cx。
- 不把退出码 4 当作可重试失败。
- 不使用 `git add -A`，不覆盖用户已有改动。
- 不在 skill 中复制 Schema 字段、状态机或归档算法。

## Skill 包结构

实施时由控制器仓库生成：

```text
skills/cc-cx-workflow/
  SKILL.md
```

SKILL.md 保持简洁，详细协议直接引用控制器安装包内的 specs 或稳定用户文档。第一版不需要 skill 自有脚本、assets 或重复 Schema。

建议 frontmatter：

```yaml
---
name: cc-cx-workflow
description: Drive trusted code implementation in Claude Code through the cc-cx controller. Use when the user asks cc to implement, fix, or refactor code and wants Codex review, iterative fixes, validated automatic squash merge, and review archiving.
---
```

frontmatter 只保留 `name` 和 `description`。正文使用命令式步骤并保持精简，不创建 README、安装指南或重复协议文件。

实际创建时使用 skill 初始化器生成目录，再编辑 `SKILL.md`；CLI 尚不可运行时不发布该 skill。完成后执行结构校验，并用“首轮批准”和“首轮拒绝后二轮批准”两个真实场景前向验证。

## 验证场景

- 新功能首轮批准并自动合并。
- 首轮拒绝、cc 修复、第二轮批准。
- 工作区已有无关改动时不覆盖。
- 退出码 3 只重试清理。
- 退出码 4 停止并请求人工处理。
- controller 未安装、版本不兼容或配置缺失时 fail-closed。
- 纯解释请求不触发该 skill。
