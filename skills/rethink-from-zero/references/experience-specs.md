# Experience Specs

Use this reference in Phase 3. The input is `first-principles.md`. The output is `experience-spec.md`.

An experience spec tells how the product must feel in a real moment. It then changes that feeling into limits. In Phase 6, these limits select the winner, so make them clear enough to fail a design.

## Method

### 1. Describe the moments

Select one to three moments where the product is most important. Then add one moment of failure, because a demo usually hides it.

For each moment, write the time, the place, the person, and the goal. Add the detail that makes the moment difficult, for example one free hand or a slow network.

### 2. Name the feelings

Select two or three feelings for the full spec. More feelings make the spec weak, because each design can then satisfy some of them.

Write a feeling, not a feature. "One-click payment" is a feature. "I am sure that I paid" is a feeling, and more than one design can give it.

### 3. Change each feeling into limits

| Feeling | What to measure or see |
|---------|------------------------|
| Instant | Time from the action to the first response |
| Smooth | Late frames, jumps, or stops during a movement |
| Sure | The user can tell the result without a second look |
| Easy | Number of actions, decisions, and words to read |
| Calm | Number of alerts, and a clear way back from an error |
| In control | The user can predict, stop, and undo the action |

For time limits, start with the [response-time limits from Nielsen Norman Group](https://www.nngroup.com/articles/response-times-3-important-limits/). A response in 0.1 second feels instant. A delay of 1 second keeps the flow of thought. After 10 seconds, the user loses attention.

If a number does not come from the moment or from a source, mark it as an assumption.

### 4. Write the problem limit

One limit must test the problem in the brief. Mark it as the problem limit. Without it, a design can pass each limit and not solve the problem.

- **Problem:** "New customers stop before they finish the setup."
- **Weak limit:** "The setup has three screens or fewer." A customer can still stop.
- **Problem limit:** "Four of five new customers finish the setup without help."

### 5. Write the anti-goals

Write what the design does not try to do. An anti-goal protects the moments from features that make them worse.

## Tests for the spec

- **Trace test:** Ask "why" for each limit until you reach the moment. If you do not reach it, remove the limit.
- **Reading test:** Read each limit as two different people. If it has two meanings, write it again.
- **Swap test:** Think of a design with different technology that gives the same moments. If the spec rejects it, the spec describes a solution.
- **Failure test:** Name a possible design that fails the spec. If you cannot, the limits are too weak.

## Template

```markdown
# Experience spec: [project]

## Moment 1: [name]
[Time, place, person, goal, and the detail that makes it difficult]

## Moment of failure: [name]
[What goes wrong, and what the person must feel and know]

## Feelings
[two or three]

## Limits
| Feeling | Limit | Moment | Test |
|---------|-------|--------|------|
| | | | |

**Problem limit:** [the limit that tests the problem in the brief]

## Anti-goals
[what the design does not try to do]
```

## Example: expense reports

**Problem in the brief:** Workers delay their reports, and then lose the receipts.

**Moment 1:** It is 21:10 at an airport exit. A worker pays for a taxi, with one hand on a suitcase.

**Moment of failure:** The receipt photo is not readable. The worker still has the receipt, but only for the next minute.

**Feelings:** done, and sure.

| Feeling | Limit | Moment | Test |
|---------|-------|--------|------|
| Done | One action with one hand, in less than 10 seconds | 1 | Five people try it with a bag in one hand. |
| Done | Four of five workers finish the record before they put the phone away (assumption). | 1 | Watch five workers after a real payment. |
| Sure | The worker sees the payment date before they close the app. | 1 | Ask each person when the money arrives. |
| Sure | The app reports a bad photo in less than 1 second. | Failure | Use ten bad photos. |

**Problem limit:** Four of five workers finish the record before they put the phone away. The first limit is not sufficient, because a worker can delay a fast action.

**Anti-goals:** Detailed reports for finance are not a goal of this design.

## Mistakes to prevent

- **You write a business goal.** "More sales" is a result. Write the experience that causes it.
- **You write only the good path.** A payment that fails must also have a feeling and a limit.
- **You write a limit without a test.** "Easy to use" cannot fail a design.
