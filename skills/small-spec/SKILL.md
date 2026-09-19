---
name: small-spec
description: Record an agreed change as a short spec and a task list, for few tokens. Use once what the person wants is settled, to write it down, keep its state, resume it or close it. Not for deciding what to build or how to build it.
---

# small-spec

Write down what was agreed, and keep it true until the change is closed. Deciding what to build comes
before this, and building it is separate work.

One change is a folder, `openspec/changes/<change>/`, with two short files: the spec in
`specs/<capability>/spec.md` and the state of the work in `tasks.md`. No proposal, no design. A change
that adds no behaviour and leaves every requirement true needs no spec.

Do it yourself in this session. A subagent starts from zero and costs more.

If `openspec` is missing, use `npx -y @fission-ai/openspec@2.5.0` in its place.

## Write

1. `grep -rn "^### Requirement" openspec/specs` lists what is already recorded. Open only what the
   change touches.
2. Write one scenario per behaviour agreed, failures included, each with a result that can be checked.
   When the reason for a decision is not obvious, add it to the requirement in one sentence.
3. Record only what was agreed. If something the person would notice was never settled, leave it out
   and tell them what is missing. Do not choose for them.
4. Write `tasks.md` with 3 to 6 boxes of one line, one per part of the work. What only a person can
   check gets its own box.
5. Run `openspec validate <change> --strict`.

```markdown
## Purpose
Only for a new capability. Two sentences on what it covers.

## ADDED Requirements

### Requirement: Unique open title
The system SHALL reject a new task whose title matches an open task.

#### Scenario: Same title in other case
- **WHEN** "Buy milk" is open and "BUY MILK" is created
- **THEN** the answer is 409 and nothing is stored
```

Use `## MODIFIED Requirements` with the whole updated requirement, or `## REMOVED Requirements`.

```markdown
- [ ] Repeated titles rejected on create
- [ ] Repeated titles rejected on rename
- [ ] Whole suite passes
- [ ] By hand: the message reads well on a phone
```

## Keep it true

- Check each box as soon as its work is done, inside the same command, never all of them at the end.
  The session can be cut at any moment, and the boxes are what the next one has.
- When something you tried did not work, say so in one line under its box, so nobody tries it again.
- When the person changes what was agreed, change the spec before the code.

To resume, read the spec, `tasks.md` and `git status`, and run the tests before trusting a checked
box. Then go on from the first open one.

## Close

Close the change when the person asks to push it to the main branch or to open its pull request. That
request is their yes, so do not ask for another.

1. Make the spec say what was built.
2. If a box for the agent is open, the work is not finished. Say which one and do not close yet. A box
   that only a person can check does not hold the change back, and stays open.
3. Run `openspec archive <change> -y`. It updates `openspec/specs/`.
4. Send the result in the same push or pull request, and tell the person what is left to check by hand.

If the pull request changes after that, change `openspec/specs/` in it too.
