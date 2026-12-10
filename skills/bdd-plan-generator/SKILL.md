---
name: bdd-plan-generator
description: Turn an issue, bug or feature description into a BDD implementation plan, Gherkin scenarios that are the plan, and find the gaps (unhappy paths, edge cases, pitfalls, undefined terms) that would cause misunderstanding. Use for "BDD plan", "plan this bug/feature/issue", "write scenarios for", in any project.
---

# BDD plan generator

Turn an issue, bug or feature description into a plan made of Gherkin scenarios. The scenarios **are** the plan: each one is a unit of work that is done when it passes. The second half of the job matters as much as the first: find what the description leaves undefined, and close each gap with a scenario or a question, so whoever implements it can't misunderstand.

This skill plans. It does not change production code and does not write step definitions. Implementation comes afterwards (the project's own test/TDD agents, or a normal coding session).

## Input

One of:
- a path to an issue or bug file (e.g. `plan/bugs/<slug>.md`, `docs/issues/...`);
- pasted text of an issue, bug or feature request;
- a GitHub issue link or number (fetch it with `gh`), or a ticket from another connected tracker.

If nothing is given, look for the project's bug/issue folder or tracker, list the open items and ask which one.

## Step 1 — Understand the ask

1. Read the description in full, including linked images, screenshots, logs and related issues.
2. Write down, in a sentence or two each:
   - **Goal**: the user-visible behaviour that should be true afterwards.
   - **Current behaviour** (bugs only): what happens now.
   - **Terms used**: every noun or label the description relies on (screens, sections, states, buttons, fields, API names). Each gets checked against the code in step 3.

## Step 2 — Discover the project's BDD conventions

Read these before writing a scenario, so the output drops straight into the project. Don't assume a framework.

- **Feature files**: `find . -name "*.feature" -not -path "*/node_modules/*" -not -path "*/build/*"`. Note the folder, how features are split (by behaviour area or by screen), and the step wording style.
- **Docs on writing scenarios**: a README next to the features, `CONTRIBUTING`, `CLAUDE.md`, `AGENTS.md`, `.github/agents/*`, `.github/copilot-instructions.md`. These often hold a **step catalogue**, fixture names and tag rules. Reuse catalogue steps word for word.
- **Step definitions**: where they live and what helpers they wrap (cucumber-js, behave, pytest-bdd, SpecFlow/Reqnroll, Cucumber-JVM, godog, bdd_widget_test...). Search them for phrases you intend to reuse.
- **Tags**: how bug regressions are tagged (e.g. `@bug-NNN`, `@issue-123`), and tags for skipped work (`@wip`, `@blocked`, `@manual`). Find the next free bug/issue number the same way the project does.
- **Bug history**: a fixed-bugs log, closed issues or `git log --grep` for related past bugs and their root causes.

If the project has **no** BDD setup, still write standard Gherkin, mark every step `# new step`, and add one open question: where features and step definitions should live and which runner to use.

## Step 3 — Ground the ask in the code

Locate and confirm; don't audit.

1. The feature file that owns this behaviour, and scenarios that already cover part of it (including skipped `@wip` / `@blocked` ones).
2. The production code it touches: search for the screen names, labels and strings from step 1 (string/i18n files are a quick way in). Confirm each **term** maps to something real with that exact text, and note where it doesn't. A mismatch here is usually the most valuable finding of the whole run.
3. How the current behaviour comes about, in one line, if it's obvious (e.g. "groups are sorted by an internal numeric code"). That often reveals the real rule the ask implies.

## Step 4 — Write the core scenarios

The scenarios that state the asked-for behaviour, following the project's conventions from step 2. Where the project has none, use these defaults:

- Title states the **correct** behaviour in plain words ("Sections appear in packing order"), never the bug.
- Tag bug regressions with the project's bug tag. Feature work not built yet is written as it should behave.
- `Given` sets up data, `When` is one user action, `Then` is one observable outcome.
- Verify the truth, not only the screen: where state or persistence is involved, also check the stored state, not just what is shown.
- One behaviour per scenario; each scenario sets up its own data and never depends on another.
- Mark every step that doesn't exist yet with `# new step`, with a one-line note on what it must check and which helper it would build on. Prefer one reusable, parameterised step over several specific ones.

## Step 5 — Find the gaps

Go through every lens against the ask and the core scenarios. For each gap, either **write a scenario** (when the right behaviour is clear from the code, other features or common sense; record what you assumed) or **raise a question** (when it is a product decision only the person can make). Never silently pick an answer to a product question.

| Lens | Ask yourself |
|---|---|
| Undefined terms | Does every label/name in the description exist in the code with that exact text? If not, is a rename also wanted, or only the behaviour change? |
| Unstated rules | What rule generalises the example given? (fixed order or a sort key? all cases or just this one?) |
| Unhappy paths | Invalid input, cancel or back out half way, empty input, duplicates, acting on something just deleted, errors from storage or network. |
| Edge cases | Zero, one, many (scrolling, paging, off-screen rows), all in one group, very long text, case and whitespace differences, first run vs existing data. |
| State and persistence | Does it survive navigating away and back, a restart, a reload from storage? Are state and storage both right? |
| Interactions | What else shows or uses the same data? Which existing scenarios could this change break and must be re-run? |
| Timing | Does the screen update straight away, without navigating away and back? |
| Past fixes | Does a related fixed bug suggest a scenario to keep? |
| Testability | Can each outcome be observed by a step? If not: which new step, test hook or element key is needed, or is it a manual check (visuals, colours, installs, upgrades)? |
| Out of scope | What might an implementer reasonably also "fix" that they shouldn't? |
| Done | What has to be true to call it finished? |

Also compare the description's own evidence (screenshots, before/after, logs) with what you wrote: evidence often shows a detail the text leaves out.

## Step 6 — Write the plan

Default output: append a `## BDD plan` section to the input file and leave its existing text alone. For pasted text or a remote issue, write a new markdown file in the project's planning folder (ask if there isn't an obvious one). Give the person a short summary in chat, with the open questions.

Layout:

````markdown
## BDD plan

_Generated YYYY-MM-DD by bdd-plan-generator. Feature file: `<path>.feature`. Tag: `<tag>`._

**Goal:** <one sentence>

**Assumptions:** <each assumption made to fill a gap, one bullet each, so it can be challenged>

### Open questions

1. <question>: <why it matters; the options, with a recommended default>

### Scenarios

```gherkin
  @<tag>
  Scenario: <correct behaviour>
    Given ...
    When ...
    Then ...
```

(Core scenarios first, then gap scenarios, each with a `# Gap: <lens>` comment above it.)

### New steps needed

| Step | What it checks | Built on |
|---|---|---|

### Existing scenarios to re-run

- `<feature>`: <scenario names that could break>

### Out of scope

- ...

### Done when

- [ ] Every scenario above passes (run 2 to 3 times if UI tests are timing-sensitive)
- [ ] New tags and steps registered wherever the project lists them
- [ ] Open questions answered, and scenarios updated to match
````

## Step 7 — Hand off

- Ask the open questions, most blocking first. When answered, update the scenarios and assumptions in place and remove the answered questions.
- Don't edit `.feature` files, production code or the issue's status unless asked. When asked to implement, the scenarios go into the owning feature file as written and the project's normal test-first flow applies.

## Quality bar

- Every core scenario would **fail today** (bugs) and pass once done. If one would already pass, say so: the description may be wrong.
- No vague `Then` ("it works", "looks right"); each is checkable.
- Every gap ends as a scenario or a question, never left implicit.
- Proportionate: a one-line cosmetic bug gets a handful of scenarios and questions, not twenty.

## Example (TripBundle / travellist, Flutter + bdd_widget_test)

Input `plan/bugs/024-next-trip-list-section-order.md` asks for Next Trip sections in the order "To find, Not packed, Prepared, Do before leaving, Get on the way, Packed". Grounding found: the app's labels are `find / arrange`, `needed / not packed`, `prepared`, `do / get before leaving`, `do / get it on the way`, `packed` (`lib/strings.dart`), and groups are sorted by a numeric code (100 not packed, 200 packed, 300 find...), which is why "packed" appears second. Gaps it raised:
- Undefined terms: the bug's names differ from the app's labels. Question: rename the headings too, or only reorder? (Default: only reorder.)
- Testability: no step checks heading order. New step `Then the headings appear in the order "find / arrange, needed / not packed, ..."`.
- Edge cases: sections with no items, are they hidden? Only some states present: order still holds?
- Interactions: changing the sort codes would alter stored values; does the order need a separate sort key so the database is untouched? Re-run `next_trip.feature` "An item can be moved through every packing state" and `@bug-001`.
