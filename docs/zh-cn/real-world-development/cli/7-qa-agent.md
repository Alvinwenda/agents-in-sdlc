---
title: "第 7 课 - 创建并使用 QA 智能体"
description: "创建 QA 自定义智能体，将议题需求、quality-checks 技能和 Playwright MCP 整合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动检查，并通过 Playwright MCP 在浏览器中观察筛选体验。现在，将这些能力整合到具有明确 QA 流程的自定义智能体中。

本课将介绍如何：

- 了解自定义智能体如何使用指令、技能和 MCP 工具。
- 创建并检查可复用的质量保障配置。
- 选择 QA 智能体，并根据筛选议题审查其结果。

## 场景

在创建拉取请求 (PR) 前，Tailspin Toys 希望对需求、代码质量、自动检查、测试覆盖率和浏览器行为进行一致的审查。自定义智能体可以协调 QA 流程，并生成可复用的报告。

## 什么是自定义智能体？

自定义智能体是通过 Markdown 配置文件定义的 Copilot 专用版本。配置文件会说明智能体的用途、指令和可用工具。本研讨会将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

你使用的各项自定义功能各有用途：存储库指令描述团队标准，`quality-checks` 技能封装可重复执行的检查，Playwright MCP 提供浏览器工具，QA 配置文件则告诉 Copilot 如何使用这些能力来评估需求并报告结果。它不会取代这些功能，也无需另开会话。

## 创建 QA 配置文件

创建功能 PR 前，让 Copilot 创建可复用的 QA 配置文件。该配置文件会定义 QA 执行哪些检查，以及必须遵循哪些边界。

1. 返回 Codespace，确认筛选会话处于 Interactive 模式。
2. 要求默认智能体创建新的自定义智能体：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置文件

使用新智能体前，先审查其配置文件，确认 Copilot 准确记录了预期的 QA 流程和边界。这样可以避免你只想验证功能时，它却执行不完整的检查或修改范围过大的内容。

1. 输入 `/diff` 并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。必须包含 `description`；`name` 是可选项，但添加它可为智能体指定清晰的显示名称。
3. 阅读配置文件指令，确认 QA 会从需求开始，遵循存储库指令，运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会提供支持证据、修改实现代码前会先询问，而且不会提交更改或创建拉取请求。
5. 如果配置文件遗漏了上述职责或边界，请要求默认智能体修改后再继续。

## 根据议题运行 QA

Copilot CLI 会在会话启动时加载项目智能体。创建配置文件后，恢复同一个筛选会话并选择 QA，使其能使用已有的议题和规划决策。

1. 使用以下提示启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 由于你刚创建了该智能体，它可能不会显示在可用智能体列表中。不过它已创建，可以使用上述命令启用。

2. 使用以下提示要求 QA 智能体审查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 智能体将开始工作。
4. 完成后，阅读它提供的报告。

## 总结与后续步骤

你已将可复用的专业角色加入工作流，并审查了它的工作。本课中，你：

- 了解了自定义智能体如何使用指令、技能和 MCP 工具。
- 创建并检查了可复用的质量保障配置。
- 选择了 QA 智能体，并根据筛选议题审查了它的结果。

现在，已准备好实现、技能更新、QA 配置文件、测试和验证报告。接下来，将它们整合到功能 PR 中，并使用 Agent Merge 完成合并。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
