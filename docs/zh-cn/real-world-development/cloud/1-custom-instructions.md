---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 需要了解背景信息，就应确保它能够获取这些内容。[指令文件][instruction-files]可以提供这些指导，让 Copilot 不仅了解要做什么，也了解应如何完成。

本练习将介绍如何：

- 了解项目上下文、编码指南和文档标准如何通过存储库自定义指令和针对路径的指令文件提供给 Copilot。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 工作流不同，本练习不使用更改前后的提示进行对比。Copilot 云智能体会异步处理 GitHub 议题，因此很难实时并列演示影响。之后在本工作流中审查云智能体创建的拉取请求时，可以看到指令文件的影响。

## 指令文件

### 场景

Tailspin Toys 制定了一套良好开发团队应遵循的开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并呈现现代风格。
- 应通过 TSDoc 文档注释为代码添加说明。
- 每个文件开头应添加一段注释，说明文件的用途。

通过使用指令文件，确保 Copilot 获得适当信息，并按照上述实践完成任务。

### 自定义指令

自定义指令可为 Copilot 提供上下文和偏好，帮助它了解你的编码风格和要求。你可以指定首选编码规范、库，甚至喜欢的注释形式，从而引导 Copilot 提供更切合需求的建议和代码片段。你可以为整个存储库或特定类型的文件创建指令，为任务提供上下文。

指令文件有两种类型：

- `.github/copilot-instructions.md` 是发送给 Copilot 的单个指令文件，适用于该存储库的**每个**请求。它应包含对大多数 Copilot 聊天或 CLI 请求都有用的项目级信息，例如技术栈、项目概况、最佳实践和全局指南。
- `.github/instructions/*.instructions.md` 文件可针对特定任务或文件类型提供指南，例如 TypeScript、Astro、UI 组件或新的单元测试。

> [!NOTE]
> 在 IDE 中使用时，指令文件仅用于 Copilot Chat 生成代码，不用于代码补全或下一步编辑建议。
>
> 生成代码时，Copilot Chat、Copilot CLI 和 Copilot 云智能体都会使用存储库级指令，以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还[支持其他标准格式的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md 文件。

### 管理指令文件的最佳实践

完整介绍如何创建指令文件超出了本研讨会的范围。不过，示例项目展示了有代表性的做法。总体而言：

- 将 `copilot-instructions.md` 中的内容限定为项目级指南，例如项目说明、结构和全局编码标准。
- 使用 `*.instructions.md` 为文件类型（单元测试、Astro 组件、数据层）或特定任务提供指南。
- 使用自然语言并保持清晰。提供代码示例，说明应该和不应该采用的写法。

创建指令文件没有唯一的方法，使用 AI 也一样。可以通过实践找到最适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有完善的指令文件集合。查看本项目的指令文件时，可能会看到针对多种任务的文件，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成指令文件。不同界面中的操作有所不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。当前工作流会在相关步骤中说明具体操作。
>
> 如需模板或入门示例，可以查看 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览项目中的自定义指令文件

花些时间阅读存储库中的指令文件：其中包括一个核心 `copilot-instructions.md` 文件，以及一组针对不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，注意项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等章节。还要查看 **Code standards** 下嵌套的 **GitHub Actions Workflows** 指南。这些内容适用于你与 Copilot 的任何交互。
3. 打开 `.github/instructions` 文件夹并浏览其中内容。注意有针对 Astro 文件、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它使用相对于存储库根目录的 glob 模式来确定指令适用范围。此处，任何符合 `**/*.test.ts` 模式的 TypeScript 测试文件都会匹配。
5. 查看该文件中针对本项目单元测试的具体指令。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到底部。注意它指向其他指令文件（例如 `unit-tests.instructions.md`）和项目现有文件。这有助于将较大的指令集拆分为小型、可复用文件，并为 Copilot 提供代码生成示例。这里的路径相对于指令文件所在目录，而不是存储库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 章节记录了项目编码规范，但尚未要求添加代码内文档。接下来的步骤将添加 TSDoc 文档注释和文件注释标题的规则。

## 添加新的存储库标准

接下来是本练习中唯一需要编辑的内容：添加一条项目级规则，要求在代码中使用 TSDoc 文档注释和文件级注释标题。云智能体稍后处理分配的议题时会遵循这条规则。

编辑前，先创建一个分支（云智能体会读取议题目标分支中的指令，但仍应规范地提交更改）：

1. 在 codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。添加编码标准可以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 章节，该章节应位于第 27 行附近。查看其中记录的项目编码规范；目前尚未包含代码内文档要求，因此生成的辅助函数没有文档注释。
3. 在现有规范下方添加以下 Markdown 行，要求 Copilot 添加文件注释标题和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所述，可以在存储库级文件 (`.github/copilot-instructions.md`) 中设置全局指南，也可以在 `*.instructions.md` 文件中设置针对特定语言、文件类型或任务的指南。你刚添加的文档注释规则属于项目级标准，因此应放在存储库级文件中。

## 提交、推送并合并指令更新

云智能体会读取议题目标分支中的指令。下一练习将把议题分配给 Copilot，届时它会从 `main` 创建分支，因此必须先将指令更改合并到 `main`，云智能体才能使用。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。这样，云智能体处理下一练习中分配的议题时就会读取这些指令。

> [!TIP]
> 如果希望在本研讨会中直接使用 `main` 分支，可以跳过分支操作并直接提交到 `main`。这里创建分支是为了模拟真实项目中的常见做法。

## 总结与后续步骤

你已了解 Copilot 如何使用项目中的指令文件获取上下文，并在 `.github/copilot-instructions.md` 中添加了一项新的存储库级标准。接下来的练习中，你会看到云智能体生成的拉取请求如何遵循该标准。

接下来，[将第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
