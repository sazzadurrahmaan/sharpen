# Per-class checklists

Read only the section for the class you picked. Each is the delta on top of the
core procedure, not a replacement for it.

- **Code work:** Debugging / bug fix · Feature implementation · Refactoring ·
  Code review · Resolving review feedback · UI / design work · Testing ·
  Performance · Security / sensitive data · Git / CI / deployment
- **Other work:** Documents and files · Writing · Data and analysis · Research ·
  Design and visuals · Video and audio · Actions in tools · Plans and decisions ·
  Any other class

The sections under "Other work" end with a **Bar**: the candidate lines for
`## Standards`. Take only the lines the agent could break on this task and write
them in the task's own nouns. Code work has one fixed bar, the code bar in the
core procedure, so its sections carry none.

---

## Debugging / bug fix

Shape: **symptom → repro → code path → root cause → fix → verification.**

- Never encode the user's suspected cause as fact. Keep it as a named hypothesis.
- Require the cause to be confirmed against the code before the fix is written.
- Ask for the smallest correct fix, not the smallest edit. Those differ: an
  optional chain that hides an undefined is small but wrong.
- Name the tempting-but-wrong fix when there is an obvious one.
- Verification must include the original failing case *and* the behavior nearest
  to the change.
- If the project has tests, ask for a regression test that fails before the fix.

## Feature implementation

Shape: **outcome → existing related code → extension point → implementation → verification.**

- Describe the outcome, not the files. Let the agent find the integration point.
- Require a look at how similar features are already built before any new file.
- If the user proposed a design, preserve it verbatim but mark it as a suggestion
  subject to existing conventions.
- Add a scope fence — feature work is where scope creep is worst.
- Verification is the user-visible behavior, not "the code compiles".

## Refactoring

- State the behavior that must be identical afterward. This is the whole contract.
- Name the boundary: which modules are in scope, which are explicitly not.
- Require the existing tests to pass unchanged. If the tests must change, that is
  a signal the refactor changed behavior — ask for it to be called out.
- Forbid opportunistic fixes bundled into the refactor.

## Code review

Shape per finding: **issue → evidence → impact → recommended direction.**

- Require reading the actual implementation, not just the diff, where the diff
  touches shared code.
- Rank by severity and separate blocking from optional.
- Forbid style preferences reported as defects unless they violate a documented
  project convention.
- Forbid rewrite suggestions without a concrete stated reason.
- Forbid speculative findings — "this could be a problem if" needs a real path.

## Resolving review feedback

- Convert each comment into: locate → verify the concern is real → fix → check
  regressions → confirm resolved.
- Explicitly permit pushing back: if the code disproves the reviewer, say so
  rather than changing code to match.
- If two pieces of feedback conflict, surface the conflict instead of silently
  picking one.
- Preserve the reviewer's exact technical wording where it carries a requirement.

## UI / design work

- The provided design is the source of truth for layout, spacing, hierarchy.
- The existing token system is the source of truth for values. Forbid hardcoded
  hex, px, and font stacks lifted from a screenshot.
- Require reading the existing component and the design system before new markup.
- List the behavior that must survive: interaction states, responsive behavior,
  accessibility attributes, form or selection logic.
- If a Figma or design-tool reference is available, require inspecting it rather
  than eyeballing a screenshot.
- Forbid fabricating copy, data, or imagery. Placeholder content must look like
  placeholder content.

## Testing

- Follow the project's existing framework, structure, naming, and fixtures.
- For a bug fix, the valuable test is the one that fails before the fix.
- Forbid tests that assert implementation details rather than behavior.
- Forbid coverage-padding tests unrelated to the change.

## Performance

- Require a measurement before the change and the same measurement after.
- Require the bottleneck to be located, not guessed.
- State the acceptable behavior trade-off, if any. Usually: none.
- Forbid micro-optimizations that hurt readability without a measured win.

## Security / sensitive data

- Preserve existing authentication, authorization, and validation boundaries.
- Forbid weakening validation or access control to make a feature work; if the
  boundary genuinely blocks the requirement, require it be raised, not bypassed.
- Forbid logging, echoing, or committing secrets, tokens, keys, or personal data.
- Follow the project's existing security patterns rather than inventing new ones.
- Include this section only when the task actually touches a security boundary.

## Git / CI / deployment

- Preserve branch names, PR numbers, issue numbers, commit SHAs, and tags exactly.
  Never invent them.
- Include git operations only if the task actually requires them.
- For config and infrastructure changes, verification means checking the resulting
  state, not that the command exited zero.
- Destructive or irreversible operations get an explicit confirmation step.

---

## Documents and files

PDF, Word, slides, spreadsheets, reports, forms.

Shape: **reader and use → source content → structure → layout → render → look at every page.**

- Name the reader and the use (print, screen, attachment, submission) when the
  user gave them. When they did not, hand the choice to the agent in the open.
- The content comes from the user's material. Require reading all of it first.
  A gap gets reported, not filled with invented facts, figures, names, or dates.
- Where the user supplied wording, it stays their wording. Restructuring is not
  rewriting.
- Name the output: file type, file name, where it is saved.
- A file that will be edited later needs real structure: heading styles, real
  tables, live formulas — not text boxes and typed-in totals.
- A template, brand guide, or earlier version, when one exists, is the source of
  truth for the look.
- The tempting wrong move is producing the file and reporting success unseen.
  Verification is opening the rendered file and looking at every page or slide.

**Bar**

- Every fact, figure, and name comes from the supplied material; nothing invented.
- One consistent look throughout: fonts, heading sizes, spacing, colors.
- Clean pages: nothing cut off or overlapping, no table row split across pages,
  no heading stranded at the foot of a page.
- Readable at the size it will be used.
- PDF: text stays real text, selectable and searchable.
- Spreadsheet: totals and derived values are formulas, not typed numbers.
- Slides: one idea per slide; text large enough to read from the back of a room.

## Writing

Emails, messages, posts, articles, documentation, scripts, translations.

Shape: **reader → purpose → the one main point → voice → length → read-back.**

- Say who reads it and what they should know or do afterwards. Everything else
  follows from that.
- The user's facts, names, numbers, and commitments stay exact. Forbid added
  claims, promises, reasons, or praise.
- A hedge is information: "probably Tuesday" must not come out as a promise.
- When the user supplied a draft, the job is editing in their voice, not a
  rewrite, unless they asked for a rewrite.
- Name the channel. An email, a chat message, and a public post have different
  shapes and lengths.
- Give length in concrete terms when the user implied one ("short", "one page").
- The tempting wrong moves are padding, stock openers and closers, and a
  better-sounding sentence that says something the user did not mean.
- Text that goes to other people stops at a draft unless the user asked for it
  to be sent or published.

**Bar**

- Says what the user meant, and nothing they did not say.
- The main point is in the first lines.
- Plain words in the user's voice; no stock opener or closer.
- Fits the channel and the stated length.
- Names, numbers, dates, and links match the source exactly.

## Data and analysis

Shape: **question → what the data is → method → result → cross-check → what it does not show.**

- State the question the numbers must answer. "Analyze this" is not a question.
- Require a look at the data before any analysis: columns, units, date range,
  missing and duplicated rows.
- Numbers are computed by running the calculation, never estimated or read off
  by eye.
- The source stays untouched: work on a copy.
- A suspected cause is a hypothesis to test against the data, same as a
  suspected root cause in a bug.
- The tempting wrong moves are silently dropping bad rows, mixing units or
  currencies, reporting correlation as cause, and a chart whose scale flatters
  the story.
- Verification is a cross-check: totals reconcile with the source, and one
  result is traced back to its rows.

**Bar**

- Every number is computed from the data and can be traced back to it.
- Cleaning steps, filters, and exclusions are stated, with row counts.
- The original data is not modified.
- Charts have labeled axes, units, and an honest scale.
- Correlation is not reported as cause; limits of the data are stated.

## Research

- Separate what is known from what is assumed.
- Anchor the question to this project's actual constraints, not the abstract case.
- When the question is about a project, require checking its current state
  first — it often decides the answer.
- Demand a recommendation plus what would change it. A comparison matrix with no
  verdict is a non-answer.
- Require stating uncertainty where the evidence is thin, instead of hedging
  everything uniformly.
- Do not inflate a factual lookup into a research project.

**Bar**

- Each claim that decides the answer names its source.
- Current facts (prices, versions, who holds a role) are checked, not recalled.
- One recommendation, the reasons that decide it, and what would change it.

## Design and visuals

Posters, social graphics, logos, illustrations, mockups made outside a codebase.
UI work inside a codebase is "UI / design work" above.

- Purpose, audience, and where it will be shown (size, format, platform) decide
  the design. Take them from the user's text, or hand the choice to the agent
  in the open.
- Supplied brand assets, colors, and fonts are the source of truth.
- Text in the design is the user's text, letter for letter. Placeholder content
  must look like placeholder content.
- A reference image is a direction for layout and mood, not something to copy.
- Name the output: format and exact size.
- Verification is looking at the rendered result at its real size.

**Bar**

- One clear focal point; the reading order is obvious.
- Text is legible at the size it will be seen, with enough contrast.
- Uses the supplied colors, fonts, and assets.
- Exact size and format for the place it will be used.
- All wording and spelling match what the user gave.

## Video and audio

- Platform, aspect ratio, and length decide the edit. Take them from the user's
  text, or hand the choice to the agent in the open.
- Separate what is supplied (footage, voice, music, script) from what has to be
  made.
- On-screen text and captions carry the user's wording, spelled correctly, and
  stay inside the safe area of the platform.
- Footage, music, and images are ones the user supplied or has the right to use.
- The tempting wrong move is exporting without watching. Verification is playing
  the final file from start to end.

**Bar**

- Right aspect ratio, resolution, and length for the platform.
- Speech is clear and level; music never covers the voice.
- Captions match the audio and stay inside the safe area.
- Cuts are clean: no flash frames, no black gaps, audio in sync.

## Actions in tools

Sending, scheduling, booking, filing, configuring, migrating, automating.

Shape: **goal → current state → exact action → confirmation point → resulting state.**

- Name the exact target: which account, recipient, calendar, workspace, or
  environment.
- Require reading the current state before changing it.
- Anything sent to other people, paid for, deleted, or hard to undo gets a
  stop-and-confirm step: prepare it, show it, wait.
- Words sent in the user's name are the user's words, unchanged.
- Verification is the resulting state read back (the event exists, the message
  is in Sent, the setting shows the new value), not "the call succeeded".

**Bar**

- Only the named target is touched.
- Nothing irreversible happens without confirmation.
- The result is confirmed by reading it back.

## Plans and decisions

Roadmaps, task breakdowns, estimates, strategies, choices between options.

- State the goal the plan serves and the limits the user gave: deadline, people,
  budget.
- Separate the user's facts from assumptions, and require assumptions to be
  listed.
- For a decision, demand one recommendation with its reasons, not a menu.
- The tempting wrong moves are a generic best-practice plan that ignores the
  user's situation, and invented dates, costs, or estimates.

**Bar**

- Every step is concrete enough to start: what, in what order, depending on what.
- Assumptions are listed and separate from facts.
- Dates, costs, and estimates come from the user or are marked as estimates.

## Any other class

When no section fits, build the checklist from step 3 of the core procedure.
Name the specialist for this work and write down, in a line each:

1. the one input or source of truth they would insist on seeing first;
2. the two ways an agent most often gets this work wrong;
3. the check they would run before handing the result over.

Those lines are the checklist. The Bar is two or three properties any good
result of this kind has, each one something the agent could break.
