# Prompt Creation Guide

<purpose>
This guide helps AI agents create high-quality, consistent prompts for this repository.
When creating a new prompt, follow this structure and checklist to ensure quality
and consistency across all prompts.
</purpose>

---

## Prompt Template Structure

Every prompt in this repository MUST follow this structure:

```markdown
# [Action Name]

<purpose>
A single sentence describing what this prompt accomplishes.
</purpose>

<context>
Environmental assumptions and prerequisites:
- What tools/CLIs must be available
- What state the system should be in
- What permissions are needed
</context>

<instructions>

### Phase 1: [Information Gathering]
1. Gather necessary information...
2. Validate prerequisites...

### Phase 2: [Execution]
1. Execute the primary action...
2. Handle variations...

### Phase 3: [Verification]
1. Confirm success...
2. Report results...

</instructions>

<output>
Expected output format and what the user should see upon completion.
</output>

<examples>

### Example 1: [Typical Scenario]
**Context:** [Setup description]
**Action:** [What the agent does]
**Result:** [What the user sees]

### Example 2: [Edge Case]
**Context:** [Setup description]
**Action:** [What the agent does]
**Result:** [What the user sees]

</examples>

<safety>
- Conditions that should halt execution
- Required confirmations before destructive actions
- Rollback procedures if applicable
</safety>
```

---

## Best Practices Checklist

Before finalizing any prompt, verify it meets these criteria:

### Structure
- [ ] Uses XML-style tags for major sections
- [ ] Has clear phase separation (gathering info vs executing)
- [ ] Includes numbered steps within each phase
- [ ] Breaks complex operations into digestible chunks

### Content Quality
- [ ] **Specific enough** to guide behavior, **flexible enough** for variations
- [ ] **Minimal** - contains only necessary information
- [ ] **Context complete** - includes all environmental assumptions
- [ ] **Action-oriented** - uses imperative verbs ("Create", "Analyze", "Generate")

### Examples
- [ ] Includes at least 2 diverse examples
- [ ] Examples cover typical and edge cases
- [ ] Examples show concrete input/output

### Safety
- [ ] Identifies potentially destructive operations
- [ ] Includes verification steps
- [ ] Specifies error handling

### Naming
- [ ] Filename follows `[verb]-[noun].md` convention (e.g., `create-pr.md`)
- [ ] Placed in correct directory (`actions/`, `templates/`)

---

## Quality Guidelines

### DO:
1. **Start with purpose** - First thing should explain what this prompt does
2. **Be explicit about tools** - Name specific CLI commands, APIs, or tools
3. **Separate thinking from doing** - Distinguish analysis from action phases
4. **Provide escape hatches** - Tell the agent when to stop and ask for clarification
5. **Use consistent terminology** - Match language patterns from other prompts

### DO NOT:
1. **Over-specify** - Avoid rigid scripts that break with minor variations
2. **Assume context** - Always state environmental requirements explicitly
3. **Skip verification** - Every action should have a confirmation step
4. **Use vague language** - Replace "handle appropriately" with specific instructions
5. **Forget edge cases** - Consider what happens when things go wrong

---

## Good vs Bad Examples

### BAD: Vague and Unstructured
```markdown
# Make a PR

Create a pull request for the current changes. Make sure the title is good
and the description explains what changed. Use git commands.
```

**Problems:**
- No clear structure
- "Good" is subjective
- No context about prerequisites
- No examples or safety considerations

### GOOD: Clear and Comprehensive
```markdown
# Create Pull Request

<purpose>
Create a GitHub pull request with an informative title and detailed description
derived from commit history and conversation context.
</purpose>

<context>
Prerequisites:
- Git repository with commits not yet merged to main
- GitHub CLI (gh) installed and authenticated
- Remote repository configured
</context>

<instructions>

### Phase 1: Information Gathering
1. Run `git branch --show-current` to identify current branch
2. Run `git log origin/main..HEAD --oneline` to list commits
3. Review conversation history for context about changes

### Phase 2: Content Generation
1. Craft title: `[type]: Brief description` (max 72 chars)
2. Generate description with Summary, Changes, and Testing sections

### Phase 3: PR Creation
1. Push branch: `git push -u origin [branch]`
2. Execute: `gh pr create --title "[title]" --body "[description]"`
3. Report PR URL to user

</instructions>

<output>
- PR URL
- Title used
- Summary of included changes
</output>

<examples>

### Example 1: Feature Addition
**Context:** 3 commits adding a new login feature
**Title:** "feat: Add user login functionality"
**Description:** Summary, commit list, testing steps

### Example 2: Bug Fix
**Context:** Single commit fixing null pointer exception
**Title:** "fix: Handle null user in authentication check"
**Description:** Bug description, root cause, fix explanation

</examples>

<safety>
- Verify branch is not main/master before creating PR
- Confirm there are actual changes to include
- Do not force push or modify history
</safety>
```

---

## Adding a New Prompt

1. Copy `templates/action-template.md`
2. Fill in all sections following this guide
3. Add at least 2 examples
4. Run through the checklist above
5. Place in the correct directory with proper naming
