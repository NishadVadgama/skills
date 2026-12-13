# skills

Multi-model agent skills for T3 Code. They need T3 Code's `delegate_task` and `orchestrator_capabilities` tools to reach Claude, GPT and Gemini from one session.

| Skill | What it does |
| --- | --- |
| [`pr-council`](skills/pr-council/SKILL.md) | Claude, GPT and Gemini each review a PR or branch on their own, debate each other's findings, then the chair checks the evidence and rules GO / GO-WITH-FIXES / NO-GO with a score per seat. Trigger: "council", "should I merge this", "is this PR ready". |
| [`debate`](skills/debate/SKILL.md) | Ask a question, get each model's answer, then they critique each other round after round until they agree or stop moving. Ends with a synthesis. Trigger: `/debate <question>`. |

## Install

```sh
npx skills add NishadVadgama/skills
```

Or copy a folder from `skills/` into `~/.claude/skills/` (or your agent's skills directory).

## Choosing models

No config needed. Seats come from the first of these that applies:

1. **Models named in the request**: "council with opus and gemini", "debate this with gpt and claude".
2. **`models.yaml`** in the skill folder: copy `models.example.yaml` to `models.yaml` and edit it to pin your seats, effort levels and helpers. It's gitignored.
3. **Auto-pick**: the latest flagship from up to three enabled providers, at high effort.

In every mode, legwork that isn't judging (finding files, bulk reads, grep, web fetches) goes to cheap models such as Haiku or Flash. The flagship models only review, critique and vote.

## Quick check after install

- `/debate is tabs or spaces better for YAML?` should show one answer per model and a synthesis line naming the models used.
- `council` on a tiny PR should return a seat table with scores and a ruling.

## Credits

- `pr-council` is adapted from the `council` skill in [t3dotgg/tstack](https://github.com/t3dotgg/tstack/blob/main/skills/council/SKILL.md) (MIT).
- `debate` is based on Omnigent's Debby example.

## License

MIT, see [LICENSE](LICENSE).
