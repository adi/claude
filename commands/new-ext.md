---
description: Create a new skill or slash command with proper structure and frontmatter
---

# Create New Skill or Command

Help create a new skill or slash command with the correct file structure and content.

## Step 1: Determine Type

Ask the user:

```
What would you like to create?

1. Slash Command - Invoked explicitly with /command-name (simpler, single file)
2. Skill - Auto-discovered by Claude based on context (more powerful, directory structure)
```

Wait for user to choose option 1 or 2.

## Step 2: Gather Information

Ask the user for:

1. **Name**: What should it be called? (lowercase, hyphens only, e.g., "code-reviewer", "reflect")
2. **Description**: What does it do and when should it be used? (1-2 sentences)
3. **Purpose**: What problem does it solve or what workflow does it enable?

Optional information:
4. **Example usage**: How would someone use this?
5. **Key steps**: What are the main steps in the workflow?

## Step 3: Create File Structure

### For Slash Commands (Option 1):

Create file at: `.claude/commands/[name].md`

Use this template:

```markdown
---
description: [Brief description of what this command does]
---

# [Command Name]

[Detailed description of the command purpose]

## Workflow

### Step 1: [First Step]
[What happens first]

### Step 2: [Second Step]
[What happens next]

### Step 3: [Final Step]
[How it completes]

## Key Principles

- [Important guideline 1]
- [Important guideline 2]

## Examples

[Show example usage or outputs]

## Notes

- [Any important considerations]
```

### For Skills (Option 2):

Create directory: `.claude/skills/[name]/`
Create file: `.claude/skills/[name]/SKILL.md`

Use this template:

```markdown
---
name: [skill-name]
description: [Clear description with trigger keywords for auto-discovery]
---

# [Skill Name]

[Detailed description of what this skill does]

## Purpose

[Why this skill exists and what problems it solves]

## Workflow

### Step 1: [First Step]
[What happens first]

### Step 2: [Second Step]
[What happens next]

### Step 3: [Final Step]
[How it completes]

## Key Principles

- [Important guideline 1]
- [Important guideline 2]
- [Important guideline 3]

## Examples

[Show example scenarios where this skill would be used]

## Learnings

[Section for accumulated learnings over time - starts empty]

## Notes

- [Important considerations or limitations]
```

## Step 4: Validate Frontmatter

Ensure the frontmatter is correct:

**For Commands:**
- Must have `description` field
- Use YAML format with `---` delimiters
- Description should be concise (one line)

**For Skills:**
- Must have `name` field (lowercase, hyphens, max 64 chars)
- Must have `description` field (max 1024 chars)
- Use YAML format with `---` delimiters
- Description should include trigger keywords

## Step 5: Create the File

1. Check if directory exists (create if needed)
2. For skills, create the directory structure first
3. Write the file with proper frontmatter and content
4. Verify the file was created successfully

## Step 6: Test and Confirm

Report back:

```
✓ Created [type]: [name]

Location: [file path]

To use:
- [How to invoke it]

Next steps:
- Try it out with: [example command]
- Customize the workflow steps as needed
- Add learnings over time with /reflect
```

## Examples of Good Skills/Commands

**Good Slash Command Ideas:**
- `/commit` - Create git commits with proper messages
- `/test` - Run tests and fix failures
- `/docs` - Generate documentation
- `/review` - Review code for issues

**Good Skill Ideas:**
- Code reviewer - Automatically review PRs for common issues
- Frontend design - Help implement UI components consistently
- API designer - Design RESTful APIs following best practices
- Database optimizer - Analyze and optimize database queries

## Key Principles

1. **Start Simple**: Don't over-engineer the first version
2. **Clear Purpose**: Every skill/command should solve one problem well
3. **Actionable Steps**: Break down the workflow into clear steps
4. **Iterative Improvement**: Use `/reflect` to improve over time
5. **Good Naming**: Use descriptive, lowercase names with hyphens

## Frontmatter Best Practices

**Name:**
- Lowercase letters, numbers, hyphens only
- Descriptive but concise
- Examples: `code-reviewer`, `git-helper`, `test-runner`

**Description:**
- Clear and specific about what it does
- Include trigger keywords for skills (words users might say)
- Keep under 200 characters for commands, can be longer for skills
- Examples:
  - "Review code for security issues, performance problems, and best practices"
  - "Create git commits with conventional commit format and meaningful messages"

## Notes

- Commands are simpler and faster to create
- Skills are more powerful but require more setup
- Start with a command, convert to skill if needed later
- Use `/reflect` after using your new skill/command to improve it
- Keep workflows focused on one primary task
