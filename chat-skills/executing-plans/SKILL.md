---
name: executing-plans
description: Use when carrying out a written implementation plan step by step in this conversation, as the implementer yourself - keeps a visible progress record, proves each step with real output, and ends with a separate whole-work review
---

# Executing Plans

Execute the plan yourself, task by task, in this conversation. One
separate review of the whole result at the end.

**Core principle:** The plan already did the thinking. Execute it exactly,
prove each step with a check you watched fail and then pass, and leave a
record that survives your own forgetting.

**Narration:** keep the talk short. The progress record and the real
output carry the story.

**Continuous execution:** Don't stop to ask "should I continue?" after
every task. Work through the plan. The exception is the length of a
reply: when one reply can't hold the next task, end at a task boundary
with the progress record, and continue when they reply.

**Rulings, not stalls.** Conflicts, ambiguities, plan defects — decide them.
The spec is the binding authority, the plan is its argument, and your
judgment settles what neither answers. Record every decision in the
progress record as `Ruling: <what you decided> — <why> — <what it costs if wrong>`,
and keep going. Deviating from the plan without a recorded ruling is a
decision made in secret.

Three things stop you, and only these: something irreversible or
destructive; something security-sensitive; and a plan so broken that
every path forward is a guess. For those, stop and ask.

## When to Use

- You have a plan from the writing-plans skill and your human partner
  chose to execute it here.
- The work fits in this conversation: the code or deliverables can be
  produced and checked here. If it needs a real repository, its full test
  suite, or many files kept in sync, recommend running the plan in a
  coding agent such as Claude Code instead.

## Setup

1. Read the plan once. Note its Goal, Global Constraints, and Review Focus.
   If it names a spec, read that too: conflicts inside the plan resolve
   against the spec. A plan with no spec gets a note in the progress
   record saying rulings are provisional.
2. **Load the test-driven-development skill now, before Task 1.** It
   governs every step that produces code.
3. Scan for conflicts between tasks. For every task that consumes what an
   earlier task produces (the Interfaces blocks say which), check the
   names and types match. Rule on each mismatch against the spec and
   record it. If tasks share nothing, record `Pre-flight: no shared interfaces`.
4. Start the progress record (below) and show it.

## The Progress Record

Conversations get long and early details fade. The record is your
memory. Keep it as a file when you can create files, otherwise as a
block you repeat, updated, at the end of each reply:

```
# Progress — plan: <plan name>
- [x] Task 1: complete — <check run> → passed
- [ ] Task 2: in progress
- [ ] Task 3
Rulings:
- Task 2: Ruling: <finding> — <decision and why> — <cost if wrong>
Deferred minors:
- <one-liner>
```

When you pick the work up again, trust the record over your memory:
tasks marked complete are done; resume at the first one that isn't.

## The Task Loop

### 1. Take the task

Re-read that task's full text in the plan, even if you remember it. What
you remember is a summary; the plan has the exact values, signatures,
and test cases.

### 2. Work the steps

Follow the steps in their order. A test step's code is written first and
run first. Watching it fail is a step, not a formality: a test that passes
before the implementation exists is a finding about the test.

Every step that runs something has an `Expected:` line. Run it, read the
output, and compare:

- **Matches.** Next step.
- **The code is wrong.** Use the systematic-debugging skill. Find the
  cause; never patch the symptom to make the output match.
- **The plan is wrong** — a step contradicts the spec, an interface
  doesn't match, a command that can't work here. Make the smallest change
  that satisfies the spec, record the ruling, and continue.

**If you can run code here**, run it and show the real output.
**If you can't**, say so at that step. Give the exact command and the
output that would mean it passed, and mark the step "not run" in the
record. Never write an output you didn't see.

### 3. The completion contract

A task is complete only when all of these are true, with evidence in
this conversation, not inferred from the code looking right:

- Every test the task names exists and was run, and you read the output
  (or the step is honestly marked "not run").
- The task's final check passed.
- Every `Expected:` line was compared against real output.
- Every deviation from the plan has a `Ruling:` line.

The verification-before-completion skill governs the claim. If any item
is missing, the task isn't complete: finish it. Then mark it complete in
the record and take the next task.

## Final Review

When the last task is done, run any checks in the plan's closing sections
too. Then do the whole-work review as a **separate, labeled pass**: read
`../requesting-code-review/code-reviewer.md` and review everything you
produced against the plan, the spec, and the plan's Review Focus list.
Put what you know from writing it aside; read it as someone seeing it
for the first time.

Tell your human partner this was a self-review: the author reviewing
their own work is weaker than a fresh reviewer. Offer the alternative of
pasting the result, plan, and reviewer prompt into a new conversation.

Sort findings by what a person using the result would actually get if it
shipped, not by whether the spec mentioned it:

- **Critical and Important:** fix them in ONE pass. Each fix gets a test
  that reproduces the problem, fails, then passes; then re-run every test.
- **Minor:** record under "Deferred minors". Don't fix them unasked.
- A finding you decide not to fix is a ruling: record why the work stands.

## Finish

Your final message lists, in full:

- **Rulings I made**, in order, each with what it costs if wrong.
- **Deferred minors.**
- **Not run**: any check you couldn't run here, with its command.
- Where the deliverables are (files you created, or the blocks above).

These lists are the only place the decisions you took on your human
partner's behalf reach them.

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "I remember what Task N says" | You remember a summary. The plan has the exact values. Re-read it. |
| "The plan's code is right, skip watching the test fail" | A test you never saw fail proves nothing. It is one step. Run it. |
| "I can't run code, so I'll describe what the output would be" | Describing output you didn't see is fabrication. Mark it "not run" and give the command. |
| "The plan is wrong here, I'll just do the right thing" | Do the right thing and record the ruling. An unrecorded deviation is a decision made in secret. |
| "I'll update the record after a few tasks" | Long conversations lose detail without warning. Update it every task. |
| "Let me check in before the next task" | They asked you to execute the plan. Only the three stops stop you. |
| "I read my own work as I wrote it; the final review is redundant" | Writing and reviewing are different reads. Do the separate pass. |
| "Tests should pass, the change was trivial" | "Should" is not evidence. Run it, or say you didn't. |
| "I'll fix the minors too while I'm in there" | Every minor is work your partner didn't ask for. Record them; they decide. |
