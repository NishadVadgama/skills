---
name: pr-council
description: Run a multi-model council review on a pull request or branch and return a GO / NO-GO verdict with a score per seat. Delegates independent reviews to Claude, GPT and Gemini (or the models the user names, or the seats in models.yaml), runs a debate round where they challenge each other's findings, then chairs a final ruling. Use whenever the user says "council", asks for a council review, a multi-model or second-opinion review, a go/no-go or ship/no-ship call on a PR, "should I merge this", "is this PR ready", or wants several agents to debate a change.
---

# PR Council

Reviewers from different model families look at the same change, argue about it, and you (the chair) issue the ruling. Different families miss different things, so the value is in the disagreement, not the headcount.

## Council roster

Delegate every seat with the T3 Code `delegate_task` tool. Harnesses prefix its name differently (`mcp__t3-code__delegate_task`, `mcp__t3_code__delegate_task`, ...); the same applies to `orchestrator_capabilities`. Your harness's built-in subagents can't reach these providers, so don't use them for seats. If no T3 tools are visible, this skill needs to run inside T3 Code; tell the user instead of improvising.

Call `orchestrator_capabilities` once before the first round. Then pick the seats from the first source that applies:

1. **Named in the request** ("council with opus and gemini", "use gpt and claude"): use exactly those. Resolve each name to a current model id. If a named member is unavailable, tell the user; don't substitute. The user may mark a seat non-blocking: don't wait for it, and treat a late result as extra feedback without a score.
2. **`models.yaml`** next to this file, if it exists and lists seats: use every seat in it. Each seat gives `name`, `provider` (providerInstanceId), `model` and `options` (passed as `target.options`; `{}` for none). If an id no longer exists, use the closest current match and say so.
3. **Neither:** pick the latest flagship model from each of up to three different enabled providers, at high reasoning effort. Prefer different model families (Claude, GPT, Gemini). Pass `search` to `orchestrator_capabilities` for any model not in the short list.

Say which source you used in the report. Two seats is a quorum; with fewer than two, stop and tell the user rather than calling a 1-model review a council. If a seat is unavailable in modes 2 or 3, run with the rest.

After each `delegate_task` call, check the returned provider, model and options match what you asked for. A silent fallback to another model defeats the point of a mixed council.

## Helpers: cheap models for everything that isn't judging

Seat models do the thinking. Everything else runs on cheap models, whichever roster source you used.

- **Thinking** means reviewing, critiquing, voting and verifying evidence. Only seat models (and you, the chair) do it.
- **Legwork** means finding files, bulk reads, grep sweeps, collecting diffs and linked issues, web search and fetches, and gathering raw text. It goes to a helper.
- Resolve each helper: the `helper` / `orchestrator_helper` in `models.yaml` if set; otherwise the cheapest fast model on the same provider (for example Haiku, a mini or luna tier, Flash) at low effort. Include helpers in the `orchestrator_capabilities` check.
- Your own legwork goes to the orchestrator helper (cheap model on your own provider) through `delegate_task` (`role: "research"`).
- Each seat gets the helper line below in its task, because children only start subagents when told to.
- Helpers return raw material: paths, quoted excerpts with `file:line` or URLs. Never conclusions or lossy summaries. Whoever cites evidence reads those exact lines themselves.
- Only delegate bulk work: many files or several web pages. A few reads cost less done inline.
- If a cheap model is unavailable, do that work inline. Never use a seat model as a stand-in. Helpers are not seats and never count toward quorum.

Helper line for a seat's task:

```
For bulk legwork (finding files, reading many files, web search/fetch), use your native subagent on <helper model> at <helper effort> (where your subagent tool accepts an effort setting). Have it return paths and verbatim excerpts, not conclusions. Read anything you cite yourself.
```

## Step 0: Fix what you already know (your own work only)

If you wrote the change in this session, or the user asked you to fix the PR: before convening, address outstanding PR comments, fix known issues and run the relevant checks, so the council reviews the current code instead of findings you'd fix anyway. If the user wants to discard the implementation and explore other ideas, skip fixes to code being replaced.

If you are only reviewing someone else's PR, skip this step and change nothing.

## Step 1: Pin down the change

Work out what is being reviewed:

- PR number or URL: `gh pr view <n> --json number,title,body,baseRefName,headRefName,url` and `gh pr diff <n>`.
- Nothing given: the current branch against its base (usually `main`), including uncommitted changes (`git diff <base>...HEAD` plus `git diff`).

Collect the context a reviewer needs: title, description, base and head, the changed file list, and any linked issue or spec. Read the repo's agent instructions (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`) and note their path so reviewers judge against the project's own standards.

For a large PR, the orchestrator helper gathers this (diffs, linked issues, standards files) as raw text. Read the brief yourself before round 1.

Write all of this to a brief file, e.g. `/tmp/pr-council-<id>/brief.md`, with the full diff appended. Seats share your checkout (default `shared` isolation), so they can open that file and any repo file directly. Uncommitted changes are only visible this way because a worktree would not copy them.

## Step 2: Round 1 - independent review

Launch all seats in the same turn, `mode: "async"`, `role: "review"`, a distinct `clientRequestId` per seat (e.g. `council-<id>-p<pass>-r1-gemini`). Seats must not see each other's work in this round, so the first opinions are independent.

Task prompt for each seat (fill in the placeholders):

```
You are the <Seat> seat on a <N>-member PR review council. Your job is to decide whether this change is safe to merge.

Brief (PR details, project standards, full diff): <path to brief.md>
Repository: <absolute repo path>. Read any file you need for context.

Rules:
- Read-only. Do not edit files, commit, push, or comment on GitHub.
- Judge correctness, security, data loss, breaking changes, missing migrations or config, tests for risky logic, and violations of the project's documented standards.
- Every finding needs evidence: file:line and a concrete failure scenario (inputs or state -> wrong result). No evidence, no finding.
- Style nits are not blockers.
- Don't deduct for missing permanent tests on narrow fixes, UI polish or exotic edge cases when the author gives verification proof. Do flag new tests in the diff that are low-value or redundant.
<helper line>

Reply in exactly this format:
VERDICT: GO | GO-WITH-FIXES | NO-GO
SCORE: <0-10>/10
CONFIDENCE: low | medium | high
BLOCKERS:
- [B1] file:line - what breaks - failure scenario
NON-BLOCKING:
- [N1] file:line - concern
SUMMARY: two or three sentences.
```

End your turn after launching. Each completion wakes you; don't poll. Don't sit idle either: when a result arrives, check its blockers against the code while the other seats run. Don't edit files while any seat is still reviewing the same checkout.

Label findings with the seat (Gemini-B1, GPT-N2, ...) and merge obvious duplicates.

## Step 3: Round 2 - debate

Skip this round only if all seats returned GO with no blockers.

Otherwise start a new `delegate_task` per seat (new `clientRequestId`, e.g. `council-<id>-p<pass>-r2-gpt`; never reuse the child thread). Each prompt carries the original brief path, that seat's own round-1 output, and every other seat's round-1 output:

```
Round 2 of the PR council. You are the <Seat> seat. Read-only, same rules as before.
<helper line>

Brief: <path>
Your round-1 review: <its output>
The other seats' round-1 reviews: <outputs, labelled by seat>

For every blocker raised by any seat (including yours), go back to the code and rule on it:
- [Seat-Bn] AGREE | DISPUTE | UNSURE - one-line reason with file:line evidence
Raise new blockers only if another review made you spot something real.
Then give your final vote:
VERDICT: GO | GO-WITH-FIXES | NO-GO
SCORE: <0-10>/10
CONFIDENCE: low | medium | high
CHANGED MY VOTE: yes/no - why
```

Run a third round only if a blocker is still contested or a seat brought new evidence that others haven't seen. Two rounds is normally enough; more rounds tend to produce agreement through fatigue rather than evidence.

## Step 4: Chair's ruling

You are the chair, not another voter. Your job is to check the evidence, because a confident wrong claim from a model is the main failure of this setup.

1. For every blocker that at least one seat still supports after round 2, open the cited code yourself (never via a helper) and confirm or reject it. Reject anything whose failure scenario doesn't hold up.
2. Decide:
   - **NO-GO** if any confirmed blocker exists. One real bug outweighs a majority GO.
   - **GO-WITH-FIXES** if there are no confirmed blockers but there are confirmed issues worth fixing before merge.
   - **GO** otherwise.
3. If your ruling goes against the council majority, say so and explain why.

## Step 5: Fix and re-review (your own work only)

Only when Step 0 applied (you wrote the change or were asked to fix it). If the ruling is NO-GO or GO-WITH-FIXES and you agree with the confirmed issues, fix them, run the checks, then convene a fresh council on the updated code. Each full council (round 1, debate, ruling) is one **pass**.

Stop when there are no confirmed blockers and the seats are satisfied, or after 3 passes (say so if you hit the cap). Keep scope tight: once real bugs are fixed, never add tests, extract helpers or chase a higher score just to satisfy optional nits. Fighting scope creep is part of the chair's job.

If you are only reviewing, stop after Step 4 and report.

## Report

Reply in chat with this structure:

```
# PR Council: <title> (#<n> or branch)

**Ruling: GO | GO-WITH-FIXES | NO-GO**
Seats from: request | models.yaml | auto-picked. Passes: <n>.

| Seat | Pass 1 R1 | Pass 1 R2 | ... | Final score |
| ---- | --------- | --------- | --- | ----------- |
(verdict and score per round; "no score" if a seat gave none; never invent one)

## Confirmed blockers
- file:line - problem - failure scenario - raised by / agreed by

## Fix before merge
## Rejected claims
- claim - raised by - why it doesn't hold (keep this short; it shows the chair checked)
## Non-blocking notes
```

Leave out empty sections. Keep the report tight: the user wants a decision and the reasons, not transcripts.

If you pushed fixes to an open PR in Step 5, also put this section in the PR description, before any model and harness line at the end. Edit the description; never post a comment for it:

```markdown
## Council review

Passes: 2

| Seat | Pass 1 | Pass 2 |
| --- | --- | --- |
| Claude Opus | 7/10 | 9/10 |
| GPT | 8/10 | 10/10 |
| Gemini | 7/10 | 9/10 |
```

Otherwise don't touch the PR: no comments, labels or description edits unless the user asks. A PR comment is public and notifies people.

## When things go wrong

- A seat fails or times out: note it in the table, continue with the others if quorum holds.
- A seat edits files despite the rules: tell the user immediately and show `git status`.
- A seat returns no evidence: treat its blockers as unconfirmed claims and check them yourself, or drop them.
