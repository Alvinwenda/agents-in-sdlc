---
title: "第 8 课 - 创建并合并功能 PR"
description: "一起审查筛选功能、指令、技能更新、QA 配置文件和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选功能实现、指令更新、技能更新、质量保障 (QA) 配置文件和测试都保存在同一个分支上。现在一起审查这些内容并创建拉取请求。之前你手动合并了星级评分拉取请求 (PR)，这次将使用 **Agent Merge** 管理整个流程。

> [!NOTE]
> 通常应将功能、指令更新、技能更新和 QA 智能体拆分为几个独立 PR。为了简化研讨会流程，你已在同一会话和分支中完成整个筛选和质量工作流，并在此 PR 中提交所有更改。

本课将介绍如何：

- 了解 Agent Merge 及其如何自动化合并流程。
- 检查完整的功能更改和验证证据。
- 创建筛选功能 PR。
- 仅在审查后启用 Agent Merge，并确认 PR 已合并。

## 场景

在筛选功能的整个开发过程中，你使用 Copilot 规划、实现并验证了功能。Tailspin Toys 现在希望自动完成 PR 的后续工作，同时让开发人员保留合并授权权。

## 介绍 Agent Merge

**Agent Merge** 会自动完成合并拉取请求所需的后续工作。启用后，Copilot 会处理阻止 PR 合并的事项——修复失败的持续集成 (CI) 检查、回复审查意见，并在需要时进行变基——然后在存储库允许时启用 GitHub 自动合并。

此前，你一直由自己选择 **Merge pull request**。Agent Merge 可以承担这项工作，但启用之前仍需先审查内容并确认已准备好合并。

## 使用 Agent Merge 管理 PR

代码全部完成后，一起审查并创建 PR，然后让 Agent Merge 管理后续流程。

1. 返回 Codespace。
2. 输入 `/agent` 打开智能体对话框。
3. 从选项列表中选择 **Default**，然后按 <kbd>Enter</kbd>。
4. 使用命令 `/pr create` 创建 PR。
5. 使用 `/pr agentmerge` 激活 Agent Merge。
6. Copilot 将监视 PR 的持续集成流程。所有检查成功后，它会执行合并。
7. 确认 Copilot 显示类似“PR #14 was squash-merged successfully.”的消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需审批、分支保护、合并队列、存储库设置或权限限制。如果流程受阻，请查看报告的原因，并在存储库允许时手动完成审查后的合并。

## 总结与后续步骤

你已自动化开发流程中的多个环节，包括生成代码、测试并验证代码，以及处理拉取请求。本课中，你：

- 了解了 Agent Merge 及其如何自动化合并流程。
- 检查了完整的功能更改和验证证据。
- 创建了筛选功能 PR。
- 仅在审查后启用了 Agent Merge，并确认 PR 已合并。

接下来，[探索更多实用的 Copilot CLI 斜杠命令][next-lesson]，了解上下文、模型、共享和可选的云委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
