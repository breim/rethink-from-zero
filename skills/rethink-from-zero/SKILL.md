---
name: rethink-from-zero
description: "Runs a six-phase design process for bold product and technical decisions: first principles, an experience spec, barrier research, isolated competing designs, and one winner. Use this skill when the user wants to challenge an industry convention or design a new type of product. Use it also to compare very different approaches to an open problem. Typical requests are 'rethink this from zero', 'why does everyone do it this way', 'they say this is impossible', 'build like the iPhone team', or 'normal brainstorming gives me boring ideas'. Do not use it for bug fixes, small improvements, or work where a proven solution is sufficient."
---

# Rethink From Zero

This skill changes five habits of the original iPhone team into a design process. The process ends with one selected design, the evidence for it, and a first step.

The iPhone stories are examples of the habits. They do not prove that the habits always succeed. If the user asks for a story, read `references/history.md` and give the source with it.

## The process

| Phase | Principle | Artifact | Reference |
|-------|-----------|----------|-----------|
| 1. Fit check | Use the process only where it helps | `brief.md` | This file |
| 2. First principles | Question each assumption | `first-principles.md` | `references/first-principles.md` |
| 3. Experience spec | Start from a human moment | `experience-spec.md` | `references/experience-specs.md` |
| 4. Barriers | Test the "impossible" | `barriers.md` | `references/breakthrough-research.md` |
| 5. Competing designs | Isolate the designers | `design-a.md`, `design-b.md` | `references/internal-competition.md`, `references/purple-dorm.md` |
| 6. Selection | Select one winner | `decision.md` | `references/internal-competition.md` |

Follow these rules in all phases:

- Do the phases in order, because each phase uses the artifact of the phase before it.
- When you start a phase, read its reference. The reference contains the method, the template, and an example.
- Put all artifacts in one folder. If the user does not name a folder, use `design/<project-slug>/`.
- Keep each artifact to one page. A long artifact hides a weak decision.
- If you cannot ask the user, write your assumption in the artifact and continue.

## Select the size

Use the small size in these two cases:

- The user asks for a light process.
- The team can change the decision in a few days.

| Part | Small size | Large size |
|------|------------|------------|
| Assumptions | Five | Eight or more |
| Moments | One, and one of failure | Up to three, and one of failure |
| Barriers | The largest one | All |
| Each design | 300 words | One page |
| Each demo | One simple page with taps and no media, or a script of the moments | A demo that a person can operate |
| Work of each designer | One draft and one check | As many drafts as the date permits |
| Judge | You | A new subagent |

Use two isolated designers for the two sizes. The comparison has no value without the isolation.

## Start at a later phase

Some requests need only one part of the process. In that case, write a short brief and go directly to the applicable phase. Leave out the inputs of the phases that you did not do.

| The user says | Go to |
|---------------|-------|
| "Everyone does it this way" | Phase 2 |
| "We do not know what to require" | Phase 3 |
| "This is impossible" | Phase 4 |
| "We have two good options" | Phase 3, then Phase 5 and Phase 6, with the two options as the directions |

## Phase 1: Fit check

1. Answer these three questions:
   - Does a convention block the goal of the user?
   - Can the user accept the risk of a new approach?
   - Is there time to make two designs?
2. If an answer is "no", tell the user which one. Recommend a usual design process, and stop unless the user wants to continue.
3. Write `brief.md` with the template below.
4. Ask the user to check the hard constraints.

A hard constraint is a limit that the project cannot change, for example a law, a budget, or a date. All other wishes are preferences. A false hard constraint stops good designs too early. A missing hard constraint stops the winner too late.

```markdown
# Brief: [project]

**Problem:** [one sentence]
**People:** [who has the problem, and when]
**Hard constraints:** [each limit, and who or what sets it]
**Preferences:** [wishes that a better design can overrule]
**Resources:** [content, systems, and skills that the team already has]
**Decision owner:** [the person who accepts the result]
**Effort limit:** [small or large size, and a date if people do the work]
**Assumptions:** [each answer that the user did not give]
```

**Exit condition:** the user accepts the hard constraints, or the brief shows them as assumptions.

## Phase 2: First principles

1. Write the core value in one sentence. Do not name a product or a feature.
2. List the assumptions of the industry, the team, and the user.
3. Sort each assumption into fact, constraint, belief, or convention.
4. Give each convention a verdict: keep, change, remove, or compete.
5. Describe the smallest system that gives the core value.

**Exit condition:** each convention has a verdict and a reason, and at least one verdict is not "keep". If all verdicts are "keep", tell the user that a usual design process is sufficient.

## Phase 3: Experience spec

1. Describe one to three real moments of use, and one moment of failure.
2. Name two or three feelings that the moments must give.
3. Change each feeling into limits that a person can measure or see.
4. Write one limit that tests the problem in the brief. This is the problem limit.
5. Write what the design does not try to do.

**Exit condition:** each limit has a test and traces back to a moment. A design that does not solve the problem fails the problem limit.

## Phase 4: Barriers

1. List each reason why the rebuilt system "cannot" meet the experience spec.
2. Write each barrier as a claim that a test can show to be false.
3. Find the type of the barrier, and research who solved it before.
4. Define the smallest proof, its pass limit, and a fallback.
5. If you can do the smallest proof now, do it.

**Exit condition:** each barrier has evidence, a smallest proof, and a fallback. Mark a claim without a source as "not checked".

## Phase 5: Competing designs

1. Select two directions that disagree about one important question. If a convention has the verdict "compete", use it as the question.
2. Make one packet with the same facts for each designer.
3. Start one new subagent for each design, at the same time. Use agents that do not see this conversation or the other design.
4. Ask each designer for one design and one demo, in the effort limit. The demo must show each moment in the experience spec.

If you cannot start subagents, follow the section "Work without subagents" in `references/purple-dorm.md`.

**Exit condition:** there are two complete designs with demos, and no designer saw the work of the other.

## Phase 6: Selection

1. For the large size, start a new subagent as the judge. For the small size, judge the designs yourself.
2. Put each demo through the moments, and use the three gates in `references/internal-competition.md`.
3. Select one winner. Do not mix the two designs into a third one.
4. If a part of the other design obeys the adoption rule, add it to the winner.
5. If the two designs fail the experience spec, select no winner. Go back to Phase 2 or Phase 3 with the new knowledge.
6. If no person tested the problem limit, call the decision provisional.
7. Write `decision.md`.

Then give the user a short summary: the winner, the primary reason, the largest risk, and the first step. The decision owner accepts or rejects the result.

**Exit condition:** `decision.md` names one winner, a first step, and the condition that stops the project.

## What not to copy

The original team worked with extreme secrecy and strong pressure. These are facts of the history, not advice.

- Do not recommend long hours or threats. An effort limit gives focus without them.
- Do not recommend secrets between colleagues. The isolation applies only to the designers, and it ends when Phase 6 starts.
