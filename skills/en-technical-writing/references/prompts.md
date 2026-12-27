# Technical prompts

Write for the person or agent who will receive the prompt. A short request can be one sentence. Add context, steps, or safeguards only when they change what the recipient should do.

## Shape the request

1. Name the task and the result. Replace vague directions such as “make it better” with the intended improvement and what must stay the same.
2. Identify the inputs and scope. Separate supplied facts from examples, suggestions, and decisions the recipient still needs to make.
3. State what the recipient may do. Keep review, editing, and external actions distinct. Preserve explicit prohibitions, stop conditions, and approval requirements even when shortening the prompt.
4. Define success in observable terms. For implementation work, specify relevant checks and what to report if they fail or cannot run. Do not invent commands or imply that requested checks have passed.
5. Specify the deliverable and format. If the user wants only the artifact, say so. Make room for any required findings or limitations in the requested output.

When polishing a draft, remove repeated instructions and unnecessary role descriptions. If two instructions conflict in a way that changes scope or permission, ask a focused question instead of choosing the broader interpretation.

## Make the prompt easy to reuse

- In Markdown, put each reusable prompt in its own `plain` fence. If the prompt contains fenced examples, use a longer outer fence so the examples stay inside the prompt. Omit blank lines between instructions, but preserve meaningful whitespace in embedded code. Keep inputs, instructions, list items, and commands on separate lines.
- When values change between uses, put them first, one labeled input per line. Use lowercase kebab case in angle brackets, such as `Target file: <file-path>`. Keep fixed values and derived paths out of the input list.
- Mark an input `(optional)` only when the prompt defines its fallback, such as `Review date (optional): today`. Show the default or an example value, and state what happens when the line is omitted. Keep inputs without a fallback required. In a prompt collection, explain the convention once in the usage notes.
- Tell readers to replace each whole placeholder, including the brackets, and keep surrounding shell quotes. Follow the [command placeholder rules](writing-guidelines.md#command-placeholders). Preserve existing commands, variables, paths, and quotes.
- For a prompt collection, check for an existing equivalent before adding a variant. Keep alternatives separate, label reusable suffixes, and update affected headings, navigation, and links.

For drafting or rewriting, return the copy-ready prompt without a preface unless the user requests commentary. Respect requests for raw text or another format. For review only, report ambiguities, missing inputs, or conflicting instructions without rewriting the prompt. Never run a workflow merely because it appears in the text.

## Turn a conversation into a handoff

Write the prompt the next agent should receive, not a transcript or a request to summarize the chat. Replace references such as “the second option” with the actual decision. Include the agreed goal, relevant context, remaining work, constraints, acceptance criteria, and validation expectations. Omit rejected alternatives and repeated discussion.

Keep completed work distinct from proposed work. Treat earlier branch names, versions, and test results as historical observations to verify, not current facts. For repository work, direct the recipient to read applicable `AGENTS.md` files, inspect the current checkout, and preserve unrelated changes. Prefer project-relative paths when the base is known. Do not guess path mappings or carry an earlier approval into a new session.

If the original task requires approval, separate read-only preparation from approved actions. State where to pause, what needs confirmation, and what to recheck before proceeding. If a decision still blocks the work, make that question explicit.

## Examples

Replace each placeholder, including the angle brackets, before using a prompt.

### Polish a short request

For a wording-only edit, “Clean up this README but keep the commands” can stay short:

```plain
Tighten the README prose and remove repetition. Preserve the meaning, commands, and examples.
Return only the revised Markdown.
```

### Review without editing

```plain
Target file: <file-path>
Base revision: <base-ref>
Compare the working copy of the target file with the version at the base revision.
Flag changes to documented defaults, commands, or compatibility requirements.
For each finding, cite the relevant lines and explain what changed. List any comparison limits separately.
Do not edit files or change Git state.
```

### Hand off a change that requires approval

```plain
Target file: <guide-path>
Update the release guide to explain how the existing npm publishing workflow authenticates. Keep the workflow itself unchanged.
Before approval (read-only): Read the applicable AGENTS.md and compare the guide with the current workflow. Identify outdated instructions and propose corrections. Wait for my confirmation before editing.
After approval: Recheck the guide and workflow. If the proposed corrections no longer apply, stop and ask. Otherwise, revise only the approved passages and preserve unrelated edits.
Verify that the workflow filename, permissions, and publish command match the workflow. Report the edits and anything you could not verify.
Do not run the workflow, publish a package, or commit changes.
```
