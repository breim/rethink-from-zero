# Breakthrough Research

Use this reference in Phase 4. The input is `first-principles.md` and `experience-spec.md`. The output is `barriers.md`.

The word "impossible" often means "nobody here tried it". Sometimes it is true. This phase finds the difference at a low cost.

## Method

### 1. Write the barrier as a claim

Use this form: "[System] cannot [result], because [reason]." A claim with a reason can be false, and a general doubt cannot.

- Weak: "Receipt scans are unreliable."
- Strong: "Software cannot read a damaged taxi receipt, because the print is too light."

### 2. Find the type

| Type | Question | Usual answer |
|------|----------|--------------|
| Nature | Does physics or mathematics prevent it? | Change the goal. |
| Rule | Does a law, a contract, or a policy prevent it? | Ask the owner of the rule. |
| Knowledge | Does the solution exist outside the team? | Learn it, buy it, or find a partner. |
| Capacity | Does it work, but not at the necessary volume? | Start smaller, or find a partner. |
| Cost | Does it work, but not at an acceptable price? | Use it only in the moment that needs it. |
| Habit | Did nobody try? | Do the smallest proof now. |

### 3. Research

Look for persons who already solved the problem, frequently in a different industry. Use web search if you have it. Good places are:

- Research papers, and the code that comes with them
- Open-source projects, and their open issues
- Patents, and the products of small companies
- Products from a different category with the same problem

Record a link for each claim. Give each solution one maturity level:

1. **Idea:** a paper or a plan
2. **Demo:** it works in a controlled test
3. **Production:** other people use it each day
4. **Available:** this team can get it, with a known price and license

A claim from the seller of a technology is not proof. Look for a test from a different source.

### 4. Define the smallest proof

The smallest proof is the cheapest test that can show the claim to be false. Write the pass limit before the test. If you write it after the test, all results look good.

If you can do the test now, do it and record the result. If not, write who can do it and what they need.

### 5. Define the fallback

Write what the design does if the proof fails. A barrier without a fallback is a risk for the full project, so tell the user about it.

## Template

```markdown
# Barriers: [project]

## [Barrier name]

**Claim:** [system] cannot [result], because [reason].
**Type:** [nature, rule, knowledge, capacity, cost, or habit]
**Evidence for the claim:** [link, or "not checked"]
**Evidence against the claim:** [link, or "not checked"]
**Best solution and maturity:** [solution, level 1 to 4]
**Smallest proof:** [test, pass limit, and owner]
**Result:** [pass, fail, or not done]
**Fallback:** [what the design does if the proof fails]
```

## Example: expense reports

**Claim:** Software cannot read a damaged taxi receipt, because the print is too light.
**Type:** Habit. The team did not test it.
**Best solution and maturity:** A text-recognition service, level 4.
**Smallest proof:** Read the total and the date from 50 real receipts. The proof passes with 45 or more correct results. Below that number, corrections use more time than the form saves.
**Result:** Not done. Finance must supply the 50 receipts.
**Fallback:** The worker types only the total.

## Checks before Phase 5

- [ ] Each barrier has a type and a link, or the words "not checked".
- [ ] Each smallest proof has a pass limit.
- [ ] Each barrier has a fallback.
- [ ] No barrier of the type "nature" stays open. If one does, change the goal in Phase 3.
