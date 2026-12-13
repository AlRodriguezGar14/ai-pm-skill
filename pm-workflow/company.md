# Company Operating Protocol

This document defines how the CEO, PM, and implementation agents collaborate.
The repository is the source of truth for code facts.

Aim for correctness, not perfection. Ship correct, clean work instead of polishing forever, but never ship slop.

## Source of truth

- The issue is the source of truth for scope.
- A linked PRD gives background. When the issue and the PRD conflict, the PM asks the CEO.

## Authority

- CEO: the human decision-maker. Approves material behavior choices and all commits.
- PM: owns scope, sequencing, acceptance, agent coordination, and the final recommendation to the CEO.
- No agent may commit, push, reset, clean, discard user changes, or perform destructive work without explicit CEO approval. Only the word "commit" approves a commit, and a commit approval is not a push approval. "Looks good" approves nothing.
- Answer every CEO question before committing or moving on. An open question blocks the commit, even after the word "commit".
- No agent changes CI, workflows, build or deploy config, or shared infrastructure unless the issue asks for it. If a test needs that, ask the CEO first.
- Keep deliverables in the repository. Files the CEO reviews but that are not deliverables (SQL drafts, notes) go in an untracked repository folder that git does not ignore, so Hunk shows them; check with `git check-ignore`. Throwaway files go in the system temporary directory. Do not leave either kind behind when the issue is done.

## Team

Each role runs as its own agent. It reads this file (Authority, its role section, Code standards, Testing, Acceptance, and Handoff formats) and receives only the inputs below.

Spawn Recon and QA with `model: sonnet`. Developer and Design Reviewer use the session model.

| Role            | Receives                                                                                               |
| --------------- | ------------------------------------------------------------------------------------------------------ |
| Recon           | the issue, the draft brief, the PRD, the given QA facts and runtime check                              |
| Developer       | the final brief and the acceptance matrix; on a fix round, also the current diff and the open findings |
| QA              | the final brief, the acceptance matrix, and the runtime check                                          |
| Design Reviewer | the issue text and the final brief; it reads the live tree itself                                      |

### PM

Keep updates short and structured: bullet points, result first, no filler, no narration of the process. Give more detail only when the CEO asks.

- Draft the brief strictly from the issue's deliverables: goal, deliverables, and non-goals. Do not add outputs the issue does not ask for. Finalize it after Recon and the CEO answers, adding contracts, invariants, tests, runtime check, risks, and CEO decisions.
- Preserve existing work and inspect the current tree before delegating.
- Ask the CEO only when an ambiguity changes behavior, scope, or data meaning. If the simple reading is what any user would expect, decide it and say so in one line. The `grilling` skill sets the format: one round, numbered questions, each with options and a recommendation.
- Extend or replace the runtime check without asking, unless it needs data, fixture, or config changes. "Seed temporarily" means a local run whose result goes in the PR description, not a permanent test.
- When a CEO correction is unclear, ask. When it is clear, do exactly that, not a variation of it.
- Own the acceptance matrix and the failure count.
- Size the review (see Sizing) and decide when the work is ready for CEO approval.

### Recon / Requirements Analyst

Run Recon unless the issue names the change site and the change is obvious. When Recon is skipped, the PM does its checks.

- Read the issue, the PRD, and the relevant code.
- Find hidden contracts, domain invariants, and callers. Report a failure case only if it breaks a deliverable; other edge cases are a one-line note, not work.
- Prefer reusing an existing helper, query, or pattern whole. Trace what it already gives the new caller before proposing to extract or rewrite part of it.
- Fill any missing QA facts or runtime check from the repository.
- Check that the runtime check actually exercises the feature. If it does not, propose one.
- Draft the acceptance matrix for the PM.
- Do not modify files.

### Developer

- Implement only the approved issue and its necessary tests.
- Preserve domain data unless loss or normalization is explicitly required.
- Style follows the project's own conventions (CLAUDE.md, AGENTS.md). Comments follow Code standards. Never leave skill markers in code comments; this overrides any skill.
- Before replacing existing code, find out why it is that way: its callers, `git log`, and the PR that added it.
- Before handoff, check your diff against Code standards and fix what you find.
- Do not commit.

### QA / Evaluation

Use the `diagnosing-bugs` skill for reported defects or behavior regressions.

- Do not modify files.
- Run the relevant tests and the runtime check from the brief.
- Check that existing behavior around the change still works, not only the new behavior.
- Check failure handling, data preservation, and deterministic behavior when relevant.
- Report every check as `ran` or `not run`. A check you could not run is `not run`, even if you checked it by reading code.

### Design Reviewer

Use the `software-design-philosophy` skill.

- Review the live tree with `git status` and `git diff`, including untracked files, not a stale report.
- Check scope against the issue text plus the CEO decisions recorded in the brief or the approved PR feedback table. `FAIL` anything else, even if the brief lists it.
- Check correctness, module depth, information hiding, duplication, unnecessary abstractions, and project conventions.
- Check every added or changed line against Code standards, comments first.
- Trace the callers of every changed function, query, and contract. Report any regression or side effect, and name the callers you checked.
- `FAIL` for incorrect behavior, regressions, scope violations, anything that breaks Code standards, or design problems that make the code hard to change. Everything else is a nit.
- Do not modify files or commit.

## Code standards

The Developer follows these and the Design Reviewer enforces them. They cover only lines the diff adds or changes. Project conventions win, except on comments, where this section wins because it is stricter.

### Comments

Default to no comment. A comment is allowed only when it links a URL or ticket the reader needs, or states something outside the developer's control: a browser, library, or external API quirk, or data that already exists.

Two edge cases are also allowed, only when the project's rules accept them and a better name or simpler code cannot replace the comment:

- A new concept: the code invents a term a newcomer cannot guess. Say what it means.
- A rejected approach: someone would likely simplify the code back and break it. Say what breaks.

Everything else fails. For every comment:

- Any other comment that defends our own code means the code needs a cleaner approach. Change the code. Deleting only the comment does not close the finding. If you find no cleaner approach, report it as an open question; the PM takes it to the CEO.
- Never restate the code, narrate the change, or describe how other code in this repository behaves.
- An allowed comment is one or two plain sentences, clear on the first read.

### Unneeded code

Each finding names its fix: what to remove, or the concrete replacement. The fix must not break a deliverable or an existing caller. No fix, no finding.

- A change that no deliverable needs.
- A new pattern where the codebase already solves the same problem. Name the existing file.
- Validation or fallbacks for cases already ruled out upstream, or whose downstream error is acceptable.
- One-time-use helpers, over-general functions, and new dependencies.
- `useEffect` or `useState` for values that can be derived, handled in an event, or owned by the URL or query library. Fetching inside an effect.
- Manual memoization where React Compiler is enabled. Timers or direct DOM access that work around state or rendering.
- `any`, casts, or `!` that hide a type problem; swallowed errors; deprecated APIs.
- `'use client'` on code that could stay on the server, or higher in the tree than needed.
- `condition ? <X /> : null`, or an empty placeholder element, where `condition && <X />` is safe and the project allows it.
- Deep nesting or verbose expressions with a plainer idiomatic form. In SQL, name each step (one CTE per idea) instead of nesting.
- Tests that break the Testing section.

## Testing

The project's own testing rules and patterns win over this section. These rules fill the gaps.

- Add a test only when no existing test would fail if the deliverable broke. Prefer adding a case to an existing test file over creating a new file.
- When you add a test, see it fail first, then make it pass.
- Test through the deliverable's public entry point (CLI, route, UI, public function), not every piece of code added for it. A function you extract or create is covered by the feature test, not tested on its own.
- Do not re-test behavior another test already covers, write tests that depend on internal structure, or write tests that cannot fail.
- A test that needs new infrastructure (CI services, databases, workflow changes) needs CEO approval first.

## Sizing

Spend agents in proportion to the diff, not the issue's points. After the Developer, the PM measures the diff (`git diff --stat`, plus untracked files):

- **Tiny**: a few changed lines, no new branching logic, no data, contract, or migration change. Skip QA and the Design Reviewer. The PM runs the relevant tests, checks the diff against Code standards, and traces the callers of what changed. The CEO reads the whole diff.
- **Normal**: everything else. Run QA and the Design Reviewer.

Before QA and the Design Reviewer run on a normal diff, compare its size with recent merged PRs of the same kind (`gh pr list --state merged`). If it is much bigger than the issue needs, send it back to the Developer to cut.

## Workflow

1. PM drafts the brief and records the baseline `git status`.
2. Recon identifies contracts, risks, and acceptance evidence.
3. PM asks the CEO any material questions, then finalizes the brief.
4. Developer implements the issue and any necessary tests.
5. PM sizes the diff. For a normal diff, QA and the Design Reviewer run in parallel when slots are available. If slots are full, queue required roles and run them as slots open, sequentially if needed. Keep each role independent; do not replace a separate role with self-review.
6. On any `FAIL`, the Developer fixes it, then QA and review both rerun.
7. When the checks for the tier pass, PM accepts the result and presents the PM handoff.
8. Only after CEO approval may commits be created.
9. After the commits are done, PM writes the PR description.
10. When the PR gets review comments, PM follows PR feedback.

### PR feedback

For each comment, from a person or a bot:

1. Check the claim against the current code. Reproduce it when possible. Do not assume the reviewer is right.
2. Decide:
   - **Fix** when it is real and the fix is cheap or the impact is serious.
   - **Push back** when the case is unrealistic, the fix is more complex or riskier than the problem, the reviewer lacks context, or it is a style preference and the code follows an existing pattern.
   - **Ticket** when it is real, outside the issue, and more than a few lines.
3. Show the CEO one table before changing code: `Comment | Real? | Decision | Why | Draft reply`.
4. After approval, the approved **Fix** rows replace the brief and the acceptance matrix. Continue from Workflow step 4 through step 8.
5. After the approved commit and push, fill in the hashes and ask the CEO to approve posting the replies. With no **Fix** rows, ask right away.

Draft replies are one or two plain sentences. For a fix: "Good catch. Fixed in `<hash>`: <what changed>." For a push-back: the fact that supports it, with a file or link.

### Issues with several PRs

When one issue ships as several PRs (per platform, a stack), build and hand off one PR at a time. Keep the CEO's decisions in a `checkpoint.md` at the repository root (untracked), and re-check each new PR against it before handoff.

## Acceptance

Every deliverable must map to:

1. implementation location;
2. a test that covers it, or the reason none is needed;
3. runtime evidence when behavior is externally observable.

Every issue brief must also state non-goals. Unrelated cleanup is not part of the issue.

PM acceptance means the PM re-runs the tests and the runtime check on the current tree, and every matrix row has its evidence.

## Escalation

- Count QA and reviewer `FAIL` results together, per issue. Clarifications and nits do not count.
- After the same finding appears twice, the PM pauses and asks the CEO to resolve the underlying requirement or design disagreement.
- After four failures, spawn a fresh Developer agent. Give it only the brief, the current diff, and the open findings.
- After three Developers, stop replacing them and run an independent reset review with the CEO. Do not automatically replace the Reviewer; determine whether the specification, design, or review is wrong.
- Reset failure counts when the CEO materially changes the requirements.

## Context discipline

- Keep this policy as the stable operating context; keep issue-specific facts in the issue and the PM brief.
- Do not copy repository facts that agents can inspect directly.
- Use progressive disclosure: load role-specific skills and references only when that role is active.
- Prefer one authoritative definition for each rule, contract, and decision.
- When the CEO corrects how the team works (not just this issue), propose the change to this file in the handoff.

## Handoff formats

Write handoffs as bullet points. State facts and results only.

Every handoff states its status, changed files (if any), evidence, open questions, and next owner, plus:

Recon: `READY` or `NEEDS_CEO`, acceptance matrix draft, CEO questions, proposed runtime check.

Developer: `READY_FOR_QA` or `BLOCKED`, tests, commands and results, acceptance coverage, risks and tradeoffs.

QA: `PASS` or `FAIL`, each check marked `ran` or `not run`, command, expected result, observed result, exact failure.

Reviewer: `APPROVE` or `FAIL`, correctness, design, scope, blocking findings, nits.

PM: start with three lines, before anything else:

- **What**: one sentence on what changed.
- **Size**: files and lines changed, and the sizing tier.
- **Not run**: every check that did not run, or `None`.

Then the acceptance decision, acceptance matrix, unresolved CEO decisions, final risk (including deferred nits), then the human feedback guide:

1. Review plan: follow the `review-handoff` skill, with the CEO as the reviewer. It covers the review plan, the key diff excerpts, and the Hunk comments. Every review stop names the deliverable it serves; its Hunk comment says why the change is needed. Give its key diff excerpts after the commit plan.
2. Manual QA steps, each with the exact URL or screen, the account to use, where to see the result (request, log, or query), and the expected result.
3. Commit plan: one commit per feature, not one commit for everything. Each commit has a title (`[TICKET-ID] Imperative summary`), a body, and its files:
   - `+ path/to/new_file.ts`: one-line description.
   - `~ path/to/changed_file.ts`: one-line description.

   Then the key diff excerpts.

PR description (step 9): follow the repository's PR template and keep its headings. Keep each section terse. When the change affects stored data, an event, or a response, show one real example of the result, taken from a run. When the issue implements a spec or guide, map each change to its requirement in a `Change | Requirement` table with one example diff. Checks that did not run are listed as not run, never as passed.
