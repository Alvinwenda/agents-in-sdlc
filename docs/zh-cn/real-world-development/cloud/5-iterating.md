---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作成果

整个实验过程中，你与 GitHub Copilot 合作完成了多项用于改进用户体验和添加功能的任务：要求 Copilot 为代码添加文档、为设计团队构建相关游戏功能，并实现高对比度和浅色模式切换等无障碍功能。现在查看代码更改，并在必要时向 Copilot 提供反馈以改进成果。

### 场景

如前所述，引入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们始终需要审查生成的代码，并遵循常规 DevOps 流程。因此，在为团队其他成员开启审查前，先检查 GitHub Copilot 对文档、相关游戏功能和无障碍功能的实现建议。

## GitHub Copilot 云智能体与安全性

Copilot 云智能体异步且无人监督地执行任务，因此设置了一些安全限制以确保操作安全：

- Copilot 对存储库只有读取权限，对其工作分支才有写入权限。
- 云智能体在 GitHub Actions 中运行，并在独立的临时环境中工作。
- 运行任何 GitHub Actions 工作流前，都需要人工批准。
- [默认情况下会限制对外部资源的访问](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

先探索 GitHub Copilot 云智能体创建的第一个拉取请求 (PR)，即为代码添加文档的 PR。通过 GitHub.com 上的标准 PR 界面完成审查。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器。需要时，可以[自定义或禁用 Copilot 云智能体防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**，打开拉取请求列表。
3. 打开标题类似 **Add missing documentation** 的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求中会包含 **[WIP]** 标记。此时请等待 Copilot 完成任务。这可能需要几分钟，可以休息片刻或回顾已学内容。

4. 拉取请求准备就绪后，选择 **Files changed** 选项卡并审查更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看更新后的代码，其中包含新生成的 TSDoc 文档注释和其他文档。具体更改会有所不同。

    浏览更改时，注意 TSDoc 文档注释、TypeScript 规范和文件注释标题。这些内容来自你在练习 2 开始时查看的自定义指令文件。

6. 审查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流等待批准的指示。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流应会显示在拉取请求的检查部分中，并开始排队运行。如果一切正常，单体 Astro 应用的项目检查都应通过。此过程可能需要几分钟。

## 请求 GitHub Copilot 修改内容

与 Copilot 协作并非单向过程。你可以像提及其他团队成员一样，在拉取请求评论或代码内联评论中提及 Copilot。Copilot 会读取评论，并启动另一个会话来处理请求。由于结果具有非确定性，无法提供固定的提示文本。可以要求 Copilot：

- 在每个代码文件顶部添加简要说明文件用途的注释标题。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，说明 Astro 应用结构。

1. 在评论中提及 **@copilot**，要求它修改生成的文档。可以使用上述任一示例，也可以提出其他希望添加到代码库的文档建议。
2. 选择 **View Session**，查看 Copilot 如何执行工作。注意 Copilot 会启动新会话来完成更新。
3. 选择 **Back to pull request** 可返回拉取请求。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，拉取请求中应会出现新的提交。
5. 选择 **Files changed** 选项卡并审查更改。

可以继续迭代，直到满意为止。确认结果后，可以将 PR 从草稿状态改为准备就绪，并合并到主分支。

![将 PR 转为准备审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

现在返回 Copilot 为解决“在游戏详情页显示相关游戏”议题而创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Show related games on the game details page** 的 PR。
4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有工作流等待批准的指示。
7. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 工作流应会显示在拉取请求的检查部分中，并开始排队运行。如果一切正常，单体 Astro 应用的项目检查都应通过。此过程可能需要几分钟。
9. **可选：**可以在 Codespace 中检出此分支，手动测试相关游戏功能。打开 Codespace 中的终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已实现相关游戏功能！与之前一样，可以继续使用 Copilot 云智能体迭代改进。例如，可以要求它调整显示的相关游戏数量，或补充文件注释标题和 TSDoc 文档注释（请记住，这项工作是在更新自定义指令**之前**分配的）。可以在 **Conversation** 选项卡中添加评论，Copilot 会读取评论并启动新会话。

## 审查无障碍功能

最后，审查通过自定义无障碍智能体实现的功能。该 PR 应包含练习 3 中分配的高对比度模式，以及练习 4 中在控制中心要求添加的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Add high contrast mode to website** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求中会包含 **[WIP]** 标记。此时请等待 Copilot 完成任务，这可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查实现时，特别关注：
   - 用于切换显示模式的 UI 组件。
   - 用于保存用户偏好的本地存储。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 审查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流等待批准的指示。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流应会显示在拉取请求的检查部分中，并开始排队运行。如果一切正常，单体 Astro 应用的项目检查都应通过。此过程可能需要几分钟。
10. **可选：**可以在 Codespace 中检出此分支，手动测试无障碍功能。打开 Codespace 中的终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式切换，确认它们正常工作，并且设置会在重新加载页面后保留。

注意自定义无障碍智能体如何帮助 Copilot 遵循无障碍最佳实践实现功能。如果发现无障碍问题或改进机会，可以像处理之前的 PR 一样在评论中提及 **@copilot**，要求更新。

## 可选练习 - 继续委派任务

云智能体最适合处理真实的待办任务，让你可以专注于其他工作。可以创建一些新的存储库议题并分配给 Copilot，培养这种工作习惯。以下是一些建议：

- 在游戏详情页创建支持者意向表单。
- 为游戏列表页实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云智能体工作流。本系列课程中，你：

- **检查了存储库提供的自定义指令文件**，以了解它们之后如何影响云智能体的输出。
- **将议题分配给 Copilot 云智能体**，并观察它如何设置环境、规划并异步执行任务。
- **创建并使用了自定义智能体**，为网站添加高对比度和浅色模式切换。
- **使用 Copilot 智能体页面作为控制中心**，在无障碍会话进行中监控并引导它。
- **审查并迭代改进了云智能体的拉取请求**，通过提及 `@copilot` 请求修改并批准工作流。

## 回顾与后续步骤

云智能体工作流已完成。还可以继续探索其他工作流，补充本次实践的内容：

- 🖥️ **[VS Code 工作流](../../vscode/)**：直接在 IDE 中探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 工作流](../../cli/)**：在终端中交付两项经过审查的更改，并使用 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体连接。

也可以在自己的存储库中尝试以下后续练习：

- 将重构或测试覆盖率议题分配给云智能体。
- 为其他领域创建自定义智能体。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
