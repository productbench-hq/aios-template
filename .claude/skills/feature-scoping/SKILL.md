---
name: feature-scoping
description: Breaks a vague idea into a tree of parts, expands each branch until its scope is visible, then sorts the leaves into first release, later and out. Use when the user says "scope this", "break this down", "map this idea", or runs /feature-scoping.
disable-model-invocation: true
---

# feature-scoping

**What it does:** Turns a rough idea into a tree of parts, goes as deep as each branch needs, and sorts what the first release needs from what can wait.
**Not in scope:** Estimates of any kind (time, effort, t-shirt sizes). User stories and tickets. Choosing priorities for the user. Writing anything outside this chat before a yes.

## Steps

1. **Capture the root.** Write the idea as one plain sentence. Ask at most two questions, one at a time, only for what that sentence can't say yet: the problem, and who it's for. Done when: the user has confirmed the root sentence.

2. **Expand the root.** Give 3 to 7 children. Each child is a thing the idea needs, named as a noun phrase, and tagged as one of: capability, data, integration, constraint, open question. Show the tree as an indented list. Done when: the user has said which children they kept, renamed or cut.

3. **Expand each branch until every node is a leaf.** Work depth-first: finish one branch before starting the next. A node is a leaf when all three hold:
   - It names one thing a user does, or one thing the system holds.
   - You can say how someone would check it works.
   - No open question blocks it.

   Otherwise expand it again. Done when: every node is a leaf or sits on an open question.

4. **Settle the open questions.** Attach each open question to the node it blocks. Ask them one at a time, most-blocking first. Give your recommended answer with a one-line reason, so the user can answer yes. Done when: each question is decided, or marked "parked" with the node it blocks.

5. **Check coverage.** For each branch, ask: what happens before this, during it, and when it fails? Who else touches it? What data does it create or read? Add missing nodes, then run steps 3 and 4 on them. Done when: a full pass adds no new nodes.

6. **Sort the leaves.** Tag each leaf **First release**, **Later** or **Out**. A parent takes its tag from its leaves. Cutting a node removes its whole subtree. Before a leaf goes into First release, check it for bloat. If it looks like bloat, show this block and wait for a yes:

   ```
   ⚠️ SCOPE CHECK: [node]
   Adds [X] for [Y]. Not needed for the first release because [reason].
   Recommend: [First release / Later / Out].
   → Include or exclude?
   ```

   Bloat signs: complexity without user value, edge cases before core cases, a dependency nobody named, "while we're at it". Done when: every leaf has a tag the user has approved.

7. **Write the document.** Ask where to save it. Default: `<feature-slug>-scope.md` in the current folder. Fill in `template.md` in this skill's folder. Done when: the file is saved and the user has its path.

## Rules

- Never add a node to the scope without the user's yes.
- Decide the structure yourself and say what you decided. The user corrects it.
- One question at a time.
- Keep the tree to what the idea needs. Do not add nodes because they are possible.

## Example

**Input:** "A booking page for my salon."

```
Online booking for one salon [capability]
- Choose a service [capability]
  - Services with duration and price [data]
  - Which staff do which service [data]
- Pick a time [capability]
  - Free slots from staff calendars [integration]
    - Calendar provider? [open question, parked]
  - Buffer between appointments [constraint]
- Confirm the booking [capability]
  - Deposit or full payment? [open question]
- Reminders by text [capability] → Later
```

## Pre-flight

- [ ] Does one job, described in one sentence
- [ ] Has a "Not in scope" line
- [ ] Started with `/feature-scoping`
- [ ] Every step ends in a "Done when"
- [ ] Waits for a yes before writing the file
- [ ] Ran on two or more real ideas, and changed something after the first
