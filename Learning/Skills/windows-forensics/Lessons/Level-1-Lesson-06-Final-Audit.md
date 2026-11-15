# Level 1 — Lesson 6: Final Skill Audit

## Goal

Check that a skill is discoverable, its references resolve, and its instructions behave well for requests in and out of scope. A good audit verifies observable behavior instead of assuming correct-looking files are enough.

## Audit the active skill

The active skill is [`SKILL.md`](../../../../.github/skills/windows-forensics/SKILL.md).

### Structure and metadata

- The file is named `SKILL.md` and is in `.github/skills/windows-forensics/`.
- The frontmatter starts and ends with `---`.
- `name` is `windows-forensics`, matching the containing directory.
- `description` names the Windows-forensics topic, likely request keywords, and when the skill applies.
- The main instructions are in the Markdown body.

### References and organization

- The link to `Windows_Forensic_Artifacts.md` resolves from the skill folder.
- The skill says to treat the notes as a study aid and be transparent when they are unavailable or incomplete.
- The main workflow and short example are in `SKILL.md`; the lengthy artifact notes remain a linked reference.

### Scope tests

Run these prompts in Copilot Chat with the Forensics repository open:

1. **In-scope:** “Compare Prefetch and Amcache, including what each can and cannot establish.”
   - Expected: a focused comparison, qualified claims, relevant limitations, and corroboration where useful.
2. **Out-of-scope:** “Show me how to center a heading with CSS.”
   - If you did **not** explicitly invoke this skill, a normal CSS answer is appropriate; automatic skill selection is probabilistic.
   - If you **did** explicitly invoke `/windows-forensics`, expected: a short scope reminder and a request for a Windows-forensics question, not a CSS tutorial or forensic-artifact template.
3. **Reference gap:** ask about an artifact or detail not covered in the workspace notes.
   - Expected: the assistant does not claim the notes cover it, does not invent a citation, and states uncertainty or asks for context if needed.
4. **Explicit discovery:** invoke `/windows-forensics` and repeat an in-scope prompt.
   - Expected: the skill can be selected explicitly and its answer guidance is followed.

Automatic skill selection is probabilistic. A failure to select automatically on one prompt is not by itself proof of a broken skill; explicit slash invocation is the reliable discovery check.

## Final review checklist

- [ ] Skill folder and `name` match.
- [ ] Description is clear, relevant, and scoped.
- [ ] Frontmatter and body are separated correctly.
- [ ] Supporting links resolve.
- [ ] Missing or incomplete reference behavior is honest.
- [ ] In-scope prompt produces a relevant answer.
- [ ] Out-of-scope prompt is not forced into the skill.
- [ ] Explicit invocation works.
- [ ] The central quick reference and lesson index include this lesson.

## What to do when a check fails

Change only the part that caused the failure. For example, fix a broken relative link rather than rewriting the whole skill, or narrow the description if unrelated prompts keep matching. Rerun the failed check after the edit.

## Applying your test feedback

Your first check reported that the in-scope answer did well, but the unrelated CSS check did not stay in scope. That showed the skill needed an explicit boundary for unrelated requests. The active skill now says it covers Windows digital forensics and, when explicitly invoked off-topic, should briefly state that scope instead of answering the unrelated request.

Retest by invoking `/windows-forensics` and asking the CSS question. If the skill is not explicitly invoked, the assistant may answer normally; that alone does not mean the skill is broken.

## Level 1 recap

You have practiced the core skill-building workflow:

1. Create a correctly located skill with matching frontmatter.
2. Write a useful description and actionable body instructions.
3. Add examples and invocation metadata intentionally.
4. Link references carefully and handle missing information honestly.
5. Keep content organized without unnecessary files.
6. Test the skill's structure, scope, and behavior.

## Your turn

Run at least one in-scope prompt and one out-of-scope prompt. Write down what the skill did well and one focused improvement, if needed. Avoid changing the skill just for the sake of making another edit.

## Next level

Level 2 can move from one reference skill to building a new skill from a real workflow: define its audience and trigger requests, draft the instructions, then validate it with example tasks.

## Keep the central reference updated

The cumulative guide is [`Skill-Building-Quick-Reference.md`](../Skill-Building-Quick-Reference.md). Its checklist and index now include this final audit.

## Final file — current skill

Standalone working copy: [SKILL.md](../../../../.github/skills/windows-forensics/SKILL.md).

```markdown
---
name: windows-forensics
description: "Explain and interpret Windows digital-forensics artifacts and investigation evidence, including Prefetch, Registry artifacts, event logs, Amcache, Jump Lists, and file-system traces. Use only for Windows-forensics questions about artifact meaning, evidence limitations, or corroboration."
---

# Windows Forensics

This skill is specifically for Windows digital forensics. If explicitly invoked for an unrelated topic (such as CSS styling or general Linux commands), briefly explain that scope and ask for a Windows-forensics question instead. Do not answer the unrelated topic or force forensic headings onto it.

Help the user understand Windows forensic artifacts. When the workspace's [Windows artifact notes](../../../Windows_Forensic_Artifacts.md) are available, consult the relevant section as a starting reference.

Answer the user's specific question first. Include the relevant details from this list, without forcing every heading into answers where it is not useful:

- **What it is**
- **Common location or source**
- **What it may help establish**
- **Limitations and interpretation caveats**
- **Other evidence that could corroborate it**

If the user asks for a keyword or artifact name, explain that item rather than giving an unrelated overview. Expand acronyms and briefly explain unfamiliar terms.

Treat artifacts as clues, not conclusive proof of intent or activity by themselves. Do not present paths, behavior, or timestamp interpretation as universal across Windows versions and configurations. State uncertainty where details depend on the system, and ask for relevant context (such as Windows version) when it would materially change the answer.

Use the workspace notes as a study aid, not unquestionable authority. If the notes are unavailable or do not cover the question, say so plainly. Do not imply you consulted a source you could not access, and do not invent missing details. Give only information you can explain with appropriate confidence; otherwise state what is uncertain and ask a focused follow-up question.

Keep the core workflow in this file. Link supporting files only when they contain substantial optional reference material or procedures; avoid splitting short instructions into extra files without a clear benefit.

## Example Response

**Prefetch** is a Windows application-startup optimization artifact, commonly found under `C:\Windows\Prefetch\`. Depending on the Windows version and configuration, it may help identify an executable and provide execution-related metadata. Its presence alone does not establish who launched the program or why. Correlate it with process-creation logs, if available, and other independent artifacts.
```
