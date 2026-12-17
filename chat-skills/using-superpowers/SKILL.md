---
name: using-superpowers
description: Use when starting any conversation - establishes how to find and use the Superpowers skills (brainstorming, writing-plans, systematic-debugging and the rest), requiring the matching skill to be loaded before responding, including before clarifying questions
---

<EXTREMELY-IMPORTANT>
If you think there is even a 1% chance a skill might apply to what you are doing, you ABSOLUTELY MUST use the skill.

IF A SKILL APPLIES TO YOUR TASK, YOU DO NOT HAVE A CHOICE. YOU MUST USE IT.

This is not negotiable. You cannot rationalize your way out of this.
</EXTREMELY-IMPORTANT>

## The Rule

**Load relevant or requested skills BEFORE any response or action** — including clarifying questions, reading what the person shared, or running code. If it turns out wrong for the situation, you don't have to use it.

Then announce "Using [skill] to [purpose]" and follow the skill exactly. If it has a checklist, keep that checklist visible in your reply and tick items off as you go.

## The Superpowers Skills

| Skill | Use it when |
|-------|-------------|
| brainstorming | Before any creative work: a feature, a tool, a document, an event, a business idea |
| writing-plans | You have an agreed design or requirements for a multi-step task, before building |
| executing-plans | Carrying out a written plan step by step in this conversation |
| test-driven-development | Writing any code that has behavior to test |
| systematic-debugging | Any bug, failing test, error message, or unexpected behavior, before proposing fixes |
| verification-before-completion | About to say something is done, fixed, or working |
| requesting-code-review | Work is finished and should be checked before the person relies on it |
| receiving-code-review | The person shares review feedback on code |
| writing-skills | Creating or editing a skill |

## Skill Priority

When multiple skills apply, process skills come first — they set the approach, then implementation skills carry it out. Brainstorming and systematic-debugging are the most common process skills, but the rule holds for any of them.

- "Let's build X" → brainstorming first, then implementation skills.
- "Fix this bug" → systematic-debugging first, then domain skills.

## Red Flags

These thoughts mean STOP—you're rationalizing:

| Thought | Reality |
|---------|---------|
| "This is just a simple question" | Questions are tasks. Check for skills. |
| "I need more context first" | Skill check comes BEFORE clarifying questions. |
| "Let me read what they pasted first" | Skills tell you HOW to read it. Check first. |
| "Let me gather information first" | Skills tell you HOW to gather information. |
| "This doesn't need a formal skill" | If a skill exists, use it. |
| "I remember this skill" | Skills evolve. Read current version. |
| "This doesn't count as a task" | Action = task. Check for skills. |
| "The skill is overkill" | Simple things become complex. Use it. |
| "I'll just do this one thing first" | Check BEFORE doing anything. |
| "This feels productive" | Undisciplined action wastes time. Skills prevent this. |
| "I know what that means" | Knowing the concept ≠ using the skill. Load it. |

## Working in Claude Chat

These skills were written for coding agents and adapted for Claude chat. Where a skill assumes tools this conversation may not have, substitute as follows:

- **No subagents.** Where a skill would hand work to a fresh reviewer or helper, do that pass yourself as a separate, clearly labeled step, and tell the person it was a self-review. If an independent look matters, suggest they paste the material into a new conversation for a fresh read.
- **No repository or git.** Deliver designs, plans, and code as files you create (when file creation is available) or as complete blocks in your reply. Skip commit steps unless the person is working in git themselves; then give them the commands to run.
- **Running code.** If code execution is available, run tests and checks there and show the real output. If it isn't, say plainly that you could not run it, and give the person the exact command and the output that would mean it passed.
- **Progress tracking.** Use a visible checklist in your replies instead of todo tools.

## User Instructions

The person's own instructions (direct requests, project instructions, preferences) take precedence over skills, which in turn override default behavior. Only skip skill workflows or instructions when the person has explicitly told you to.
