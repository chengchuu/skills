# 除除的 Skills

本仓库将可复用的开发工作流技能发布为纯技能 Codex 插件。`.codex-plugin/plugin.json` 清单指向 `skills/` 下相互独立的技能，不配置应用、连接器、MCP 服务器或钩子。

<!-- omit from toc -->
## 目录

- [可用技能](#可用技能)
- [安装技能](#安装技能)
- [使用技能](#使用技能)
  - [`prefer-mazey`](#prefer-mazey)
  - [`prefer-layer`](#prefer-layer)
  - [`design-project-architecture`](#design-project-architecture)
  - [`pet-diary-notes`](#pet-diary-notes)
  - [`en-technical-writing`](#en-technical-writing)
  - [`zh-technical-writing`](#zh-technical-writing)
  - [`zh-restaurant-reviews`](#zh-restaurant-reviews)
- [开发与验证](#开发与验证)
- [唯一事实来源](#唯一事实来源)
- [贡献与许可证](#贡献与许可证)

## 可用技能

| 技能                          | 用途                                                                                         |
|:------------------------------|:---------------------------------------------------------------------------------------------|
| `prefer-mazey`                | 实现可复用的前端或 TypeScript 辅助逻辑前，检查项目现有的 Mazey 依赖。                        |
| `prefer-layer`                | 实现对话框和弹出式 UI 前，检查项目现有的 layer-esm 依赖。                                    |
| `design-project-architecture` | 根据需求、仓库约束和 Cheng 的全栈经验设计项目架构。                                          |
| `pet-diary-notes`             | 根据用户提供的事实，生成多语言宠物文案以及简短的 Plog 或 Vlog 记录。                         |
| `en-technical-writing`        | 编写、翻译、润色和审阅美国英语技术文档、可复用的提示词、Issue 和 PR 内容。                   |
| `zh-technical-writing`        | 根据正式规范和精选风格案例，编写、翻译、润色和审阅简体中文技术文章。                         |
| `zh-restaurant-reviews`       | 根据精选人工撰写案例，生成和改写基于事实的简体中文餐厅评价。                                 |

## 安装技能

选择对应的安装指南，复制安装单个技能或全部七个技能的命令。各指南还介绍了如何在项目中安装、更新和卸载技能。

| 智能体安装指南 (英文)                                                | 用户级技能目录                                                  |
|:---------------------------------------------------------------------|:----------------------------------------------------------------|
| [Codex CLI](guides/installation/CODEX.read.md)                       | `~/.agents/skills`                                              |
| [Claude Code](guides/installation/CLAUDE_CODE.read.md)               | `~/.claude/skills`                                              |
| [Grok CLI](guides/installation/GROK_CLI.read.md)                     | `~/.grok/skills`                                                |
| [GitHub Copilot CLI](guides/installation/GITHUB_COPILOT_CLI.read.md) | `~/.copilot/skills`                                             |
| [GitHub Copilot app](guides/installation/GITHUB_COPILOT_APP.read.md) | `~/Library/Application Support/com.github.githubapp/app-skills` |
| [WorkBuddy AI](guides/installation/WORKBUDDY_AI.read.md)             | `~/.workbuddy-ai/skills`                                        |

## 使用技能

可以显式调用匹配的技能，也可以让 Codex 根据请求自动激活技能。

### `prefer-mazey`

使用 `prefer-mazey` 前，请通过目标项目现有的包管理器添加 `mazey`：

```bash
npm install mazey
```

如果仓库已经依赖 `mazey`，请跳过这一步。该技能会尽量检测包管理器，并推荐匹配的命令。除非用户明确要求，否则该技能不会安装软件包。

每个技能会根据前置元数据中的 `description` 隐式激活。当任务需要为匹配的前端、TypeScript、浏览器、Node.js CLI、构建脚本或开发工具编写可复用辅助逻辑时，Codex 可以选择 `prefer-mazey`。

### `prefer-layer`

```text
$prefer-layer

Implement a confirmation dialog before deleting an item.
```

以下请求可以激活 `prefer-layer`：

```text
Add a loading dialog while the request is running, then show a success message.
```

```text
Show a tooltip next to the invalid form field.
```

### `design-project-architecture`

```text
$design-project-architecture

Design the architecture for a new full-stack project.

Requirements:

- Start with the smallest maintainable deployment topology.
- Define the repository structure, component boundaries, and data flow.
- Compare suitable technologies against the project constraints and my technical background.
- Include delivery stages, validation, risks, and rollback considerations.
```

当请求需要选择项目技术栈、梳理组件和数据流、定义仓库结构、组织 Go 模块或由独立仓库组成的工作区、比较架构方案，或规划现有系统的演进路径时，Codex 可以选择 `design-project-architecture`。

### `pet-diary-notes`

`Platform` 和 `Content type` 均为可选项，默认值分别为 `Cross-platform` (多平台) 和 `Real-life` (真实生活)。

```text
$pet-diary-notes

Write diary-style captions in Chinese, English, and Japanese for the following pet scene:

- Pet: Dudu
- Format: Vlog
- Scene: Lying by the window watching the rain
- Mood: Quiet and soothing
- Date: 2025-03-07
- BGM: Not specified
```

以下请求可以激活 `pet-diary-notes`：

```text
Generate Chinese, English, and Japanese diary-style captions for photos and videos of my sleepy cat.
```

### `en-technical-writing`

`en-technical-writing` 用于编写、改写、翻译、校对和审阅技术文档、可复用的提示词、Issue 标题和正文，以及 PR 标题和描述。该技能默认使用美国英语。除非当前请求覆盖项目规范，否则遵循可发现的项目规范。技术事实和字面量保持不变。

Google 开发者文档提供主要技术写作基础。Microsoft 提供编辑语气。React 是可选的生态系统配置。受控的个人覆盖规则可以进一步调整结果。

独立技能位于 <https://github.com/chengchuu/skills/tree/main/skills/en-technical-writing>。使用以下命令安装：

```text
$skill-installer install https://github.com/chengchuu/skills/tree/main/skills/en-technical-writing
```

显式调用该技能：

```text
$en-technical-writing

Rewrite this React library README in clear American English.

Requirements:

- Preserve all commands, package names, API names, and documented behavior.
- Target experienced frontend developers.
- Use the React documentation profile where appropriate.
- Keep the introduction concise.
```

```text
$en-technical-writing

Translate this Chinese deployment guide into natural American English.

Preserve all commands, paths, environment variables, version numbers, and technical caveats.
```

技能可以将对话整理成[可独立使用的提示词](skills/en-technical-writing/references/prompts.md)，不会执行提示词中的任务。

```plain
$en-technical-writing
Turn this discussion into one prompt for a new Codex session.
Keep the agreed scope, approval requirements, and acceptance criteria. Flag open questions.
Return only the prompt. Do not implement the change.
```

PR 写作遵循目标仓库的模板。变更和测试结论必须有依据。可选的 React PR 配置适用于 React 贡献，与 React 文档配置分开。应用使用 React 时，不会自动启用该配置。起草内容不会提交 PR。

```text
$en-technical-writing

Write a PR title and description from this diff and the supplied test results.
Follow the repository template and identify any missing verification evidence.
```

Issue 写作区分观察到的行为和推测的原因，并提供简洁的功能请求流程。该流程遵循目标模板，标明缺失的证据，并保留错误信息和版本号。可选的 React Issue 配置适用于 React 问题跟踪器，或明确要求采用 React 风格的请求。起草内容不会发布 Issue。

```text
$en-technical-writing

Write an issue title and body from these notes. Separate observed and expected
behavior, preserve the reproduction details, and flag missing information.
For a feature request, focus on the use case and desired outcome.
```

以下请求可以激活 `en-technical-writing`：

```text
Review this API reference for grammar, terminology, heading structure, and consistency.
```

```text
Write a concise troubleshooting guide for this Node.js CLI.
```

```text
Improve this React tutorial without changing its technical meaning.
```

来源清单记录了用于提炼规则的官方页面。来源包括 [Google 开发者文档风格指南](https://developers.google.com/style)、[Microsoft 写作风格指南](https://learn.microsoft.com/en-us/style-guide/)和 [React 文档](https://react.dev/)。清单还记录了固定快照的 React 提交历史分析、选定的公开 PR 核对结果，以及 PR 写作证据的适用边界。另有一份覆盖三年的 React Issue 分析，为 Issue 写作流程和可选配置提供依据。

### `zh-technical-writing`

```text
$zh-technical-writing

Review and improve this Chinese technical document written in Markdown.
```

```text
$zh-technical-writing

保持技术内容不变，参考我常用的故障排查文章结构重写这篇文章。
```

以下请求可以激活 `zh-technical-writing`：

```text
Review this README for Chinese punctuation, spacing, sentence length, heading structure, and technical-writing style.
```

```text
Translate this English API guide into 规范、自然且准确的简体中文。
```

```text
根据以下信息写一篇结构清晰、可验证的简体中文技术教程。
```

### `zh-restaurant-reviews`

```text
$zh-restaurant-reviews

根据以下信息生成一条大众点评评价：

- 国家：日本
- 城市：东京
- 类型：日式烧肉
- 推荐菜：牛舌、横膈膜
- 人均：180 元
- 等位：20 分钟
- 整体评价：满意
```

以下请求可以激活 `zh-restaurant-reviews`：

```text
根据这些用餐信息，写一条自然的中文 Google Maps 餐厅评价。
```

```text
优化下面的餐厅评价，使内容更自然，但不要增加原文没有提到的事实。
```

```text
参考日本咖啡店相关案例的风格，生成一条 80～120 字的小红书文案。
```

## 开发与验证

本仓库无需安装软件包。仓库验证器仅使用 Node.js 内置模块。

```bash
npm run validate
npm test
```

验证器会检查插件清单、技能布局和前置元数据。它也会检查可安全检测的本地 Markdown 引用、临时文件、疑似密钥和机器专用路径。

## 唯一事实来源

`prefer-mazey` 的规范技能位于 Mazey 仓库的 `.agents/skills/prefer-mazey/` 目录中。

本仓库中的公开副本从 Mazey 同步而来。请先修改 Mazey 中的源文件，以免后续同步覆盖变更。

贡献者应在 [chengchuu/mazey](https://github.com/chengchuu/mazey) 中提交 `prefer-mazey` 的规范修改，再同步完整的技能目录。没有外部规范源的技能可以直接在本仓库中编写。

`prefer-layer` 的规范技能位于 layer-esm 仓库的 `.agents/skills/prefer-layer/` 目录中。本仓库公开的 `skills/prefer-layer/` 是同步副本，不是独立实现。贡献者应先在 [chengchuu/layer-esm](https://github.com/chengchuu/layer-esm/tree/main/.agents/skills/prefer-layer) 中修改技能并运行同步命令，再更新本仓库。

## 贡献与许可证

命名、前置元数据、验证和唯一事实来源规则请参见 [CONTRIBUTING.md](guides/CONTRIBUTING.md)。参与贡献时，请遵守 [CODE_OF_CONDUCT.md](guides/CODE_OF_CONDUCT.md)。安全问题应通过 [SECURITY.md](guides/SECURITY.md) 中说明的非公开流程报告。

本仓库采用 [MIT License](LICENSE)。
