---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "探索存储库指令、添加文档标准，并将标准应用到筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务必须以特定方式完成，就要确保 Copilot 能获取相应指导。[指令文件][instruction-files]不仅说明希望编写什么代码，还描述代码应如何组织。现在筛选功能已经完成，你将探索 Copilot 使用的指令、添加文档标准，并将其应用到代码。

在本课中，你将：

- 了解存储库指令和按路径限定的指令文件如何传达给智能体。
- 更新指令文件，确保遵循编码标准。
- 观察指令文件对代码的影响。

## 场景

和任何优秀的开发团队一样，Tailspin Toys 制定了一套开发实践指南和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 记录用途、参数和返回值；如果有可注入的 `db` 参数，也应予以说明。
- 可重复使用的 Astro 组件应记录其 `Props` 契约；相关代码更改时，注释也应保持最新。
- 应保留现有格式设置和 lint 指南。

通过使用指令文件，你可以确保 Copilot 了解这些实践要求，并据此完成任务。

## 指令文件

自定义指令为 Copilot 提供上下文和偏好设置，让它更好地理解你的编码风格和要求。它可以帮助你引导 Copilot 提供更相关的建议和代码片段。你可以指定偏好的编码约定、库，甚至希望添加的注释类型。可以为整个存储库创建指令，也可以为特定文件类型或任务创建指令。

指令文件有两种：

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会发送给 Copilot 的单个指令文件。它应包含与大多数请求相关的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指导的文件。

> [!NOTE]
> 不同环境对其他指令格式的支持各不相同。依赖特定格式前，请查看[自定义指令支持参考][custom-instructions-support]。

## 查看本项目的自定义指令文件

入门项目已包含一组指令文件。先探索现有文件，再进行更改并查看其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览项目简介和编码指导。此文件中的指令适用于本存储库中与 Copilot 进行的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。你会看到针对 Astro 文件、Drizzle 数据层、测试等方面的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它设置了决定指令适用文件的 glob。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看它指向其他指令文件和项目现有文件的链接。这样可以将较大的指令集拆分成较小且可重复使用的文件，并为 Copilot 提供示例。

## 更新指令文件以符合团队指导

现有文件是不错的起点，但仍缺少一项规则。我们将修改核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，该部分应在第 35 行附近。
2. 在最后一个项目符号后添加以下内容：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指导

Copilot CLI 会在开始对话时加载存储库指令。保存指令更新后，请退出并恢复筛选会话，这样 Copilot 就能在保留功能上下文的同时加载新指导。

1. 如果筛选对话仍处于打开状态，请输入 `/exit` 关闭。Copilot CLI 会自动保存对话。
2. 在存储库根目录的 `game-filters-cli` 分支中恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选对话并确认当前检出的是 `game-filters-cli` 分支。
3. 请 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并阅读已更改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认它们准确说明代码。

## 总结和后续步骤

你了解了 Copilot CLI 如何使用指令文件提供上下文，并将新标准应用到功能代码中。具体来说，你：

- 了解存储库指令和按路径限定的指令文件如何传达给智能体。
- 更新指令文件以确保遵循编码标准。
- 观察指令文件对代码的影响。

接下来，[自定义并运行可重复使用的 quality-checks 技能][next-lesson]，确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot — 指令文件集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
