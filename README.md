# dsh-plan-grilling

Interview a plan before work starts: five rounds of grilling questions plus fact delegation, so the first wrong step does not cost a whole rework.

Ships the `plan-grilling` skill for [DeepSeek Harness](https://github.com/) as a DSH bundle: install once, the skill registers itself into your DSH session.

## Install

```
dsh plugin install dsh-plan-grilling
```

## What is inside

- `skills/plan-grilling/SKILL.md` — the operating procedure (Chinese, with trigger words)
- `index.js` — registers the skill via `ctx.skills.register()` at plugin load
- MIT licensed. No telemetry, no network calls.

## Author

ZZR-rui-997
