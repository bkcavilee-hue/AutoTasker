# AutoTasker

Autonomous, phase-gated project agents for [Claude Code](https://docs.claude.com/en/docs/claude-code).

AutoTasker takes a high-level project idea and ships it end-to-end through five gated phases — classify, research, organize, plan, execute — with audits between each phase and only one mandatory human checkpoint (brief sign-off after Phase 1).

## Plugins

| Plugin | Description |
|---|---|
| `autonomous-project-agent` | End-to-end project agent. Classifies any project (web, SaaS, mobile, desktop, game, automation), researches it, plans phased execution, and ships it. Includes a full UI/UX rulebook for web targets. |

## Install

Add the marketplace, then install the plugin:

```
/plugin marketplace add bkeithcavilee/AutoTasker
/plugin install autonomous-project-agent@autotasker
/reload-plugins
```

## Use

Once installed, trigger the agent by describing what you want built:

```
/autonomous-project-agent:autonomous-project-agent build me a creative-contractor workflow SaaS
```

Or just describe a project naturally — the skill auto-triggers on phrases like *"build me X"*, *"I want to make Y"*, *"let's spin up Z"*.

## How it works

AutoTasker runs five phases. Each emits structured JSON. Each is gated by an audit — fail twice and it escalates to you.

1. **Identify & Articulate** — classify the project, write a brief, get user sign-off (the only required checkpoint).
2. **Research** — 5 W's + H, technical scope, APIs, similar-software survey.
3. **Organize** — sort everything into Have / Need / Gaps. Batch-asks any blocking questions.
4. **Plan** — emit an ordered phased build plan with explicit definitions of done.
5. **Execute** — branch per phase, commit before final, deploy at the end. Audit after each phase.

For UI work, AutoTasker applies a complete design rulebook: color moods, type characters, motion personas, restraint budgets, page rhythm, accessibility hard-fails, and a default modern-DTC profile when intake is silent.

## Hard rules

These never bend, regardless of user pressure:

- **Accessibility is non-negotiable** (WCAG 2.2 AA+ for any UI surface)
- **Hierarchy before style** — structure first, decoration second
- **One signature per brand** — two cancel each other out
- **Restraint budget is real** — going over triggers revision, not negotiation
- **Audits gate phases** — failing means repair or regenerate, never "ship anyway"
- **Voice consistency** — no drift within one product
- **Dark mode is paired by default** for any UI work

If you try to override a hard rule (e.g., "skip a11y"), AutoTasker escalates rather than silently complying.

## Author

Brandon Cavilee

## License

[MIT](./LICENSE)
