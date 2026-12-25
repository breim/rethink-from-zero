# Rethink From Zero

![Two closed rooms. A usual chair is in the dark room, and a new chair with the shape of a zero is in the lit room.](assets/cover.png)

This repository contains an agent skill that gives your agent a mindset for building. It comes from the habits of the original iPhone team.

It is not a process, and it does not produce a folder of documents. The result is the thing that the agent builds.

Use it when a convention blocks your goal, or when people say that your idea is impossible. Do not use it for bug fixes or small improvements.

## The five principles

| Principle | Mindset |
|-----------|---------|
| 1. Start from zero | Remove each assumption. Build only what gives the core value. |
| 2. Force the "impossible" into reality | Never accept "no" as an answer. Find or create breakthrough technology. |
| 3. Start from a human moment | Define the product in human moments, not in technical metrics. |
| 4. Let the best idea win | One idea wins fully. Do not make a compromise. |
| 5. Shut out the noise | Isolate the work from trends, competitors, and conventions. |

The tests of this skill used Claude Code. Other agents that read `SKILL.md` files can install it, but nobody tested them.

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
- "Everyone says that this needs a server. Build it without one."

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
- **Only the mindset.** The original files also described a workflow with teams of agents. This version does not have it.
- **Direct use.** The original skill worked only when a different skill loaded it.
- **No missing tools.** The original needed tools that many agents do not have.
- **A clear "no".** The skill does not accept a technical "no". It obeys laws, hard constraints, and the decisions of people.
- **Sources for the history.** Each story in `history.md` has a link. Claims without a source that we could read are not in this version.

## License

MIT. See [LICENSE](LICENSE).
