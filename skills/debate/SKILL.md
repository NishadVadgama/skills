---
name: debate
description: Fan a question out to Claude, GPT and Gemini (or the models the user names, or the seats in models.yaml), show their answers side by side, then have them critique each other round after round until they agree or stop moving, and converge on a synthesis. Use when the user types /debate, asks several models to debate, argue, brainstorm, stress-test or compare an idea, or wants a second opinion from another model on a question (not a PR; use pr-council for PR reviews).
---

# Debate

Several models answer the same question on their own, then read and critique each other's answers, then you write a synthesis. You are the moderator, not another debater. Based on Omnigent's Debby example, with seats taken from a roster file.

## Usage

`/debate <question>`. Optionally name the debaters ("debate this with opus and gemini"). Up to 3 seats take part, and the debate runs until it is settled (see "When to stop").

## Roster

Delegate each seat with T3 Code's `delegate_task` (the tool's name prefix depends on the harness). Built-in subagents can't reach other providers, so don't use them for seats. If no T3 tools are visible, tell the user this skill needs T3 Code.

Call `orchestrator_capabilities` once before the first round. Then pick the seats from the first source that applies:

1. **Named in the request:** use exactly those. Resolve each name to a current model id. If a named model is unavailable, tell the user; don't substitute.
2. **`models.yaml`** next to this file, if it exists and lists seats: use every seat in it (first 3 if it lists more; say so). Each seat gives `name`, `provider` (providerInstanceId), `model` and `options` (passed as `target.options`). If an id no longer exists, use the closest current match and say so.
3. **Neither:** pick the latest flagship model from each of up to three different enabled providers, at high reasoning effort. Prefer different model families (Claude, GPT, Gemini). Pass `search` to `orchestrator_capabilities` for any model not in the short list.

If a seat is unavailable in modes 2 or 3, carry on with the others as long as at least 2 remain. With fewer than 2, stop and tell the user.

After each `delegate_task` call, check that the returned provider and model match the seat. A silent fallback to another model defeats the point.

## Helpers: cheap models for everything that isn't debating

Seat models do the thinking. Everything else runs on cheap models, whichever roster source you used.

- **Thinking** means answering, critiquing and updating a view. Only seat models do it; the synthesis is yours.
- **Legwork** means finding files, bulk reads, grep sweeps, web search and fetches, and collecting raw text. It goes to a helper.
- Resolve each helper: the `helper` / `orchestrator_helper` in `models.yaml` if set; otherwise the cheapest fast model on the same provider (for example Haiku, a mini or luna tier, Flash) at low effort. Include helpers in the `orchestrator_capabilities` check.
- Your own legwork goes to the orchestrator helper (cheap model on your own provider) through `delegate_task` (`role: "research"`).
- Each seat gets the helper line below in its task, because children only start subagents when told to.
- Helpers return raw material: paths, quoted excerpts with `file:line` or URLs. Never conclusions or lossy summaries. Whoever cites evidence reads those exact lines themselves.
- Only delegate bulk work: many files or several web pages. A few reads cost less done inline.
- If a cheap model is unavailable, do that work inline. Never use a seat model as a stand-in. Helpers are not seats and never count toward the seat limit or quorum.

Helper line for a seat's task:

```
For bulk legwork (finding files, reading many files, web search/fetch), use your native subagent on <helper model> at <helper effort> (where your subagent tool accepts an effort setting). Have it return paths and verbatim excerpts, not conclusions. Read anything you cite yourself.
```

## Each call

- `mode: "async"`, `role: "research"`, and a distinct `clientRequestId` per seat per round (`debate-<slug>-r<N>-<seat>`).
- Start every seat for a round in the same turn, then end your turn. Each finished seat wakes you. Don't poll, sleep or check task status.
- Every round is a fresh `delegate_task`. Seats have no memory, so put everything they need as text in the task.
- If the question is about this repo or certain files, give their paths. Seats share your checkout and can read them. Otherwise send the question only.
- If the question needs web research or a wide repo sweep, have the orchestrator helper collect it once into a context file of raw excerpts and sources, then give every seat its path. Pass no summary or verdict: seats must form their own view.

## Round 0: opening answers

```
You are the <seat> voice in a <N>-model debate. Answer the question below with your own honest, well-reasoned view.
Be concrete. Offer options with trade-offs where that helps. Keep it under 300 words unless the question truly needs more.
Read-only: don't edit files, commit or post anything.
<helper line>

QUESTION:
<the user's question, passed through as written; add only the context it needs, never a hint toward an answer>
<file paths, if any>
```

If all opening answers reach the same conclusion with no real disagreement, the debate is already settled: go straight to the report.

## Critique rounds

Each seat gets every other seat's latest answer in one prompt, so each round costs one call per seat:

```
Round <r> of a <N>-model debate. You are the <seat> voice. Read-only.
<helper line>

QUESTION: <question>

YOUR LAST ANSWER:
<its latest answer>

THE OTHER ANSWERS:
[<other seat>] <its latest answer>
...

1. CRITIQUE: up to 3 bullets per other answer: what it gets right, what is wrong or missing.
2. UPDATED ANSWER: your answer now, under 300 words. Change your view only where an argument convinced you. Don't cave to agree, and don't dig in out of pride.
3. CHANGED: yes | no, then one line on what moved you.
```

## When to stop

Keep running critique rounds until the question is settled. After each round, check:

- **Agreed:** all updated answers reach the same conclusion. Stop.
- **Stuck:** every seat replied `CHANGED: no`, or the round raised no argument that wasn't already made. Stop and report the disagreement that is left as real.
- Otherwise run another round.

Runaway guard: if it is still moving after 5 critique rounds, stop and say so in the report. This is a safety net, not a setting.

## Report

Trim answers lightly and never rewrite their substance. Credit every view to its seat.

```
## 🟠 Claude
## 🔵 GPT
## 🟢 Gemini
(only the seats that ran: final answer for each, or the opening answer if no round ran)

## How the debate moved them
- 2-4 bullets: what each gave up, what each held

## Synthesis
The strongest combined answer. Name any disagreement that is left instead of hiding it. Your own view goes only here.
```

Put the model ids, where the seats came from (request, models.yaml or auto-picked), rounds run and why it stopped in one line at the top, for example `claude-opus-5-5 vs gpt-6.3-astra vs gemini-4-neon (auto-picked), 2 rounds, agreed`.

## When things go wrong

- A seat fails or returns nothing: retry it once with a new `clientRequestId`. If that also fails, note it in the report and continue as long as 2 seats remain.
- A seat edits files: tell the user right away and show `git status`.
