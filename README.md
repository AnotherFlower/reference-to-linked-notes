# Reference to Linked Notes

Turn reference materials or a single concept into an atomic, verifiable knowledge base for any agent platform that supports the Agent Skills convention.

## What it does

- Extracts concepts from PDFs, web pages, videos, transcripts, and other readable sources.
- Researches a single concept or definition with authoritative, cross-checked sources.
- Builds natural Obsidian Markdown with frontmatter, aliases, wikilinks, tables, diagrams, and useful media.
- Merges existing notes conservatively and reports ambiguity, conflicts, broken links, and unverifiable sources.

Concept-only requests produce a research draft in the conversation first. Files and attachments are written only after the user confirms the draft.

## Installation

Copy this directory, including SKILL.md, into the skills directory used by your agent. The exact directory depends on the host application. Codex can use the directory under its skills root; other Agent Skills-compatible tools can load SKILL.md directly. The agents/openai.yaml file is optional Codex metadata and is not required by other platforms.

The skill may use a PDF extractor, web content extractor, browser, and Obsidian CLI when those tools are available. It should report unavailable tools rather than inventing extracted content.

## License

MIT
