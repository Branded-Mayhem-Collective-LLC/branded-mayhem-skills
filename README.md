# Branded Mayhem Skills

Free, open agent skills from [Branded Mayhem](https://brandedmayhem.com) — a brand studio in Richardson, TX. Each skill is a self-contained workflow you can install into Claude Code, Codex, or Cursor and use immediately. MIT licensed.

These are the front-door skills we use in real client work, released free. They stand alone, and they pair well with [`superpowers:brainstorming`](https://github.com/obra/superpowers) — brainstorming opens the space, these give you the structured engine.

## Skills

| Skill | What it does | Pairs with |
|---|---|---|
| **[core-human-truth](skills/core-human-truth/)** | Distills a brand, product, or audience down to one validated, evidence-backed sentence (max 25 words) through a six-phase research pipeline. | `superpowers:brainstorming` (frame the question first) |
| **[creative-thinking-ai](skills/creative-thinking-ai/)** | Runs 10 classic creativity frameworks (SCAMPER, Six Thinking Hats, Lotus Blossom, and more) as structured AI workflows for ideation and stress-testing. | `superpowers:brainstorming` (open the space first) |

## Install

You need Node.js and `npx`. Pick your agent:

| Platform | Install command |
| --- | --- |
| Claude Code | `npx skills add Branded-Mayhem-Collective-LLC/branded-mayhem-skills --agent claude-code -g -y` |
| Codex | `npx skills add Branded-Mayhem-Collective-LLC/branded-mayhem-skills --agent codex -g -y` |
| Cursor | `npx skills add Branded-Mayhem-Collective-LLC/branded-mayhem-skills --agent cursor -g -y` |

Install a single skill with `--skill core-human-truth` (or `--skill creative-thinking-ai`). Drop `-g` to install only in the current project; drop `-y` to review prompts interactively. Restart your agent if a freshly installed skill doesn't appear.

Using another agent? Run the interactive installer and pick from what it detects:

```bash
npx skills add Branded-Mayhem-Collective-LLC/branded-mayhem-skills -g
```

## Use

Invoke a skill by name or just describe the task — agents load the right skill automatically when the request clearly calls for it.

- **Claude Code:** `/core-human-truth Find the core human truth for a craft coffee roaster selling to remote workers.`
- **Codex:** type `/skills`, choose the skill, then send your request.
- **Cursor:** type `/` in Agent chat, search the skill, select it, add your request.

## Want the rest?

`core-human-truth` produces the foundational truth sentence. Turning that truth into a complete, deployable brand system — positioning, messaging architecture, naming, visual direction, competitive differentiation — is a full **Brandprint** engagement. That's the paid work: [brandedmayhem.com](https://brandedmayhem.com).

## License

[MIT](LICENSE) — © 2026 Branded Mayhem Collective LLC. Use them, fork them, ship them.
