---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "了解存储库指令、添加文档规范，并将其应用于筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

上下文是使用生成式 AI 的关键。如果任务需要以特定方式完成，应确保 Copilot 能获取相应指导。[指令文件][instruction-files]不仅说明需要编写什么代码，还说明代码应如何组织。现在你已构建筛选功能，接下来将了解 Copilot 使用的指令、添加文档规范，并将其应用于代码。

本课将介绍如何：

- 了解存储库指令和针对路径的指令文件如何提供给智能体。
- 更新指令文件，确保遵循编码规范。
- 了解指令文件对代码的影响。

## 场景

Tailspin Toys 制定了一套开发实践指南和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值；如有可注入的 `db` 参数，也应说明。
- 可复用的 Astro 组件应说明其 `Props` 接口；相关代码变更时，注释也应保持最新。
- 保留现有格式和 lint 指引。

通过指令文件，确保 Copilot 了解这些实践要求，并据此完成任务。

## 指令文件

自定义指令可以向 Copilot 提供上下文和偏好，帮助它了解编码风格和需求。这项功能可以引导 Copilot 提供更符合预期的建议和代码片段。可以指定首选编码规范、库，甚至喜欢的注释形式。你可以为整个存储库或特定文件类型创建指令，为任务提供上下文。

指令文件有两种类型：

- `.github/copilot-instructions.md` 是发送给 Copilot 的单个指令文件，适用于该存储库的**每个**请求。它应包含对大多数 Copilot 聊天或 CLI 请求都相关的项目信息。
- `.github/instructions/*.instructions.md` 文件可提供针对特定语言、文件类型或任务的指南。

> [!NOTE]
> 不同环境对其他指令格式的支持各不相同。使用某种格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 浏览项目中的自定义指令文件

入门项目中已包含一组指令文件。修改前，先了解现有内容，以便观察更改带来的影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而非终端）中打开 `.github/copilot-instructions.md`。
3. 浏览项目简介和编码指南。此文件适用于 Copilot 在此存储库中的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览文件。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它设置了指令适用文件的 glob 模式。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看它对其他指令文件和项目现有文件的链接。这样可以将较大的指令集拆分成小型、可复用的文件，并为 Copilot 提供示例。

## 更新指令文件以符合团队指南

现有文件是很好的开始，但仍有不足。修改核心文件 `copilot-instructions.md`，确保新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，通常位于第 35 行附近。
2. 在最后一个项目后添加以下内容：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指引

Copilot CLI 会在会话启动时加载存储库指令。保存更新后的指令后，退出并恢复筛选会话，让 Copilot 在保留功能上下文的同时加载新指引。

1. 如果筛选会话仍处于打开状态，请输入 `/exit` 关闭它。Copilot CLI 会自动保存会话。
2. 在存储库根目录的 `game-filters-cli` 分支上恢复已保存的会话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选会话，并确认当前检出的是 `game-filters-cli` 分支。
3. 要求 Copilot 应用更新后的指引：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并阅读已更改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认其准确说明代码。

## 总结与后续步骤

你已了解 Copilot 如何从指令文件获取上下文，并将新规范应用于功能。具体而言，你：

- 了解了存储库指令和针对路径的指令文件如何提供给智能体。
- 更新了指令文件，确保遵循编码规范。
- 观察了指令文件对代码的影响。

接下来，[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保以一致的方式运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot — 指令文件及其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
