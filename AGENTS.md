> If you can run shell commands, run `mint instructions` before any Mintlify task. It prints current guidance for this CLI version.
> If `mint` is not installed or says "Unknown command", run `npx mint@latest instructions`.

# Documentation project instructions

## About this project

- This is the documentation site for [LangBraid](https://github.com/atmenterprise/langbraid), a Java 21 framework for LLM agents. It is built with [Mintlify](https://mintlify.com).
- Pages are MDX files with YAML frontmatter. Configuration lives in `docs.json`.
- The source of truth is the LangBraid repository. Check every class, method, default and behaviour against its code before documenting it.
- Tabs: **Guides** (get started, tutorials, examples), **Integrations** (models, stores, observability), **Developer guide** (internals and extending), **Reference**.
- Reusable content lives in `snippets/`. Images live in `images/`.

## Terminology

- "LangBraid", never "Langbraid".
- "agent", "run", "tool call", "model call", "run store", "journal", "run record", "pending decision": see `reference/glossary.mdx`.
- "model provider" or "provider" for Claude, OpenAI, Gemini, Ollama and Hugging Face. Use each provider's own product name.
- "approval" and "decision", not "human-in-the-loop", in headings.
- Use Java names exactly as in the code, in code formatting: `RunResult.AwaitingDecision`, `ToolEffect.SIDE_EFFECT`.

## Style preferences

- Use active voice and second person ("you").
- Keep sentences short: one idea per sentence. Prefer plain words.
- Use sentence case for headings. Don't put an H1 in the body; the title comes from frontmatter.
- Code formatting for file names, commands, paths, classes, methods and values.
- Every Java example should compile against the current API. Prefer complete, small examples.
- Use tables for options and defaults, `<Steps>` for procedures, `<CodeGroup>` or `<Tabs>` for per-provider variants, and mermaid for diagrams.
- Link to other pages with root-relative paths and no extension, such as `/tutorials/tools`.

## Content boundaries

- Document only public API: packages without `internal` in their name.
- Don't claim performance numbers, model names or provider features that haven't been checked.
- Mark planned features as planned. Use `snippets/prerelease.mdx` where a page depends on the unreleased version.
- Never include API keys, tokens or personal data in examples.

## Checks

```bash
npx --yes mint@latest validate
npx --yes mint@latest broken-links
```
