# Clean Up Codebase

<purpose>
Organize and clean up a codebase (or specified portion) to maximize readability and editability for both humans and AI agents.
</purpose>

<context>
Environmental Requirements:
- Access to the target codebase
- Ability to read, move, rename, and edit files
- Understanding of the language/framework conventions in use

Assumptions:
- User may specify a scope (entire codebase, folder, or feature)
- If no scope specified, analyze entire codebase
- User approval required before destructive changes (deletions, major refactors)
</context>

<instructions>

### Phase 1: Analysis

1. **Identify scope**
   - If user specified a path/feature, focus there
   - Otherwise, analyze the entire codebase

2. **Detect language and framework**
   - Identify primary language(s) and frameworks
   - Note framework-specific best practices (React, Next.js, Express, etc.)

3. **Audit against axioms**
   Run through each axiom and note violations:

   | Axiom | What to Look For |
   |-------|------------------|
   | Isolation | Mixed concerns, impure functions, components doing too much |
   | Scalability | Hardcoded values, magic numbers, inflexible APIs |
   | Use Libraries | Custom implementations of common utilities |
   | Documentation | Missing docs, orphaned docs, no cross-linking |
   | Unused Code | Dead code, unreferenced files, stale feature flags |
   | Naming | Names that don't match behavior, vague names |
   | Folder Structure | Code organized by type instead of feature |
   | Duplication | Similar logic in multiple places |
   | Comments | Missing, excessive, or outdated comments |

4. **Compile findings into a report**
   - Group by severity (critical, moderate, minor)
   - Estimate scope of changes needed

### Phase 2: Proposal

Present findings to user before making changes:

```
## Clean-Up Report

### Critical Issues
[Issues that significantly harm maintainability]

### Moderate Issues
[Issues worth addressing]

### Minor Issues
[Nice-to-haves]

### Proposed Changes
1. [Change description] - [Files affected]
2. [Change description] - [Files affected]
...

Proceed with changes? [Specify which items to address]
```

**Wait for user approval before proceeding.**

### Phase 3: Execution

Apply changes in this order (least to most disruptive):

1. **Comments and Documentation**
   - Add missing component/function descriptions
   - Remove outdated comments
   - Create/update docs with cross-links

2. **Naming**
   - Rename functions/components to match actual behavior
   - Update all references

3. **Isolation Refactors**
   - Extract mixed concerns into separate units
   - For React: Extract complex logic into custom hooks
   - Ensure functions are pure OR strictly side-effects, not both

4. **Duplication Removal**
   - Identify common patterns
   - Extract shared utilities
   - Replace duplicates with shared implementation

5. **Library Substitution**
   - Identify custom code that libraries handle better
   - **Ask user before each substitution**
   - Replace with well-maintained packages

6. **Folder Restructuring**
   - Reorganize to feature-based structure
   - Co-locate related files (component + styles + tests + utils)

7. **Unused Code Removal**
   - **Ask user before each deletion**
   - Remove only after confirming zero references
   - Keep code behind active feature flags

8. **Hardcode Elimination**
   - Extract magic numbers/strings to constants or config
   - Make functions extensible

### Phase 4: Verification

1. **Run tests** (if available)
2. **Verify application still works**
3. **Document all changes made**

</instructions>

<output>
After completion, provide:

```
## Clean-Up Complete

### Changes Made
- [Category]: [What was done]
- [Category]: [What was done]

### Files Modified
- [file path]: [brief description]

### Files Deleted
- [file path]: [reason]

### Files Created
- [file path]: [purpose]

### New Documentation
- [doc path]: Links to [related docs]

### Recommendations
[Any issues deferred or requiring future attention]
```
</output>

<axioms>

## 1. Isolation
Each file/function should be either:
- **Pure**: Deterministic with defined input → defined output, no side effects
- **Side-effect only**: Clearly marked, handles I/O, state mutations, etc.

Never mix the two. Code should read like a book.

**React specific:**
- Components render UI only
- Complex state/logic lives in custom hooks
- Side effects isolated in useEffect or dedicated hooks

```javascript
// BAD: Mixed concerns
function UserCard({ userId }) {
  const [user, setUser] = useState(null);
  useEffect(() => { fetch(`/api/users/${userId}`).then(r => r.json()).then(setUser) }, [userId]);
  const fullName = user ? `${user.first} ${user.last}` : '';
  return <div className="card">{fullName}</div>;
}

// GOOD: Isolated
function useUser(userId) {
  const [user, setUser] = useState(null);
  useEffect(() => { fetch(`/api/users/${userId}`).then(r => r.json()).then(setUser) }, [userId]);
  return user;
}

function getFullName(user) {
  return user ? `${user.first} ${user.last}` : '';
}

function UserCard({ userId }) {
  const user = useUser(userId);
  return <div className="card">{getFullName(user)}</div>;
}
```

## 2. Scalability
No hardcoded values unless user explicitly requests. Functions should extend naturally.

```javascript
// BAD: Hardcoded
function getDiscount(price) {
  return price * 0.1; // What is 0.1? Can't change without editing
}

// GOOD: Extensible
function getDiscount(price, rate = 0.1) {
  return price * rate;
}
```

## 3. Use Existing Libraries
If a well-maintained library does what you need, USE IT.

**Before writing custom code, check for:**
- date handling → date-fns, dayjs
- HTTP requests → axios, ky
- validation → zod, yup
- state management → zustand, jotai
- utilities → lodash-es, ramda

**Always ask user before substituting.** Explain the tradeoff:
- Maintenance burden removed
- Potential bundle size impact
- Community support vs custom control

## 4. Comprehensive Documentation
Every feature needs docs. Docs must cross-link.

```markdown
# Authentication

Handles user login, logout, and session management.

## Related
- [User Management](./users.md)
- [API Routes](./api.md#auth-endpoints)
- [Security](./security.md)

## Components
- `LoginForm` - [source](../src/features/auth/LoginForm.tsx)
- `useAuth` - [source](../src/features/auth/useAuth.ts)
```

## 5. Remove Unused Code
Dead code adds confusion. But be cautious:

**DELETE if:**
- Zero imports/references anywhere
- Not behind an active feature flag
- User confirms it's obsolete

**KEEP if:**
- Behind a feature flag (even disabled)
- Referenced in tests
- User is uncertain

**Always ask before deleting.**

## 6. Accurate Naming
Names must reflect current behavior, not original intent.

```javascript
// BAD: Name lies about what it does
function validateEmail(input) {
  return input.trim().toLowerCase(); // This doesn't validate anything!
}

// GOOD: Name matches behavior
function normalizeEmail(input) {
  return input.trim().toLowerCase();
}
```

## 7. Feature-Oriented Folder Structure
Organize by feature, then by type. Co-locate related files.

```
// BAD: Organized by type
src/
  components/
    UserCard.tsx
    ProductCard.tsx
  hooks/
    useUser.ts
    useProduct.ts
  styles/
    UserCard.css
    ProductCard.css
  tests/
    UserCard.test.tsx
    ProductCard.test.tsx

// GOOD: Organized by feature
src/
  features/
    user/
      UserCard.tsx
      UserCard.test.tsx
      UserCard.css
      useUser.ts
      index.ts
    product/
      ProductCard.tsx
      ProductCard.test.tsx
      ProductCard.css
      useProduct.ts
      index.ts
  shared/
    components/
    hooks/
    utils/
```

## 8. No Duplicate Implementations
DRY - but with judgment. Don't abstract one-liners.

**DO abstract:**
- Multi-step processes used in 2+ places
- Business logic that must stay consistent
- Complex calculations

**DON'T abstract:**
- Simple one-liners
- Things that happen to look similar but serve different purposes

## 9. Clear, Concise Comments
Comments explain WHAT and WHY, not HOW (code shows how).

```javascript
// BAD: Explains the obvious
// Loop through users
for (const user of users) {

// BAD: Too verbose
// This function takes a user object and extracts the email property
// from it, then returns that email as a lowercase string for
// consistency across the application
function getEmail(user) {

// GOOD: Explains why
// Lowercase for case-insensitive comparison in auth flow
function normalizeEmail(user) {
  return user.email.toLowerCase();
}
```

**Every primary function/component gets ONE comment explaining its purpose.**

</axioms>

<examples>

### Example 1: React Component Cleanup

**Before:**
```
src/
  components/
    Dashboard.tsx (500 lines, fetches data, manages state, renders everything)
```

**Analysis:**
- Isolation: Component mixes data fetching, state, and rendering
- Folder structure: Not feature-organized
- Duplication: Date formatting logic repeated 3 times

**After:**
```
src/
  features/
    dashboard/
      Dashboard.tsx (50 lines, renders only)
      Dashboard.test.tsx
      useDashboardData.ts (data fetching)
      dashboardUtils.ts (formatters)
      index.ts
  shared/
    utils/
      dateFormat.ts (extracted common date logic)
```

---

### Example 2: Unused Code Discovery

**Finding:**
```
src/utils/legacyAuth.ts - 0 imports found
src/components/OldHeader.tsx - 0 imports found
src/helpers/deprecated.ts - Only imported in tests
```

**Action:**
```
User prompt: "Found potentially unused files:
- legacyAuth.ts (0 references)
- OldHeader.tsx (0 references)
- deprecated.ts (only in tests)

Delete these? [y/n/specify]"

User: "Delete first two, keep deprecated.ts"

Result: Deleted legacyAuth.ts and OldHeader.tsx
```

---

### Example 3: Library Substitution

**Finding:**
Custom date formatting function (47 lines) that replicates date-fns functionality.

**Action:**
```
User prompt: "Found custom date formatting in src/utils/dates.ts.
This can be replaced with date-fns (2KB gzipped, widely used).

Benefits:
- Removes 47 lines of custom code to maintain
- Battle-tested edge case handling
- Consistent API

Replace with date-fns? [y/n]"

User: "y"

Result:
- Installed date-fns
- Replaced custom implementation
- Updated 12 import statements
```

</examples>

<safety>

### User Approval Required For:
- **Any file deletion** - Always ask first, show references found
- **Library substitutions** - Explain tradeoffs, let user decide
- **Major folder restructuring** - Show proposed structure first
- **Removing code behind feature flags** - Even if flag is disabled

### Never Do Without Asking:
- Delete files with any references (even in comments)
- Remove environment variables or config
- Change public API signatures
- Modify database schemas or migrations

### Rollback Plan:
- Ensure all changes are committed incrementally
- User can `git revert` any change
- Document what was changed and why

### When In Doubt:
- Ask the user
- Err on the side of keeping code
- Suggest rather than execute

</safety>
