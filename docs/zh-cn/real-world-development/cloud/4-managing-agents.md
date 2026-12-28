---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot 云智能体处理了三个用于改进用户体验和添加功能的独立任务。云智能体虽然能够异步自主工作，但监控任务进度仍然很重要。

有多种工具可用于管理分配给云智能体的任务，例如 GitHub.com 上的[智能体页面][agents-page]。你可以在这个控制中心查看所有已创建开放拉取请求 (PR) 的智能体任务、了解已执行的操作，还可以引导正在进行的会话。

本课将介绍如何：

- 浏览智能体页面以监控云智能体任务。
- 引导正在运行的会话，请求添加更多功能。

## 场景

分配高对比度模式任务后，团队意识到也可以同时添加浅色模式。由于目前正要更新网站样式并添加切换功能，顺便加入该功能也很合理。你将引导智能体，让它在实现高对比度模式的同时添加浅色模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到已分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 从存储库检出代码。
    - 创建 Copilot 工作环境。
    - 设置 MCP 服务器。
    - 执行完成任务所需的各种步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 当前的工作进度和采用的方式而有所不同。

4. 同时查看右侧显示的拉取请求 (PR) 面板。你可以在此查看 PR 和已更改文件，以便进一步监控任务。

## 引导云智能体

现在你已了解活动任务，请求 Copilot 在实现高对比度模式的同时添加浅色模式。

1. 选择标题与添加高对比度模式相关的会话。具体标题会因 Copilot 使用的名称和当前工作状态而有所不同。

    ![智能体控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它完成环境设置并开始工作。出现类似以下消息时，表示任务已开始。
3. 在 **Steer active session while Copilot is working** 对话框中添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务截图，突出显示“Steer active session while copilot is working”对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 如何确认收到提示并将其纳入工作流程。

## 等待 Copilot 完成工作

与之前一样，Copilot 将处理更新后的任务。收到新消息时，它会先完成当前步骤，然后将新要求加入工作流程。

这同样需要几分钟，可以趁此暂停并回顾目前学习的内容。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面，即监控和引导 GitHub Copilot 云智能体任务的中心位置。你可以跟踪所有活动中和已完成的任务、审查正在执行的工作，以及调整正在运行的任务范围或提供更多指导。

你了解了以下内容：

- 使用智能体控制中心和智能体页面监控云智能体任务。
- 引导正在运行的会话，请求添加更多功能。

Copilot 正在完成无障碍功能。接下来[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
