# Rethink From Zero

![Two closed rooms. A usual chair is in the dark room, and a new chair with the shape of a zero is in the lit room.](assets/cover.png)

This repository contains an agent skill for bold product and technical decisions. The skill changes five habits of the original iPhone team into a process with six phases.

Use it when a convention blocks your goal, or when usual brainstorming gives you only small ideas. Do not use it for bug fixes or small improvements.

## What it does

| Phase | Result |
|-------|--------|
| 1. Fit check | A brief with the hard constraints |
| 2. First principles | The core value, and a verdict for each convention |
| 3. Experience spec | Real moments, and limits that a test can check |
| 4. Barriers | The smallest proof for each "impossible" |
| 5. Competing designs | Two designs with demos, from isolated designers |
| 6. Selection | One winner, a first step, and a stop condition |

The tests of this skill used Claude Code. Other agents that read `SKILL.md` files can install it, but nobody tested them. The isolation is better with agents that can start subagents.

## Install

Run this command in the project where you want the skill:

```bash
npx skills add breim/rethink-from-zero
```

You can also copy the folder `skills/rethink-from-zero` into the skills folder of your agent. For Claude Code, this folder is `~/.claude/skills`.

## Use

Type `/rethink-from-zero` and your problem, or describe the problem in your own words. For example:

- "Rethink our onboarding from zero. Everyone uses a five-step wizard, and I do not know why."
- "My team says that offline search is impossible on a phone. Is that true?"
- "We have two ideas for the checkout. Make them compete."

## Files

```text
skills/rethink-from-zero/
├── SKILL.md
└── references/
    ├── first-principles.md
    ├── experience-specs.md
    ├── breakthrough-research.md
    ├── internal-competition.md
    ├── purple-dorm.md
    └── history.md
```

## Origin

Frad LEE wrote the original skill, `build-like-iphone-team`, in [FradSer/dotclaude](https://github.com/FradSer/dotclaude). The author removed it in [commit 985e871](https://github.com/FradSer/dotclaude/commit/985e871) on 2026-05-21. The page on skills.sh stayed online, but its install command finds no skill.

This version keeps the five principles. These are the differences:

- **A new name.** The name tells when to use the skill, and it does not match the page that has no skill.
- **A full process.** The original files referred to phases that did not exist.
- **Direct use.** The original skill worked only when a different skill loaded it.
- **No missing tools.** The original needed tools that many agents do not have.
- **Hard constraints for all designers.** The original hid business limits from them.
- **One adoption rule.** The original prohibited hybrids, but its examples made them.
- **Sources for the history.** Each story in `history.md` has a link. Claims without a source that we could read are not in this version.

## License

MIT. See [LICENSE](LICENSE).
