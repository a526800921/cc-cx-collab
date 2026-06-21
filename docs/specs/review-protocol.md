# 单轮审查协议

## 角色和边界

- cc 修改业务代码并 push 任务分支。
- cx 只读审查，不修改文件、不 commit、不 push。
- 可信审查模块负责 Git 写操作。
- cx 不监听 Git；由总控同步调用。
- branch、remote、task ID 和所有动态 Git 参数必须先通过 `docs/specs/input-and-safety.md`。
- 单轮结果记录 `trust_mode`、`controller_version` 和 `protocol_version`，用于后续归档审计。

## 审查请求

任务分支提交 `.cc-cx/REVIEW_REQUEST.md`，包含任务 ID、分支、实现摘要、改动范围、审查重点和提交前验证摘要。

请求不得保存自身 commit hash。`reviewed_commit`、`base_commit` 和 `contract_commit` 均由审查模块在 fetch 后计算：

```text
reviewed_commit = remote/task-branch
contract_commit = remote/default-branch
base_commit = merge-base(contract_commit, reviewed_commit)
```

## Codex 调用

临时 worktree detached checkout 到 `reviewed_commit`，并创建指向 `base_commit` 的不可移动本地 ref。正式实现使用 Node `spawn(..., { shell: false })`，等价参数为：

```text
codex exec
  --sandbox read-only
  --ask-for-approval never
  --ephemeral
  review
  --base <immutable-base-ref>
  --output-schema <trusted-cx-output-schema>
  --output-last-message <temporary-result-path>
  -
```

prompt 从 stdin 输入。prompt、Schema 和控制代码来自固定版本控制器包；项目配置来自 `contract_commit`，不能采用任务分支修改后的版本。

## cx 输出

cx 原始输出只包含 `decision`、`summary` 和 `findings`，字段结构以控制器包 `schemas/cx-review-output.schema.json` 为唯一事实来源。

语义规则：

- 存在 `blocking` finding 时必须 `changes_requested`。
- 无 `blocking` finding 时必须 `approved`。
- SHA、分支、轮次和计数由脚本计算，不信任模型输出。

## 评审提交

评审分支格式：

```text
review/<task-id>/<round>-<reviewed-sha-short>
```

该分支从 `reviewed_commit` 创建，只新增：

```text
.cc-cx/REVIEW_FEEDBACK.md
.cc-cx/REVIEW_RESULT.json
```

`REVIEW_RESULT.json` 以控制器包 `schemas/review-record.schema.json` 为准，不包含尚未产生的 `review_commit`，并记录 `controller_version` 和 `protocol_version`。

反馈 Markdown 是 JSON 的派生展示，front matter 至少包含：

```yaml
decision: approved | changes_requested
base_commit: <sha>
reviewed_commit: <sha>
blocking_count: <integer>
```

## 完整性验证

总控在使用反馈前必须验证：

1. 远程评审分支指向返回的 `review_commit`。
2. `review_commit` 只有一个父提交，且等于 `reviewed_commit`。
3. 提交恰好修改反馈 Markdown 和结果 JSON。
4. 结果 JSON 通过 Schema 和语义校验。
5. Markdown front matter 与结果 JSON、脚本计算值一致。

任一失败都不得展示为可信反馈，不得进入修复或合并。

## 不可变和并发

- 已存在评审分支不得 force push。
- 相同 `reviewed_commit` 的合法结果必须复用。
- 并发 push 失败后重新 fetch；只有完整性校验通过才能复用。
- 同轮不同 SHA 或同 SHA 多个不一致结果进入人工处理。

## 错误

- Codex 不可用、超时、非零退出、JSON 缺失、Schema/语义失败：工作流 `failed`。
- 反馈需要修改：工作流 `changes_requested`。
- 评审提交来源或内容冲突：工作流 `manual_attention`。
