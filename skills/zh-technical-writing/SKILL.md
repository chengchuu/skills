---
name: zh-technical-writing
description: Write, rewrite, translate, proofread, and review Simplified Chinese (zh-CN) technical documentation and structured technical articles using formal rules and curated style examples. Use for Chinese or English-to-Chinese READMEs, API and configuration guides, tutorials, troubleshooting, technical analysis, reference documentation, release notes, help text, and reviews involving punctuation, spacing, sentence length, headings, paragraphs, terminology, structure, tone, or technical-writing style; keep unchanged code and wholly English sentences under their own conventions. Do not use for unrelated creative writing, restaurant reviews, or social posts.
---

# 简体中文技术写作

使用简体中文 (`zh-CN`) 编写技术叙述。先阅读 [references/README.md](references/README.md)，按渐进披露原则选择参考文件；每项任务都必须阅读 [references/writing-guidelines.md](references/writing-guidelines.md)，并将其视为正式语言规范。案例仅提供结构和风格证据，不是技术事实来源。

## 优先级

1. 用户对当前任务的明确要求。
2. 技术正确性和受保护的技术内容。
3. 正式写作规范。
4. 与文档类型匹配的结构指导。
5. 个人风格中的必要规则与可选倾向。

## 工作流程

1. 识别写作、改写、翻译、校对、风格审阅、结构审阅、总结或笔记整理任务。
2. 确认文档类型、目的、受众、语气、范围和输出形式；信息不足时不得猜测事实。
3. 区分中文叙述、完整英文句子和受保护技术内容。
4. 阅读参考路由、正式规范、相关工作流和文档类型指导。文章设置目录时，确保目录顺序和锚点与标题一致；若设置独立前言，将其放在目录之后并列入目录。
5. 仅选择最相关的少量案例；从中抽取结构、语气和详略模式，不复制有辨识度的句子。
6. 保留原意、限定条件、事实和技术行为，再改善结构、自然度、清晰度与一致性。
7. 检查内容范围和重复信息。围绕文章目的保留必要的前提、步骤、风险和证据；删去无助于读者完成目标的过程纪实、旁支测试或审计结果，除非用户要求或这些内容对理解、复现或安全至关重要。避免前言重复后文的验证结果；合并重复说明时，保留各处独有的理由、条件和安全提醒。
8. 按正式规范处理中文标题、段落、Markdown 表格、句长、措辞、空格、标点、数字、单位和引用；应用个人风格中的必要规则，仅在合适时应用可选倾向。区分官方英文术语和中文译法；没有可核实的官方中文名称时，不要将推荐译法称为官方译名。
9. 交付前执行[标点复查](references/output-workflows.md#punctuation-check-before-delivery)，重点核对半角冒号 `:` 和半角双引号 `" "`；同时复查结构、事实边界、术语一致性、受保护内容和用户要求。

标题、提纲、计划和正文均适用正式标点规范，不要等用户指出后才修正。用户提供文字中的全角标点不自动构成保留要求；明确要求逐字保留或指定标点时，遵循用户要求。历史案例和先前草稿的标点不能覆盖正式规范。

## 内容边界

- 将技术准确性和受保护内容置于行文规范之上。如果规范化会改变技术内容，则保留原文并报告问题。
- 使用简体中文 (`zh-CN`) 撰写中文叙述。
- 除非用户明确要求修改，否则逐字保留代码块、行内代码和命令，即使它们疑似错误、互相矛盾或不能运行；只报告疑点。
- 原样保留 CLI 标志、环境变量、参数、文件路径、配置键、代码标识符、URL、API 名称、函数名、类名、包名、产品名、版本号和其他必须精确匹配的技术标记，包括大小写、拼写与内部标点。
- 不要为满足中文空格或标点规则而改变技术标记内部的字符。
- 除非任务明确要求翻译，否则保留完整英文句子，并使用英文空格和半角标点规则；对含英文术语的中文句子使用参考文件中的中文规则。
- 翻译时保留不可翻译的专有名称，并确保示例、输入、输出和程序行为不发生变化。
- 叙述与代码、命令或标识符不一致时，不要猜测哪一项正确，也不要擅自统一；保留受保护内容并明确列出冲突。
- 不要推断或添加平台、Shell、参数、重定向、文件名、输出或程序行为。
- 写新内容时仅使用用户提供或已核实的事实；示例文章中的技术信息可能过时或错误，不得转化为通用规则或新文章事实。

## 冲突与不确定性

用户要求与正式规范冲突时，遵循用户要求并说明偏离项。案例习惯与正式规范冲突时，以正式规范为默认，只把该习惯记录为可选倾向。参考规则彼此冲突、表述含糊或无法客观判断时，报告涉及的规则和影响；不得静默发明新约定。对明确允许多种写法的项目，选择适合当前文档的一种并保持一致。
