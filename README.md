# Cheng Skills

Reusable developer workflow skills packaged as a skill-only Codex plugin. The `.codex-plugin/plugin.json` manifest points at independent skills under `skills/` and does not configure apps, connectors, MCP servers, or hooks.

<!-- omit from toc -->
## Table of contents

- [Available skills](#available-skills)
- [Install skills](#install-skills)
- [Use the skill](#use-the-skill)
  - [`prefer-mazey`](#prefer-mazey)
  - [`prefer-layer`](#prefer-layer)
  - [`design-project-architecture`](#design-project-architecture)
  - [`pet-diary-notes`](#pet-diary-notes)
  - [`en-technical-writing`](#en-technical-writing)
  - [`zh-technical-writing`](#zh-technical-writing)
  - [`zh-restaurant-reviews`](#zh-restaurant-reviews)
- [Develop and validate](#develop-and-validate)
- [Source of truth](#source-of-truth)
- [Contributing and license](#contributing-and-license)

## Available skills

| Skill                         | Purpose                                                                                                                                                       |
|:------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `prefer-mazey`                | Check an existing Mazey dependency before implementing reusable frontend or TypeScript helper logic.                                                          |
| `prefer-layer`                | Check an existing layer-esm dependency before implementing dialog and popup UI.                                                                               |
| `design-project-architecture` | Design project architecture around requirements, repository constraints, and Cheng's full-stack experience.                                                   |
| `pet-diary-notes`             | Generate multilingual diary-style pet captions and short Plog or Vlog records from factual user input and curated examples.                                   |
| `en-technical-writing`        | Write, translate, polish, and review American English technical documentation, reusable prompts, issues, and PR content.                                      |
| `zh-technical-writing`        | Write, translate, polish, and review zh-CN technical articles using formal rules and curated style examples.                                                  |
| `zh-restaurant-reviews`       | Generate and rewrite factual Simplified Chinese restaurant reviews using curated handwritten examples.                                                        |

## Install skills

Choose your agent to copy the commands for one skill or all seven. Each guide also covers project installation, updates, and removal.

| Agent installation guide                                             | User skill directory                                            |
|:---------------------------------------------------------------------|:----------------------------------------------------------------|
| [Codex CLI](guides/installation/CODEX.read.md)                       | `~/.agents/skills`                                              |
| [Claude Code](guides/installation/CLAUDE_CODE.read.md)               | `~/.claude/skills`                                              |
| [Grok CLI](guides/installation/GROK_CLI.read.md)                     | `~/.grok/skills`                                                |
| [GitHub Copilot CLI](guides/installation/GITHUB_COPILOT_CLI.read.md) | `~/.copilot/skills`                                             |
| [GitHub Copilot app](guides/installation/GITHUB_COPILOT_APP.read.md) | `~/Library/Application Support/com.github.githubapp/app-skills` |
| [WorkBuddy AI](guides/installation/WORKBUDDY_AI.read.md)             | `~/.workbuddy-ai/skills`                                        |

## Use the skill

Use the matching skill explicitly or let Codex activate it from the request.

### `prefer-mazey`

Before using `prefer-mazey`, add `mazey` to the target project with its existing package manager:

```bash
npm install mazey
```

Skip this step when the repository already depends on `mazey`. The skill detects the package manager when possible and recommends the matching command, but it does not install packages unless the user explicitly requests installation.

Implicit activation is based on each skill's frontmatter `description`. Codex may select `prefer-mazey` when a task asks for reusable utility logic in a matching frontend, TypeScript, browser, Node.js CLI, build-script, or developer-tooling context.

### `prefer-layer`

```text
$prefer-layer

Implement a confirmation dialog before deleting an item.
```

Codex may select `prefer-layer` for requests such as:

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

Codex may select `design-project-architecture` when a request asks to choose a project stack, map components and data flow, define repository structure, structure Go modules or a workspace of independent repositories, compare architecture options, or plan the evolution of an existing system.

### `pet-diary-notes`

`Platform` and `Content type` are optional. They default to `Cross-platform` and `Real-life`, respectively.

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

Codex may select `pet-diary-notes` for requests such as:

```text
Generate Chinese, English, and Japanese diary-style captions for photos and videos of my sleepy cat.
```

### `en-technical-writing`

`en-technical-writing` writes, rewrites, translates, proofreads, and reviews technical documentation, reusable prompts, issue titles and bodies, and PR titles and descriptions. It defaults to American English, follows discoverable project conventions unless the current request overrides them, and preserves technical facts and literals. Google developer documentation provides the primary technical-writing foundation, Microsoft provides the editorial voice, React is an optional ecosystem profile, and controlled personal overrides can refine the result.

The standalone skill is available at <https://github.com/chengchuu/skills/tree/main/skills/en-technical-writing>. Install it with:

```text
$skill-installer install https://github.com/chengchuu/skills/tree/main/skills/en-technical-writing
```

Invoke it explicitly:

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

The skill can turn a conversation into a [standalone prompt](skills/en-technical-writing/references/prompts.md) without carrying out the task.

```plain
$en-technical-writing
Turn this discussion into one prompt for a new Codex session.
Keep the agreed scope, approval requirements, and acceptance criteria. Flag open questions.
Return only the prompt. Do not implement the change.
```

PR writing follows the target repository's template and reports only supported change and testing claims. An optional React PR profile covers React contributions; it is separate from the React documentation profile and does not activate just because an application uses React. Drafting does not submit a PR.

```text
$en-technical-writing

Write a PR title and description from this diff and the supplied test results.
Follow the repository template and identify any missing verification evidence.
```

Issue writing separates observed behavior from suspected causes and supports a lightweight feature-request path. It follows the target template, flags missing evidence, and preserves exact errors and versions. The optional React issue profile applies to the React tracker or explicit React-style requests. Drafting does not post an issue.

```text
$en-technical-writing

Write an issue title and body from these notes. Separate observed and expected
behavior, preserve the reproduction details, and flag missing information.
For a feature request, focus on the use case and desired outcome.
```

Codex may select `en-technical-writing` for requests such as:

```text
Review this API reference for grammar, terminology, heading structure, and consistency.
```

```text
Write a concise troubleshooting guide for this Node.js CLI.
```

```text
Improve this React tutorial without changing its technical meaning.
```

Its source manifest records the official [Google developer documentation style guide](https://developers.google.com/style), [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/), and [React documentation](https://react.dev/) pages used to derive the rules. It also records the pinned React commit-history study, selected public PR checks, and the limits of the PR-writing evidence. A separate three-year React issue study supports the issue workflow and optional profile.

### `zh-technical-writing`

```text
$zh-technical-writing

Review and improve this Chinese technical document written in Markdown.
```

```text
$zh-technical-writing

保持技术内容不变，参考我常用的故障排查文章结构重写这篇文章。
```

Codex may select `zh-technical-writing` for requests such as:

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
- 整体评价：满意
```

Codex may select `zh-restaurant-reviews` for requests such as:

```text
根据这些用餐信息，写一条自然的中文 Google Maps 餐厅评价。
```

```text
优化下面的餐厅评价，使内容更自然，但不要增加原文没有提到的事实。
```

```text
参考日本咖啡店相关案例的风格，生成一条 80～120 字的小红书文案。
```

## Develop and validate

No package installation is needed. The repository validator uses only Node.js built-in modules.

```bash
npm run validate
npm test
```

The validator checks the plugin manifest, skill layout and frontmatter, safely detectable local Markdown references, temporary files, likely secrets, and machine-specific paths.

## Source of truth

The canonical `prefer-mazey` skill is maintained in the Mazey repository under `.agents/skills/prefer-mazey/`.

The public copy in this repository is synchronized from Mazey. Changes to the skill should be made in the Mazey source first so they are not overwritten.

Contributors should propose canonical `prefer-mazey` changes in [chengchuu/mazey](https://github.com/chengchuu/mazey) and then synchronize the complete skill directory. Skills without an external canonical source may be authored directly in this repository.

The canonical `prefer-layer` skill is maintained in the layer-esm repository under `.agents/skills/prefer-layer/`. The public `skills/prefer-layer/` directory is a synchronized copy, not an independent implementation. Contributors should make skill changes in [chengchuu/layer-esm](https://github.com/chengchuu/layer-esm/tree/main/.agents/skills/prefer-layer) and run its synchronization command before updating this repository.

## Contributing and license

See [CONTRIBUTING.md](guides/CONTRIBUTING.md) for naming, frontmatter, validation, and source-of-truth rules. By participating, follow [CODE_OF_CONDUCT.md](guides/CODE_OF_CONDUCT.md). Security concerns belong in the private process described by [SECURITY.md](guides/SECURITY.md).

This repository is available under the [MIT License](LICENSE).
