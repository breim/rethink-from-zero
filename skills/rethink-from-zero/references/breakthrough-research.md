# Breakthrough Research

**Never accept "no" as an answer. Find or create breakthrough technology.**

"Impossible" usually means "nobody here did it". It is the start of the work, not the end.

## Find what is behind the "no"

Ask who says it, and why. The reason tells you what to do next.

| Behind the "no" | What to do |
|-----------------|------------|
| Habit: nobody tried | Try it now, with the crudest version that can work. |
| Fear: the risk looks too large | Make the first step so small that nobody can fear it. |
| Knowledge: the solution is outside the team | Learn it, get it, or work with the people who have it. |
| Capacity: it works, but not at the necessary volume | Start with one case that works. Then find a partner for the volume. |
| Cost: it works, but the price is too high | Use it only in the moment that needs it, or create a cheaper method. |
| Nature: physics or mathematics prevents this path | Close the path and keep the goal. Find a different path to the same moment. |
| Rule: a law or a person prevents it | This is not a technology problem. Ask the owner of the rule. |

Do not accept a general doubt. "Voice is unreliable" gives you nothing to solve. "The model loses names in a noisy car" gives you a problem to attack.

## Find it

Somebody possibly solved the problem already, frequently in a different industry. Look for work that is not in a product yet:

- Research papers, and the code that comes with them
- Open-source projects, and their open issues
- Patents, and the products of small companies
- Products from a different category with the same problem

Search for the problem, not for the category. A search for the category gives you the conventions again.

A claim from the seller of a technology is not proof. Run it, or find a test from a different source.

## Adapt it

A technology that is almost correct is a good start. Ask what stops it from working here. Then change that part:

- Join two known parts that nobody joined before.
- Move the work to a different place, for example from the server to the device.
- Move the work to a different time, for example to the minute before the tap.
- Limit the problem to the one moment that is important. A hard general problem can have an easy special case.

## Create it

If you find nothing that works, build it. Do not stop at "no solution exists".

1. **Name the missing part.** Write one sentence: "If we had [part], the moment would work."
2. **Build the crudest version that is real.** Ugly, slow, and expensive are acceptable. False is not acceptable.
3. **Put it in the moment.** Let a person use it, or run it on real data. Look at what happens, not at what you expected.
4. **Attack the worst weakness.** Then run it again. Continue until the moment works.

Each failure closes one path and tells you about the next one. Write what you learned, change the approach, and try again. The same attempt two times is not persistence.

When many attempts fail, go back to the goal. Ask which assumption is the same in all of them. That assumption is usually the real barrier.

## Example: expense reports

**The "no":** "Software cannot read a damaged taxi receipt."

**Behind it:** Habit. The team had one bad experience, years ago, and nobody tried again.

**Find:** Run a current text-recognition model on 50 real receipts today. The old experience does not count.

**Adapt:** The app knows the card payment. It does not need to read the total. It only needs to match the receipt to a payment, and this problem is easier.

**Create:** If the match also fails, remove the paper from the moment. The card payment starts the record, and the phone asks one question: "Work or private?" The law still needs a receipt, so the app gets an electronic one from the taxi company. Build that screen, and try it after a real taxi payment.

The goal stayed the same in all three steps. Only the path changed.

## Before you say that something cannot be done

- [ ] You know the exact reason, and not only a general doubt.
- [ ] You looked outside the category.
- [ ] You built or ran something, and did not only read about it.
- [ ] You tried a path that does not share the assumption of the first one.

If all paths fail, tell the user what you tried and what each attempt showed. Then give the nearest thing that works today, and the part that is still missing.
