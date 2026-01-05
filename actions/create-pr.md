# Create Pull Request

<purpose>
Create a GitHub pull request with a summarized title and detailed description derived from both git commit history and conversation context.
</purpose>

<context>
Environmental Requirements:
- Git repository with a remote configured to GitHub
- Current branch has commits not yet merged to the base branch
- GitHub CLI (`gh`) installed and authenticated
- User has push access to the repository

Assumptions:
- Changes have been committed locally
- Base branch is `main` unless specified otherwise
- Conversation history contains context about why changes were made
</context>

<instructions>

### Phase 1: Information Gathering

1. **Verify branch status**
   ```bash
   git branch --show-current
   git status
   ```
   - Confirm NOT on main/master
   - Note any uncommitted changes (warn user if present)

2. **Identify base branch**
   ```bash
   git remote show origin | grep "HEAD branch"
   ```

3. **Gather commit information**
   ```bash
   git log origin/main..HEAD --pretty=format:"%h %s"
   git diff origin/main..HEAD --stat
   ```

4. **Review conversation context**
   - Scan conversation history for:
     - Original problem statement or feature request
     - Design decisions made during implementation
     - Testing approaches discussed
     - Any concerns or tradeoffs mentioned

### Phase 2: Content Generation

1. **Determine change type** from commits and context:
   | Type | Use When |
   |------|----------|
   | `feat` | New feature or functionality |
   | `fix` | Bug fix |
   | `docs` | Documentation only |
   | `refactor` | Code restructuring, no behavior change |
   | `test` | Adding or modifying tests |
   | `chore` | Maintenance, dependencies, config |

2. **Craft PR title** (max 72 characters):
   - Format: `[type]: [Concise description of primary change]`
   - Should answer: "What does this PR do?"
   - Examples:
     - `feat: Add user authentication with OAuth2`
     - `fix: Resolve race condition in cache invalidation`
     - `refactor: Extract payment processing into separate module`

3. **Generate PR description** using this structure:
   ```markdown
   ## Summary
   [2-3 sentences explaining WHAT changed and WHY. Combine insights from
   commits AND conversation context to tell the full story.]

   ## Changes
   [Bullet list of significant changes, grouped logically. Not just
   copy-pasted commit messages - synthesize for clarity.]

   - **[Area/Component]**: [Description of change]
   - **[Area/Component]**: [Description of change]

   ## Testing
   [How changes were tested. Include:]
   - Manual testing performed
   - Automated tests added/modified
   - Edge cases verified
   ```

4. **Add issue references** if applicable:
   - Use `Fixes #123` to auto-close issues
   - Use `Related to #123` for associated issues

### Phase 3: Create PR

1. **Push branch to remote**
   ```bash
   git push -u origin $(git branch --show-current)
   ```

2. **Create the pull request**
   ```bash
   gh pr create --title "[title]" --body "[description]"
   ```

3. **Report to user**
   - Provide the PR URL
   - Confirm title and base branch
   - Summarize what was included

</instructions>

<output>
Report to user upon completion:

```
Pull Request Created

URL: [PR URL]
Title: [PR Title]
Branch: [base] <- [head]
Commits: [count]

Changes included:
- [Brief bullet points]
```
</output>

<examples>

### Example 1: Feature Implementation

**Context:**
User asked to implement caching. Conversation included discussion about Redis vs
in-memory, decision to use Redis, and implementation of cache invalidation.

**Commits:**
```
a1b2c3d Add Redis connection configuration
d4e5f6g Implement cache service with TTL support
h7i8j9k Add cache invalidation on data updates
```

**Generated Title:**
```
feat: Add Redis caching layer with TTL and invalidation
```

**Generated Description:**
```markdown
## Summary
Implements a Redis-based caching layer to improve API response times. Uses
TTL-based expiration with explicit invalidation on data mutations to ensure
cache consistency. Redis was chosen over in-memory caching for persistence
across restarts.

## Changes
- **Configuration**: Added Redis connection settings with env variable support
- **Cache Service**: New CacheService class with get/set/delete and TTL
- **Data Layer**: Integrated cache invalidation into mutation methods

## Testing
- Manual testing with Redis running locally
- Verified cache invalidation on all CRUD operations
- Load tested with 1000 concurrent requests
```

---

### Example 2: Bug Fix

**Context:**
User reported crash when viewing settings without a profile picture. Discussion
revealed null pointer exception in avatar rendering.

**Commits:**
```
x1y2z3a Fix null avatar handling in UserSettings
b4c5d6e Add unit tests for null profile scenarios
```

**Generated Title:**
```
fix: Handle missing profile picture in user settings
```

**Generated Description:**
```markdown
## Summary
Fixes crash when users without profile pictures access settings page. Root
cause was unhandled null in avatar rendering component.

## Changes
- **UserSettings**: Added null check before rendering avatar
- **Tests**: Added 3 test cases for null profile scenarios

## Testing
- Manually verified with test account having no profile picture
- All new unit tests passing

Fixes #127
```

---

### Example 3: Documentation Update

**Context:**
User worked on README improvements. Conversation covered installation steps
and API documentation needs.

**Commits:**
```
p1q2r3s Update README with new installation steps
t4u5v6w Add API endpoint documentation
```

**Generated Title:**
```
docs: Update installation guide and add API documentation
```

**Generated Description:**
```markdown
## Summary
Comprehensive documentation update with revised installation instructions
and new API endpoint documentation.

## Changes
- **README**: Updated installation steps for v2.0, added troubleshooting
- **API Docs**: New endpoint documentation in docs/api.md

## Testing
- Verified all code examples are runnable
- Reviewed for accuracy
```

</examples>

<safety>

### Pre-flight Checks
- **STOP** if on main/master branch - PRs should come from feature branches
- **STOP** if no commits to include
- **WARN** if uncommitted changes exist - suggest committing first

### During Execution
- Never force push
- Never modify commit history (no rebase, amend)
- Preserve user intent - use their specified details over auto-generated

### Error Handling
- If `gh` not authenticated: Guide through `gh auth login`
- If push fails: Suggest pulling upstream changes first
- If PR creation fails: Suggest `gh pr create --web` fallback

### Rollback
If user wants to cancel after creation:
```bash
gh pr close [PR-NUMBER] --delete-branch
```

</safety>
