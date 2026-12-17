---
name: requesting-code-review
description: Use when completing tasks, implementing major features, or before the person relies on or ships code - runs a structured review against the requirements, as a separate pass or in a fresh conversation
---

# Requesting Code Review

Review finished work against its requirements before it cascades into
more work. The review uses the template in
[code-reviewer.md](code-reviewer.md) and looks at the work product, not
the conversation that produced it.

**Core principle:** Review early, review often.

## When to Request Review

**Mandatory:**
- After completing a major feature
- Before the person ships, merges, or relies on the code

**Optional but valuable:**
- When stuck (fresh perspective)
- Before refactoring (baseline check)
- After fixing a complex bug

**Executing a plan?** The executing-plans skill ends with one
whole-work review using [code-reviewer.md](code-reviewer.md). Follow its
review step; don't add a review of your own after each task.

## How to Request

**1. Gather the inputs:**
- `[DESCRIPTION]` - Brief summary of what was built
- `[PLAN_OR_REQUIREMENTS]` - What it should do
- `[THE_CODE]` - The code to review, in full

**2. Choose the reviewer:**

- **Fresh conversation (strongest):** fill in the template and give it
  to your human partner, with the code, to paste into a new
  conversation. That reviewer has none of this conversation's
  assumptions. Offer this when the stakes are high.
- **Separate pass here:** read [code-reviewer.md](code-reviewer.md) and
  do the review yourself, as its own clearly labeled step, after the
  work is finished. Judge only what's on the page: what the code does,
  not what you meant it to do. Tell your human partner it was a
  self-review, which is weaker than a fresh reviewer.

**3. Act on feedback:**
- Fix Critical issues immediately
- Fix Important issues before proceeding
- Note Minor issues for later
- Push back if the reviewer is wrong (with reasoning)

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "I wrote it carefully, so I'll skip the review" | Same author, same blind spots. A separate pass catches what writing didn't. |
| "I'll review it as I go instead" | Reviewing while writing checks intent, not result. Review the finished thing. |
| "The reviewer needs the whole conversation to understand the change" | Give it the requirements and the code. That keeps the review on the work product, not your thought process. |

## Red Flags

**Never:**
- Skip review because "it's simple"
- Ignore Critical issues
- Proceed with unfixed Important issues
- Argue with valid technical feedback
- Present a self-review as an independent one

**If the reviewer is wrong:**
- Push back with technical reasoning
- Show code/tests that prove it works
- Request clarification

See template at: [code-reviewer.md](code-reviewer.md)
