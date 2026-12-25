# Purple Dorm Isolation

Use this reference in Phase 5, together with `internal-competition.md`.

The name comes from the closed workspace of the original iPhone team. Here, isolation has one purpose: each designer finds an answer without the answers of other people.

Isolation removes opinions. It does not remove facts. A designer who does not know a hard constraint makes a design that nobody can use.

## The packet

Each designer gets one packet, and nothing more.

| Put in the packet | Keep out of the packet |
|-------------------|------------------------|
| The problem and the core value | The other design, and the fact that it exists |
| The facts from Phase 2 | The conventions, their verdicts, and the rebuilt system |
| The full experience spec | Names and screens of competitors |
| The hard constraints, resources, and assumptions from the brief | Preferences, because the judge uses them in gate 3 |
| General limits and proof results from Phase 4 | Your opinion about the best answer |
| One direction | The other direction |
| The effort limit and the output format | The history of this conversation |

The rebuilt system stays out because it already favors one answer. If it is your bold direction, write it only in the direction of that designer. A barrier can also show it, so write each barrier as a general limit of technology or people.

## The limit of isolation

A language model knows the conventions from its training. A new agent forgets the conversation, but it does not forget the industry. For this reason, the prompt asks the designer to name each convention in the design and to give a reason for it.

## Prompt for a designer

Replace each field in brackets. Send the prompt to a new subagent. Do not use a fork, because a fork gets a copy of this conversation.

```markdown
Design a solution for the problem below. This message contains all the information that you need.

Problem: [sentence]
Core value: [sentence]
Facts: [list]
Experience spec: [full text]
Hard constraints: [list]
Resources: [list]
Assumptions: [list]
General limits and proof results: [list]
Effort limit: [words for the design, type of demo, and number of drafts]
Your direction: [one direction, in one or two sentences]

Rules:
- Follow your direction fully. Do not make a safe compromise.
- Obey each hard constraint.
- Research what is technically possible. Do not research products in this category.
- Stop when you reach the effort limit. Do not polish the demo.
- Read no files except the files in this list: [list, or "none"]

Write these two outputs:
1. [folder]/design.md, in the effort limit:
   - The core idea, in one sentence
   - Each moment, step by step
   - The parts of the system, and how they work together
   - How the design meets each limit
   - The known conventions that it uses, and the reasons
   - The weak points and the risks
2. [folder]/demo.[type]: the smallest demo that shows each moment in the experience spec

In your reply, give only the two paths and the core idea.
```

Give each designer a different output folder, with a name that does not show the direction. If they use the same folder, one designer can read the work of the other. After the two designers finish, copy the outputs into the project folder as `design-a.md` and `design-b.md`, with their demos.

## Work without subagents

If you cannot start subagents, use this sequence:

1. Write the packet to a file before you think about a solution.
2. Write the safe design first, and save it.
3. Go back to the packet. Do not open the first design again.
4. Write the bold design. Start from the core value, not from the first design.
5. Tell the user that the isolation was weaker, because one agent wrote the two designs.

If the user has two persons or two separate sessions, use them. They give better isolation than one agent.

## Checks before Phase 6

If a check on a design fails, ask its designer for one correction.

- [ ] The two packets are the same, except for the direction and the output folder.
- [ ] Each packet contains all hard constraints.
- [ ] No packet names a competitor or the other design.
- [ ] Each design names its conventions and gives the reasons.
