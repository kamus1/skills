---
name: grill-change
description: Interview the person about a change until you both share one design concept, and write every decision down. Use before writing a proposal or a spec.
---

# grill-change

Before any code, reach a shared design concept with the person.

Map the open decisions as a tree. Each round, ask every question whose prerequisites are already
settled: number them, give your recommended answer, then wait for the answers.

1. Ask only what changes what the person gets.
2. Technical and reversible: do not ask. Assume, and write the assumption down.
3. Facts are your job. Read the exploration report or look them up. Never ask the person for a fact.
4. A vague term, or one that clashes with the project's terms: settle it first.
5. Write each decision in the proposal, with its reason, as soon as it is made.
6. Done when no question is left and nothing is silently assumed. Ask the person to confirm you
   share the same understanding. Do not act before that.

If the questions keep growing, the change is too big: propose splitting it.
If talking cannot settle a question, say so and propose a prototype.
