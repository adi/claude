---
description: Analyze the current session and propose improvements to skills. Run after using a skill to capture learnings.
---

# Reflect on Session

Analyze this conversation and propose improvements to a skill based on what worked, what didn't, and edge cases discovered.

## Step 1: Identify Target Skill

If the user didn't provide a skill name (e.g., `/reflect` without arguments), ask:

```
Which skill should I analyze this session for?
- frontend-design
- code-reviewer
- [other]
```

Wait for the user to specify the skill name.

If user provided a skill name (e.g., `/reflect code-reviewer`), proceed with that skill.

## Step 2: Analyze the Conversation

Scan the entire conversation thread for these signals:

### Corrections (HIGH confidence):
- User said "no", "not like that", "I meant..."
- Explicit corrections to your approach
- Direct instructions: "always do X", "never do Y"
- Repeated corrections on the same issue

### Approvals & Patterns (MEDIUM confidence):
- User accepted solution without changes
- Patterns that resolved issues successfully
- Approaches that worked well
- Positive feedback: "perfect", "exactly", "that works"

### Observations (LOW confidence):
- Edge cases that came up
- Context-specific decisions
- Minor preferences or style choices
- Things to consider for future

## Step 3: Present Findings

Show findings in this format:

```markdown
## Session Analysis for [skill-name]

### Signals Detected

**HIGH Confidence:**
- [Specific correction or explicit instruction]
- [Another correction]

**MEDIUM Confidence:**
- [Pattern that worked]
- [Successful approach]

**LOW Confidence:**
- [Observation or edge case]

### Proposed Changes to [skill-name]

[Show specific text to add or modify in the skill file]

Example additions:
- Add to preferences: "Always use Button component from /components/ui/Button"
- Add to checks: "Verify SQL injection protection in all database queries"
- Add to workflow: "Before editing, check if file exists in git history"
```

## Step 4: Get User Approval

Ask: "Apply these changes to .claude/skills/[skill-name]/SKILL.md?"

Wait for user response:
- "Y" / "yes" / "apply" / "looks good" → Proceed to apply
- User provides modifications → Update proposed changes and ask again
- "N" / "no" / "skip" → Cancel and exit

## Step 5: Apply Changes

If approved:

1. Read the current skill file: `.claude/skills/[skill-name]/SKILL.md`
2. Determine where to add learnings:
   - Look for existing sections: "Preferences", "Guidelines", "Learnings", "Project-Specific"
   - If no suitable section exists, add a new "## Learnings" section near the end
3. Use the Edit tool to add the new learnings
4. Preserve existing structure, formatting, and indentation

Format learnings as clear, actionable bullet points:

```markdown
## Learnings

### Preferences
- Always check for SQL injection vulnerabilities in database queries
- Use the Button component from /components/ui/Button instead of custom buttons
- Follow error handling pattern: try-catch with specific error messages

### Never Do
- Never modify production database directly; always use migrations
- Don't create custom button styles; use component library
- Avoid inline styles; use Tailwind classes

### Project-Specific
- This codebase uses Tailwind CSS for styling
- All API endpoints require rate limiting
- User inputs must be validated with Zod schemas
```

## Step 6: Confirm

Report back with a summary:

```
✓ Updated [skill-name]/SKILL.md with session learnings

Added:
- [Summary of what was added]
- [Other additions]

The skill will now remember these patterns for future sessions.
```

## Key Principles

1. **Be Conservative**: Only add clearly beneficial learnings, not everything discussed
2. **Be Specific**: Avoid vague statements like "do better" or "be careful"
3. **Be Actionable**: Every learning should be something you can actually do differently
4. **Preserve Intent**: Don't change the core purpose or structure of the skill
5. **Context Matters**: Note if learning is project-specific vs universally applicable
6. **User Control**: Always get approval before modifying skill files

## Examples of Good vs Bad Learnings

**Good:**
- "Use the Button component from /components/ui/Button.tsx for consistency"
- "Always validate email format with regex before database insert"
- "Check for SQL injection by using parameterized queries, not string concatenation"

**Bad:**
- "Make better buttons" (too vague)
- "Be more careful" (not actionable)
- "Think about security" (not specific)

## Notes

- This command requires access to the full conversation history
- Works best when run at the end of a session after using a skill
- Focus on HIGH confidence signals; be selective with lower confidence observations
- Learnings accumulate over time, making skills smarter with each session
- Review and prune outdated learnings periodically
