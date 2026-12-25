# Internal Competition

Use this reference in Phase 5 and Phase 6. The input is all earlier artifacts. The output is two designs and `decision.md`.

One design has nothing to compare with, so its weak points stay hidden. Two complete designs make the differences clear.

## Set up the competition (Phase 5)

### 1. Find the question

Write the one question that the two designs answer differently. If the designs can agree on it, the competition gives no information.

### 2. Select the directions

| Pair | Direction A | Direction B |
|------|-------------|-------------|
| Change | Improve the known pattern | Start again from zero |
| Technology | Use proven parts | Use new parts from Phase 4 |
| Scope | Do only the core value | Do the full set of needs |

Use one direction that is safe. It gives a baseline, and it is a real option if the bold direction fails.

Use two designs. Add a third one only if the question has a third real answer.

### 3. Keep the competition fair

- Give the same packet to each designer. Change only the direction.
- Give each designer the same effort limit.
- Ask each designer for the same output: one page and one demo.
- Start the designers at the same time.

### 4. Ask for a demo

A demo lets people judge the experience, and a description lets them judge only the words. Use the smallest demo that shows the primary moment:

| Design | Possible demo |
|--------|---------------|
| Interface | One page that opens in a browser |
| API or library | A short program that calls it |
| Architecture | A diagram, and one request that goes through it step by step |
| Process or service | A script of the moment, with the exact words |

## Select the winner (Phase 6)

If you can start subagents, use a new one as the judge. The judge must not be a designer. Call the designs "A" and "B", and do not tell the judge which one is bold.

### The three gates

Use the gates in order. Go to the next gate only if the two designs pass the gate before it.

1. **Hard constraints.** A design that breaks one fails.
2. **Experience spec.** Put each demo through each moment, and record pass or fail for each limit. A design that misses a limit fails.
3. **Risk and cost.** Compare the open barriers, the cost to change the decision later, and the skills of the team. Then use the preferences in the brief.

If one design passes a gate and the other fails it, the first design wins. Before you name it the winner, check it against all remaining gates.

Do not add the gates into one score. A total score lets a low cost hide a bad experience.

### The adoption rule

The winner can take a part from the other design only if all three conditions are true:

- The part repairs a weakness that the comparison found.
- The core idea of the winner stays the same.
- The team can remove the part later without a new design.

A mix that fails this rule is a third design that nobody tested.

### If there is no winner

If the two designs fail gate 1 or gate 2, do not select the better failure. Write what the demos showed. Then go back to Phase 2 for a wrong assumption, or to Phase 3 for a wrong limit.

### After the selection

The winner is a start, not a finished product. Its details can change with each new demo, but its core idea stays. The iPhone keyboard is an example: see "The keyboard competition" in `history.md`.

## Template

```markdown
# Decision: [project]

**Question:** [the question that the designs answer differently]

| Gate | Design A | Design B |
|------|----------|----------|
| Hard constraints | | |
| [each experience limit] | | |
| Risk and cost | | |

**Winner:** [A, B, or none]
**Primary reason:** [the gate that decided, and the evidence]
**Adopted from the other design:** [part, and the weakness that it repairs]
**Largest risk:** [risk, and its fallback]
**First step:** [one action, its owner, and its date]
**Stop condition:** [the result that ends the project]
```

## Example: expense reports

**Question:** Who starts the record, the worker or the card payment?

- **Design A (proven parts):** The worker takes a photo, and then corrects a form with three fields.
- **Design B (start from zero):** The card payment opens one question on the phone: "Work or private?"

| Gate | Design A | Design B |
|------|----------|----------|
| Hard constraints | Pass | Pass |
| One action with one hand, in less than 10 seconds | Fail: three fields | Pass |
| The worker sees the payment date | Pass | Pass |
| A report of a bad photo in less than 1 second | Pass | Pass: there is no photo |
| Risk and cost | Not compared | Acceptable: the bank connection is an open barrier with a fallback |

**Winner:** Design B.
**Primary reason:** Design A fails gate 2, because the form needs two hands.
**Adopted from Design A:** The photo of the receipt for cash payments. Design B has no answer for cash.
**Largest risk:** The bank sends the payment data late. The fallback is a daily list of open payments.
**First step:** Ten workers try the question for one week.
**Stop condition:** More than 10% of the payments need a manual correction.
