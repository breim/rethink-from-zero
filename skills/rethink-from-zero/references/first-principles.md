# First Principles

Use this reference in Phase 2. The input is `brief.md`. The output is `first-principles.md`.

A convention is an old answer to an old problem. This phase finds the problem below each convention, and then looks for a better answer.

## Method

### 1. Write the core value

Write one sentence: who gets which result. Do not name a product, a screen, or a technology.

- Weak: "An app where workers submit expense reports."
- Strong: "Workers get back the money that they paid for the company."

The weak sentence already contains a solution, so it protects that solution from questions.

### 2. List the assumptions

Write at least eight assumptions, or five for the small size. The first ones are easy to find, and the useful ones usually come later. Look in these places:

- What does each product in this category have?
- Which steps does the user do only because the system needs them?
- Who must approve, check, or enter something?
- What does the team think that users do not accept?
- Which parts does a different team, layer, or supplier own?

### 3. Sort each assumption

| Type | Test | Action |
|------|------|--------|
| Fact | It is true for people, physics, or mathematics. | Keep it. |
| Constraint | A named owner sets the limit, for example a law. | Move it to the hard constraints. |
| Belief | Somebody says that it is true, but nobody checked it. | Test it in Phase 4, or question it. |
| Convention | It is true only because products work that way today. | Question it. |

### 4. Question each convention

Answer these questions in order:

1. Which problem does the convention solve?
2. Does that problem occur for these users?
3. Is there a different way to solve the problem?
4. Can the design remove the problem fully?

Then give a verdict: **keep**, **change**, **remove**, or **compete**. Use "compete" if you cannot decide without a demo. That convention becomes the question for Phase 5. Keep a convention when it solves a real problem better than the alternatives. A difference that does not help the user has no value.

### 5. Rebuild

Start from zero, and add only the parts that the core value needs. Give a reason for each part. Then ask two questions:

- Do users get the real thing, or a reduced copy of it?
- Do the layers work as one design, for example the interface, the data, and the hardware?

## If you find no good alternative

Use one of these questions:

- **Future:** People solved this problem 20 years from now. What did they stop doing?
- **Visitor:** A person who never saw this category has the problem. What do they try first?
- **Inversion:** Take the strongest limit. What becomes possible if it is the primary feature?

## Template

```markdown
# First principles: [project]

**Core value:** [who gets which result]

| Assumption | Type | Problem that it solves | Verdict | Reason |
|------------|------|------------------------|---------|--------|
| | | | | |

**Rebuilt system:** [the smallest system that gives the core value]
**New possibilities:** [what the removed conventions make possible]
```

## Example: expense reports

**Core value:** Workers get back the money that they paid for the company.

| Assumption | Type | Problem that it solves | Verdict | Reason |
|------------|------|------------------------|---------|--------|
| Tax rules need a receipt. | Constraint | Proof of the cost | Keep | The law sets it. |
| The worker writes a report. | Convention | Finance needs the amount and the purpose. | Compete | The card payment has the amount, but not the purpose. |
| A manager approves each expense. | Convention | Control of fraud | Change | Rules can approve small amounts. |

**Rebuilt system:** The card payment starts the record. The worker adds only the data that the system cannot know.

## Mistakes to prevent

- **You remove a need, not a convention.** A private app needs access control. It does not always need a password.
- **You sort a convention as a fact.** If no person or law can enforce it, it is not a constraint.
- **You question only the interface.** Prices, approvals, and data owners are also conventions.
