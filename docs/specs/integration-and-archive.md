# 自动集成与归档规格

## 前置条件

- 当前评审决策为 `approved`。
- 远程任务分支仍等于 `reviewed_commit`。
- 当前任务全部评审分支已通过完整性验证。
- 可信配置和 6 个 Schema 已锁定。
- 配置声明 `trust_mode: trusted_task_code`，操作者确认任务来自当前用户或 cc，而非外部不可信贡献。
- 归档路径、symlink 边界和待删除 ref 已通过 `docs/specs/input-and-safety.md`。

## 集成流程

1. 在 detached `reviewed_commit` worktree 按配置顺序运行全部 `pre_squash` 命令。
2. 从最新远程默认分支创建新的隔离集成 worktree。
3. 执行 `git merge --squash <reviewed_commit>`。
4. 移除活动 `.cc-cx/REVIEW_REQUEST.md`，汇总全部轮次到长期归档。
5. 校验所有 JSON，并在任务归档根目录运行 `archive_scan`。
6. 在最终工作树按配置顺序运行全部 `post_squash` 命令。
7. 将业务改动和归档提交为一个默认分支提交。
8. 以普通 fast-forward push 更新默认分支，禁止 force push。
9. 重新 fetch，验证远程默认分支提交和全部归档内容。
10. 只在验证完成后按精确名称删除本地和远程任务/评审分支。

冲突不得在默认分支直接解决。回到任务分支基于最新默认分支解决、push，并重新完成一轮评审。

## 归档结构

```text
.cc-cx/reviews/<task-id>/
  task.json
  rounds/
    01-<reviewed-sha-short>/
      request.md
      feedback.md
      result.json
  final-validation.json
  final-validation.md
```

来源：

- `request.md`：对应 `reviewed_commit` 的请求文件。
- `feedback.md`、`result.json`：对应 `review_commit` 的产物。
- `task.json`：任务索引，结构以 `task-archive.schema.json` 为准。
- `final-validation.json`：三阶段门禁记录，以 `validation-record.schema.json` 为准。
- `final-validation.md`：从验证 JSON 生成，不单独编辑。

## 归档用途

- 按功能、关键词、模块和文件定位历史需求与风险。
- 区分已发现但修复不完整与审查遗漏。
- 提取回归测试、统计高风险模块和阻塞类型。
- 支持维护交接、事故复盘和审计。

常用查询：

```zsh
rg "<功能名|关键词|文件路径>" .cc-cx/reviews
git log --all -- .cc-cx/reviews/<task-id>
```

## 敏感信息和体积

- 归档扫描必须成功，否则 fail-closed。
- 不保存完整 Codex 日志、认证信息、环境变量或无关上下文。
- 命令输出只归档脱敏和长度受限摘要。
- 归档保存必要证据，不复制整个仓库或无界日志。

## 最终提交和 SHA

归档不写最终 squash commit SHA，避免自引用。归档与业务代码在同一提交中进入默认分支，可通过归档路径反查提交。

删除临时分支后，旧 `reviewed_commit` 不保证可从远程获取；长期事实是默认分支归档和 squash 提交。

## 清理和恢复

- 默认分支 push/归档验证前禁止删除分支。
- push 因远程更新失败：不删除分支，重建基线。
- push 结果未知：先恢复远程事实，禁止重复 squash。
- 部分删除失败：返回 `merged_cleanup_pending`，仅重试剩余精确分支。
- 归档验证冲突：进入 `manual_attention`。
