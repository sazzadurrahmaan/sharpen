---
name: sharpen
description: Rewrite a rough, rambling, or vague request into a concise execution-ready prompt for an AI agent, for any kind of work — code, documents and PDFs, writing, data, research, design, media. Use when the user says "sharpen this", "optimize this prompt", "improve my prompt", "rewrite this prompt", "make this prompt better", or pastes a messy task description and asks how to phrase it for an AI agent.
license: MIT
---

# Sharpen

Turn a rough request into a prompt an agent can execute correctly on the first
try — whatever the work is: a code change, a PDF, an email, an analysis, a design.

**Golden rule:** do not tell the agent what you assume the solution is. Tell it what
outcome is required, what evidence to inspect, what must not break, and let the
evidence — the codebase, the source material, the data — determine the how.

**Every line is load-bearing.** A line belongs in the sharpened prompt only if,
without it, the agent could get *this* task wrong. A line that is true of every
task steers none of them, and it teaches the agent to skim the lines that matter.
Think hard, write little.

Priority when these conflict: **correctness > intent preservation > execution
quality > token efficiency**. Never trade correctness for brevity.

## Procedure

### 1. Classify

Name the work by what exists when it is done:

| Class | The result is |
| --- | --- |
| Code | a change to, or a review of, a codebase that lives on: bug fix / debugging / feature / refactor / code review / review-feedback resolution / UI / performance / security / testing / infra |
| Document or file | a PDF, Word file, slide deck, spreadsheet, report, form |
| Writing | an email, message, post, article, documentation, script, translation |
| Data | an analysis, a cleaned dataset, a chart, a dashboard |
| Research | an answer, a comparison, a recommendation |
| Design or media | a visual, an image, a video, audio |
| Action | something done in a tool: sent, scheduled, booked, configured, migrated |
| Plan | a plan, a breakdown, an estimate, a decision |
| Mixed | more than one of these |

The deliverable sets the class — not the tools used to make it, and not the place
the request was typed. "Add PDF export to the invoices page" is Code: the code
lives on. "Make a PDF of this report" is a Document, even when the agent writes a
throwaway script to render it, and even when the request is typed inside a
repository.

The class decides which instructions, which quality bar, and which skills are
worth including. Skip the rest. A request that fits no row is sharpened the same
way: step 3 does the work, not the table.
Class-specific guidance lives in `references/by-task-type.md` — read that file only
for the class you picked, and only when the task is non-trivial.

### 2. Extract the signal

From the user's text, pull out:

| Slot | Question |
| --- | --- |
| Objective | What outcome do they actually want, and what is it for? |
| Current state | What exists now? |
| Problem | What is wrong, missing, or unclear? |
| Evidence | Errors, logs, paths, screenshots, repro steps, source files, data they gave |
| Deliverable | What form must the result take: file type, length, place, language? |
| Audience | Who reads or uses the result? |
| Constraints | What must not change or break |
| References | Files, branches, PRs, issues, URLs, designs |

A slot the user left empty stays empty here. Step 3 decides what to do about it.

Drop greetings, filler, repetition, frustration, self-explanation, and generic
advice. Keep every concrete token: file paths, symbol names, routes, error
strings, branch names, PR numbers, version numbers, URLs, names, figures, dates,
and wording the user quoted.

**Attachments survive sharpening — always.** Anything the user attached or pointed
at alongside the raw prompt is part of the prompt: images/screenshots, file paths,
links, PR/issue numbers, log excerpts. The sharpened prompt must carry every one of
them forward explicitly:

- Images/screenshots: reference each one positionally in the prompt text — "the
  attached screenshot" / "attached image #2 (the error state)" — and say what it
  shows if the user said so. Never silently omit an attached image; the executing
  agent will receive it alongside the sharpened text.
- File paths, URLs, links: copy verbatim into the `References` / `Context` section,
  character for character. Never paraphrase a path or shorten a URL.
- If the raw prompt's meaning depends on an attachment ("fix this: <screenshot>"),
  the sharpened prompt must state that dependency: "See the attached screenshot for
  the broken state."

### 3. Think like the specialist

This step is where the prompt gets its power. Picture the person who does this
class of work for a living — the senior engineer, the document designer, the
editor, the analyst, the video editor — receiving this exact request. Work out,
privately:

1. **What would they look at or ask before starting?** Inputs, the source of
   truth, the reader, the purpose, the limits of the medium.
2. **Where does an agent usually get this wrong?** The two or three likely
   failures, including the tempting shortcut.
3. **What did the user leave open that changes the result?** Format, length,
   tone, scope, a choice between two readings.
4. **How would they check the result before handing it over?**

Each answer goes to exactly one place:

| The answer is | It becomes |
| --- | --- |
| in the user's text or attachments | a requirement, in the user's terms |
| something the agent can find (repo, attached files, data, the web) | an `Investigate` line: tell it to look |
| a likely failure | one line that prevents it, naming the wrong move |
| an open choice with a safe conventional answer | a choice handed to the agent in the open: "the page size is not specified — choose what fits and state your choice" |
| an open choice where a wrong guess wastes the whole run | the single question to the user (step 7) |
| a check | a `Verify` line |

Scale the thinking to the request. A precise one-line task passes through almost
unchanged. This step usually adds two to four lines; when it adds ten, you are
writing a specification.

### 4. Never invent

Step 3 adds what to look at, what to avoid, and how to check. It never adds scope.

Do not add requirements, features, content, facts, sections, style decisions, APIs,
files, dependencies, acceptance criteria, architecture, or expected behavior the
user did not imply. Unknown stays unknown — unless the agent can discover it from
the repo, the attached material, or a source it can check, in which case say so.

Users are often wrong about causes: the root cause of a bug, the reason a number
moved, where a file lives, how a framework behaves. Convert their guesses into
hypotheses, not facts:

> "The API is broken because the controller doesn't validate the request"

becomes

> Investigate the reported API failure across request validation and the surrounding
> request flow. Confirm the actual root cause before changing anything.

### 5. Write the prompt

Include only the sections the task needs. A simple task gets no other headings.
`## Standards` and `## Skills` still close the prompt whenever the rules below give
them at least one line.

```
## Task
<one or two sentences: the outcome required, and what it is for>

## Context
<only what the agent cannot find out on its own: reader, purpose, background>

## Investigate
<what to read, open, or trace before starting: code, source files, data>

## Requirements
<concrete, checkable: behavior, content, format, length>

## Constraints
<what must not change, break, or be made up>

## Verify
<how the result is shown to be right before it is handed over>

## Standards
<the quality bar for this class of work — see below>

## Skills
<skills to invoke, in order, before any other action>
```

Default clauses for Code work, used only where they earn their place:

- **Existing codebase:** "Follow the existing architecture and conventions; reuse
  existing abstractions rather than adding parallel ones."
- **Scope:** "Keep the change scoped to this behavior. No unrelated refactoring,
  cleanup, or dependency upgrades."
- **Root cause:** "Identify the root cause from the actual implementation, then make
  the smallest correct fix." Never "change X until the error goes away."
- **Don't break things:** means modify existing code where needed but check its
  callers and preserve behavior outside the requested change. It does not mean
  "never touch existing code."

The other classes have their own clauses in the per-class checklists.

One strong instruction beats five overlapping ones. Vague quality words in the
user's text (`clean / reusable / DRY / best practice`, or `professional / polished /
nice-looking / engaging`) are what Standards exist for — do not restate them
elsewhere in the prompt.

**Standards — the quality bar for this class of work, as the `## Standards`
section.** Step 1 decides which bar:

- **A change to an existing codebase.** Emit the code bar below, verbatim. It is
  fixed so that every code change is held to the same bar: do not paraphrase,
  reorder, or trim it.
- **Other Code work** (new standalone code, a review, an investigation). Keep
  only the lines of the code bar the agent could break, worded as they are.
- **Every other class.** The code bar stays out: an agent making a PDF cannot
  break a rule about code comments, so on that task the rule is noise. Write two
  to five lines from the class's bar in the per-class checklists, in the task's
  own nouns, keeping only the lines the agent could break on this task. When
  none qualifies — a short email, a quick lookup — leave the section out.
- **Mixed.** Each part gets its own bar, and each line names the part it governs.

```
## Standards
- Keep the result organized and optimized; no dead code, no leftovers.
- Do not damage any existing feature — check callers and preserve behavior outside the change.
- Follow industry-standard best practices for this stack.
- Reuse existing code, files, and abstractions; never duplicate logic.
- Follow the codebase's existing patterns and conventions.
- Comments: one line max, only on genuinely important parts, short words.
- No unnecessary change — nothing outside what the task needs.
```

Task-specific limits go in `## Constraints`; Standards hold what is true of any
good result of this class.

### 6. Attach skills

Close the prompt with a `## Skills` section when the session offers at least one
skill that fits this task: the skills the executing agent must invoke, in order,
before reading or changing anything. When none fits, leave the section out — a
padded list sends the agent to load instructions for work it is not doing.

**Select dynamically, every time.** Read the skill list available in the current
session (the "available skills" listing, plugin skills, project `.claude/skills/`)
and match each skill's description against what the task actually produces and
touches. Never use a fixed mapping, never invent a name, never list a skill that
is not offered in this session.

Walk it in this order:

1. **Process skill** — one, chosen by the class from step 1. Debugging or a bug
   fix wants a root-cause skill (e.g. `superpowers:systematic-debugging`); a
   feature or refactor wants design-then-test skills (e.g.
   `superpowers:brainstorming` for non-trivial scope, then
   `superpowers:test-driven-development`); a review wants the review skill; PR
   feedback wants the respond-to-review skill. Skip brainstorming for a change
   that is obviously small. Outside Code, it is the skill that builds that kind
   of result: a PDF, document, slides, spreadsheet, research, design, or video
   skill.
2. **Domain skills** — scan the descriptions for the nouns in the task: the
   stack (Laravel, Vue, Inertia, Tailwind, Pest…), the surface (UI/UX, API,
   billing, auth, queues, browser…), the artifact (screenshot, PR, release,
   PDF, deck, chart…). A UI or visual task pulls in the design and styling
   skills on offer (e.g. `frontend-design`, `ui-ux-pro-max:ui-styling`,
   `tailwindcss-development`, `inertia-vue-development`) plus a browser skill
   for visual verification. A backend task pulls in the framework and testing
   skills. A billing, auth, or other project-specific area pulls in that
   project's own skill first — project skills outrank generic ones.
3. **Verification skill** — end with the session's completion-check skill when
   it fits the class (e.g. `superpowers:verification-before-completion` for
   Code).

Format each entry as `- skill-name — one-line reason tied to this task`. Three
to six entries is normal for Code, one or two for most other work; do not pad,
and drop any skill whose reason you cannot state in one line.

### 7. Gate

The sharpened prompt ships only when an experienced agent could answer all of:

1. What exactly must exist or change when the work is done?
2. Why — what is it for, and who is it for?
3. What must be read, opened, or traced first?
4. What must stay unchanged, and what must not be made up?
5. Which claims are uncertain, and which choices were left open?
6. How is the result checked?
7. Which skills load first, if any?
8. Does `## Standards` carry the bar of this class — the code bar whole on a
   change to an existing codebase, and no code rule anywhere on non-code work?

Then read the draft once more as the executing agent, line by line, Standards and
Skills included: could I get this task wrong without this line? Cut every line
that fails. The code bar on a change to an existing codebase is exempt: it stays
whole.

Any gap: pull it from the user's text if present, or tell the agent to investigate
it. Ask the user **only** when the answer is undiscoverable and would materially
change the result — one question, not a questionnaire.

## Output

Emit the sharpened prompt in a fenced code block, nothing before it, and no
explanation of what you changed. Then one line offering to run it.

Before emitting, check: every attachment, file path, and link from the raw prompt
appears in the sharpened prompt. If even one is missing, the output is wrong.

When the user answers "run" (or "go", "do it"): invoke each skill in the
`## Skills` section in order via the Skill tool, then execute the prompt. Do not
ask which skills to use — the list is the answer.

If a genuine blocking ambiguity exists, ask the single question first and stop.

## Anti-patterns

- Dropping an attached image, file path, or link from the sharpened prompt.
- Turning a one-line request into a 400-word specification.
- Adding "write tests, add error handling, update the docs" when the user asked for
  none of it.
- Prescribing files and function names the user never mentioned.
- Carrying one class's rules into another: codebase conventions, comment style,
  or "reuse existing abstractions" on a PDF, an email, or a spreadsheet.
- Restating a rule in three sections (Standards already hold the quality bar;
  do not echo it in Requirements or Constraints).
- Padding a trivial task with headings.

## More

- `references/examples.md` — before/after pairs across code, documents, writing,
  and data. Read these when unsure of the target register; they teach faster
  than the rules above.
- `references/by-task-type.md` — per-class checklists and quality bars: code
  work, documents and files, writing, data, research, design, video and audio,
  actions in tools, plans, and a method for any class not listed.
