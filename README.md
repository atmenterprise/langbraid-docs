# LangBraid documentation

The documentation site for [LangBraid](https://github.com/atmenterprise/langbraid), a Java 21 framework for LLM agents that are easy to write, safe to pause and resume, and testable without calling a model.

It is built with [Mintlify](https://mintlify.com).

## Structure

| Folder | Contents |
| --- | --- |
| `index.mdx`, `why-langbraid.mdx`, `quickstart.mdx`, `installation.mdx`, `concepts.mdx` | Get started |
| `tutorials/` | One guide per feature |
| `examples/` | Runnable examples and recipes |
| `integrations/` | Model providers, run stores and OpenTelemetry |
| `developer/` | Architecture, internals and extending LangBraid |
| `reference/` | API, formats, configuration, roadmap and release notes |
| `snippets/` | Reusable content |
| `images/`, `logo/` | Diagrams and branding |
| `docs.json` | Navigation, theme and settings |

## Preview locally

Requires Node.js.

```bash
npx --yes mint@latest dev
```

Open `http://localhost:3000`.

## Check before you push

```bash
npx --yes mint@latest validate
npx --yes mint@latest broken-links
```

## Publishing

Install the Mintlify GitHub app from the Mintlify dashboard. Changes pushed to the default branch are then deployed automatically.

## Writing

See [AGENTS.md](AGENTS.md) for terminology, style and what to document.
