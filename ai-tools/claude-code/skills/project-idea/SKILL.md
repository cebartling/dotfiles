---
name: project-idea
description: Capture a new personal project idea as a note in the user's Obsidian vault under `Software Engineering/Interesting Project Ideas/`, interviewing the user to fill gaps, always with Obsidian frontmatter and callouts, and indexing it in that folder's `Ideas.md`. Use when the user invokes /project-idea, asks to "add a project idea", "write up an app idea", or "create a note for a new idea" in that directory.
tools: Bash, Read, Write, Glob, Grep, AskUserQuestion
---

# project-idea

Turn a project idea into one note in the ideas folder of the user's Obsidian vault, then add it to
the folder's index. The note always has YAML frontmatter and uses Obsidian callouts for its
content.

## Locations

- Vault root: `~/Documents/Default/`
- Ideas folder: `~/Documents/Default/Software Engineering/Interesting Project Ideas/`
- Index: `Ideas.md` in that folder

This skill writes only two files: the new note and `Ideas.md`. It never touches git, and nothing
outside the ideas folder.

## Workflow

### 1. Gather what the user already gave

Read the argument and the user's message. Pull out:

- **Title**: the idea's name (e.g. "Weightlifting App").
- **Summary**: what it is, in a sentence.
- **Goals**: what it should achieve.
- **Features**: concrete capabilities.
- **Platforms, tech stack, inspiration/links, open questions, next steps**: only if mentioned.

Never add a feature, goal, technology or link the user did not state or confirm. A short idea
gets a short note.

### 2. Find related notes

Search the vault for existing notes on the same subject: names in the ideas folder, then a grep
for the idea's key terms (platform, domain, core technology) across the vault. Skip `.obsidian/`,
`.trash/` and the `Daily/` and `Consulting/` journals; journal entries are not reference notes.

```bash
cd "$HOME/Documents/Default"
grep -rliE '<term1>|<term2>' --include='*.md' . | grep -vE '^\./(\.obsidian|\.trash|Daily|Consulting)/'
```

Keep at most five candidates whose subject really overlaps the idea. Record each by its note name
(filename without `.md`).

### 3. Interview, in one round

Ask about gaps with a single `AskUserQuestion` call of at most four questions. Ask only about what
is missing or unclear, in this priority order:

1. **Title**, if none was given.
2. **Core problem or goal**, if the idea's purpose is unclear.
3. **Platforms**, if unstated and relevant (iOS, watchOS, macOS, web, CLI…).
4. **Features**, if fewer than two were given.
5. **Optional sections**: one multiSelect question offering Tech stack, Open questions, Next steps,
   and Inspiration/links, asking which the user wants to add details for. The user types those
   details into "Other" or answers in a follow-up message.
6. **Related notes**: if step 2 found candidates, a multiSelect question listing them so the user
   picks which belong in `related:`.

If the user gave enough for everything above, skip the interview. Ask a second round only if an
answer leaves the title or the goal unknown.

### 4. Check the target

The note is `{Title}.md` in the ideas folder, Title Case as the user wrote it (e.g.
`Weightlifting App.md`). If that file already exists, stop and ask the user whether to pick a
different title. Never overwrite an existing note.

### 5. Write the note

Use this template. Today's date comes from `date +%Y-%m-%d`.

```markdown
---
title: {Title}
aliases:
  - {2–4 alternate names the note could be searched by}
tags:
  - project-idea
  - {platform, domain and technology tags}
created: {YYYY-MM-DD}
updated: {YYYY-MM-DD}
status: idea
related:
  - {note names the user confirmed}
---

## Introduction

{One paragraph: what the app or tool is and what it does.}

> [!info] Goals
>
> - {goal}
> - {goal}

---

## Features

> [!example] {Feature name}
>
> {One or two sentences on what it does.}

> [!example] {Feature name}
>
> {…}
```

Optional sections go after Features, **only when the interview produced content for them**. Never
write an empty section, a placeholder or an invented entry. Use this order and these callout
types:

```markdown
## Tech stack

> [!abstract] Tech stack
>
> - {language, framework or service}

## Inspiration

> [!quote] Inspiration
>
> - [{name}]({url})

## Open questions

> [!question] Open questions
>
> - {unresolved decision}

## Next steps

> [!todo] Next steps
>
> - [ ] {first step}
```

Frontmatter rules:

- The keys match the vault's existing notes (e.g. `Software Engineering/Tools/dotfiles.md`):
  `title`, `aliases`, `tags`, `created`, `updated`, `status`, `related`, in that order.
- `tags` are lowercase and hyphenated, led by `project-idea`, about eight at most, and every tag
  must be supported by the idea's content.
- `status` is always `idea` for a new note. The vault's later stages are `in-progress` and
  `complete`.
- `related` holds plain note names, not `[[wikilinks]]`, matching the vault's convention. If none
  were confirmed, leave the key out rather than writing an empty list.
- `aliases` are alternate names for the same idea (e.g. "Lifting app"), never new scope.

The file ends with a trailing newline.

### 6. Index it in Ideas.md

`Ideas.md` holds two numbered lists of loose ideas and, at its end, a `## Idea notes` section that
indexes the idea notes. Read the whole file, then:

- If there is no `## Idea notes` heading, add one at the end, separated from the existing content
  by a blank line.
- Append `- [[{Title}]] — {one-line summary}` as the last line of that section.

Everything else in `Ideas.md` must stay byte-for-byte identical, trailing whitespace included.
Write the whole file back with a trailing newline. If an entry for this title already exists, leave
it alone.

### 7. Report

Two or three lines: the new note's path, which optional sections it got, the `related:` notes, and
that `Ideas.md` was updated. Don't paste the note back.

## Guardrails

- Never invent content. Everything in the note traces to the user's words or interview answers.
- Never overwrite an existing note.
- Never edit an existing idea note; this skill only creates new ones.
- Write only inside the ideas folder.
