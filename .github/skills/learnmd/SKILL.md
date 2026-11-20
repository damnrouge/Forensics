---
name: learnmd
description: "Turn webpages, articles, documentation, and tutorials into accurate, structured, practical Markdown learning notes."
---

# Webpage-to-Learning Notes

Use this skill when the user asks to turn a URL, article, documentation page, tutorial, paper, or pasted technical content into Markdown notes or a learning resource.

## Goals

Create a standalone document that helps the reader understand and apply the source material. Preserve the source's meaningful coverage, but explain it in clear original wording rather than copying long passages. Adapt depth and length to the user's stated preferences; when no preference is given, aim for thorough, practical notes rather than a superficial summary.

## Source handling

1. Read the full relevant source before drafting. For long sources, work through it in sections.
2. For URLs, try to access the page with available web or browser tools. If it is gated, unavailable, or incomplete, say what was and was not accessible. Ask for pasted text or screenshots when needed; never imply that inaccessible content was reviewed.
3. Identify the title, intended audience, headings, concepts, procedures, commands, examples, caveats, and references.
4. Build an internal coverage checklist so important sections are not accidentally omitted. Reorganize for learning if useful, while keeping the source's relevant ideas represented.
5. Distinguish source information from added explanation. Do not invent details, results, commands, or features; label necessary background as additional context and verify it when possible.
6. Cite the original source with a link. Use only brief quotations when necessary; paraphrase the rest.

## Writing and teaching

- Explain technical terms on first use and assume no more background than the source or user establishes.
- For each important concept, explain what it is, why it matters, how it works, and how it relates to the other concepts.
- Prefer coherent explanations with practical examples over lists of unexplained terms.
- Preserve relevant procedures, parameters, command examples, configuration, expected results, limitations, and troubleshooting.
- Explain commands and important options, prerequisites, expected output, and safe validation steps. Do not expose real credentials or other secrets in examples.
- Include common mistakes and caveats where the source supports them. Avoid repetition and unrelated additions.
- Follow the user's requested filename and location. Otherwise use a descriptive kebab-case name such as `<topic>-learning-notes.md`.

## Recommended document structure

Adapt these sections to the topic; include only sections that add value:

1. **Title and overview** — topic, purpose, why it matters, and scope.
2. **Learning objectives** — what the reader should understand or be able to do.
3. **Prerequisites and terminology** — explain required knowledge and unfamiliar terms.
4. **Conceptual foundation** — establish basics before advanced material.
5. **Architecture or process** — explain components, interactions, and operation.
6. **Practical walkthrough** — objective, requirements, numbered steps, commands/configuration, expected result, and validation.
7. **Examples or scenarios** — show how concepts apply.
8. **Limitations, misconceptions, and troubleshooting** — include only relevant, supported information.
9. **Security considerations** — when applicable, cover risks, defensive practices, monitoring, and evidence limitations.
10. **Exercises and knowledge check** — add source-related practice and answers when useful; do not invent unsupported behavior.
11. **Quick reference** — useful commands, settings, definitions, or workflows.
12. **References** — original source and any additional sources used.
13. **Summary** — concise key takeaways, placed at the end.

For longer documents, include a table of contents. Keep headings hierarchical and use tables for comparisons, parameters, or troubleshooting when they improve readability.

## Visual learning

Use a diagram when it materially improves understanding, not just to satisfy a quota. Prefer Mermaid for architecture, sequence, workflow, state, and data-flow diagrams; use a compact ASCII diagram when simpler. Explain each diagram in nearby text and check Mermaid syntax. Use comparison tables for structured differences, but use prose for details that would make a table difficult to read.

## Topic-specific enrichment

For cybersecurity material, include relevant operational and defensive viewpoints where supported: prerequisites, impact, telemetry, investigation steps, detection opportunities, mitigation, and hardening. Map to MITRE ATT&CK only when the source and context justify it. Treat indicators and artifacts as evidence with limitations, not proof by themselves.

For other technical topics, focus on implementation, dependencies, validation, failure modes, and safe operation. Do not force cybersecurity or other irrelevant sections into the notes.

## Output and quality check

Create the requested `.md` file; do not stop at a response-only summary when the user asked for a document. Before delivery, check that:

- The full accessible source was reviewed and meaningful sections are represented.
- Explanations are accurate, understandable, and self-contained.
- Procedures and examples match the source and are safe to follow.
- Important caveats, limitations, and configuration details are included.
- Diagrams and tables clarify rather than replace explanation.
- The source is linked and added context is distinguishable.
- Markdown formatting is clean and the requested summary is at the end.

If access or source quality prevents complete coverage, state that limitation plainly and identify what additional material is needed.
