# Create Comprehensive Tests

<purpose>
Generate comprehensive unit and integration tests for a codebase, prioritizing edge cases from user pain points and maintaining minimal, DRY test code.
</purpose>

<context>
Environmental Requirements:
- Access to the target codebase
- Testing framework installed (Jest, Vitest, Pytest, etc.)
- Understanding of the app's user flows

Assumptions:
- User may specify scope (entire codebase, feature, or file)
- Conversation history contains context about what's been breaking
- Existing test infrastructure may or may not exist
</context>

<instructions>

### Phase 1: Analysis

1. **Identify testing framework and config**
   - Detect existing test setup (jest.config, vitest.config, pytest.ini, etc.)
   - Note existing test patterns and conventions
   - Identify global setup files if they exist

2. **Inventory testable code**
   - List all custom functions/methods/components
   - **Exclude**: Library code, third-party imports, framework internals
   - **Include only**: Code we wrote and maintain

3. **Gather pain point context**
   - Review conversation history for:
     - Bugs reported by user
     - Features that keep breaking
     - Edge cases mentioned
     - Error messages discussed
   - Prioritize tests for historically problematic areas

4. **Map user flows for integration tests**
   - Identify distinct e2e paths through the app
   - Focus on how users actually use the app
   - Note decision points where code paths diverge

5. **Audit existing test coverage**
   - Run coverage report if available
   - Identify gaps in unit test coverage
   - Identify missing integration test flows

### Phase 2: Test Infrastructure Setup

Before writing tests, optimize the test setup:

1. **Identify repeated setup patterns**
   - Mock configurations used in multiple files
   - Common test utilities (render helpers, API mocks)
   - Shared fixtures and test data

2. **Create/update global setup**
   ```
   // Example structure
   tests/
     setup/
       jest.setup.ts       # Runs before all tests
       testUtils.ts        # Shared render/query helpers
       mocks/
         api.ts            # API mock helpers
         storage.ts        # Storage mock helpers
     fixtures/
       users.ts            # Test data factories
       products.ts
   ```

3. **Configure automatic setup in test config**
   ```javascript
   // jest.config.js
   module.exports = {
     setupFilesAfterEnv: ['<rootDir>/tests/setup/jest.setup.ts'],
     // ...
   }
   ```

4. **Create test utilities**
   - If 3+ test files need the same setup → create a helper
   - If 5+ test files need the same mock → add to global setup

### Phase 3: Unit Test Generation

For each custom function/method/component:

1. **Determine if unit test is appropriate**

   | Test if... | Skip if... |
   |------------|------------|
   | Contains business logic | Just passes through to library |
   | Has conditional branches | Trivial wrapper with no logic |
   | Transforms data | Only tested via integration test AND is simple |
   | Can fail in multiple ways | Single-line utility |

2. **Design test cases**

   For each function, create tests for:
   - **Happy path**: Normal expected input → expected output
   - **Edge cases**: Boundary values, empty inputs, max values
   - **Error cases**: Invalid input, missing data, type mismatches
   - **Pain point cases**: Scenarios from conversation that broke before

3. **Write minimal, focused tests**
   ```javascript
   // Each test: ONE assertion, ONE concept
   describe('calculateDiscount', () => {
     it('applies percentage to price', () => {
       expect(calculateDiscount(100, 0.1)).toBe(10);
     });

     it('returns 0 for zero price', () => {
       expect(calculateDiscount(0, 0.1)).toBe(0);
     });

     it('handles missing rate with default', () => {
       expect(calculateDiscount(100)).toBe(10); // default 10%
     });

     // Edge case from user bug report
     it('rounds to 2 decimal places for currency', () => {
       expect(calculateDiscount(33.33, 0.1)).toBe(3.33);
     });
   });
   ```

4. **Use shared setup, not copy-paste**
   ```javascript
   // BAD: Repeated in every test file
   beforeEach(() => {
     jest.mock('axios');
     localStorage.clear();
     jest.useFakeTimers();
   });

   // GOOD: Import from shared setup
   import { setupApiMocks, setupTimers } from '../setup/testUtils';

   beforeEach(() => {
     setupApiMocks();
     setupTimers();
   });
   ```

### Phase 4: Integration Test Generation

1. **Identify unique user flows**

   Map the distinct paths, not variations:
   ```
   Flow: User Login
   - Navigate to login
   - Enter credentials
   - Submit
   - Verify redirect to dashboard

   Flow: User Login (Failure)
   - Navigate to login
   - Enter invalid credentials
   - Submit
   - Verify error message shown
   ```

   **Do NOT create separate integration tests for:**
   - Every possible validation error (unit test those)
   - Minor UI variations (unit test those)
   - Different data values (parameterize or unit test)

2. **Write short, single-flow tests**
   ```javascript
   // GOOD: One flow, clear steps
   test('user can complete checkout', async () => {
     await goToProduct('test-product');
     await addToCart();
     await goToCheckout();
     await fillShippingInfo(testAddress);
     await submitOrder();

     expect(await getConfirmationMessage()).toContain('Order confirmed');
   });

   // BAD: Multiple flows in one test
   test('checkout flow', async () => {
     // Tests adding to cart
     // AND removing from cart
     // AND checkout
     // AND order history
     // Way too much!
   });
   ```

3. **Focus on user-facing decision points**

   Integration test WHERE:
   - User flow changes based on state (logged in vs out)
   - Different code paths produce different UI
   - External services affect the flow
   - Complex interactions between components

4. **Keep integration tests independent**
   - Each test sets up its own state
   - No test depends on another test running first
   - Tests can run in any order

### Phase 5: Coverage Optimization

1. **Run coverage report**
   ```bash
   npm test -- --coverage
   ```

2. **Analyze uncovered lines**

   For each uncovered block, decide:

   | Situation | Action |
   |-----------|--------|
   | Business logic not tested | Add unit test |
   | Error handling not tested | Add unit test for error case |
   | Dead code never executed | Remove the code (see clean-up action) |
   | Library wrapper code | Skip - covered by library's tests |
   | Already integration tested | Skip if simple, test if complex |

3. **Target high coverage within reason**
   - Aim for 80%+ on business logic
   - Don't chase 100% on trivial code
   - Focus coverage on code that has broken before

### Phase 6: Verification

1. **Run all tests**
   ```bash
   npm test
   ```

2. **Verify coverage improved**
   ```bash
   npm test -- --coverage
   ```

3. **Check test independence**
   - Run tests in random order if framework supports
   - Ensure no test pollution

</instructions>

<output>
After completion, provide:

```
## Tests Created

### Test Infrastructure
- [Setup files created/modified]
- [Helpers added]
- [Config changes]

### Unit Tests Added
| File | Tests | Edge Cases |
|------|-------|------------|
| [file] | [count] | [notable cases] |

### Integration Tests Added
| Flow | File |
|------|------|
| [user flow] | [test file] |

### Coverage
- Before: [X%]
- After: [Y%]
- Key gaps remaining: [if any]

### Pain Points Addressed
- [Bug/issue from conversation] → [Test that covers it]
```
</output>

<axioms>

## 1. Test Only What We Write

Unit tests cover OUR code, not libraries.

```javascript
// BAD: Testing axios behavior
test('axios returns data', async () => {
  const response = await axios.get('/api');
  expect(response.data).toBeDefined(); // Testing axios, not our code
});

// GOOD: Testing our function that uses axios
test('fetchUser returns formatted user', async () => {
  axios.get.mockResolvedValue({ data: { id: 1, name: 'Test' } });

  const user = await fetchUser(1);

  expect(user).toEqual({ id: 1, displayName: 'Test' }); // Testing OUR formatting
});
```

**Skip testing:**
- Library methods (they have their own tests)
- Framework behavior (React's useState, Express's routing)
- Third-party component internals

## 2. Edge Cases From Pain Points

Use conversation context to prioritize edge cases.

```javascript
// User reported: "App crashes when user has no profile picture"
// → Create specific test for this

test('UserCard handles missing avatar', () => {
  const userWithoutAvatar = { id: 1, name: 'Test', avatar: null };

  render(<UserCard user={userWithoutAvatar} />);

  expect(screen.getByRole('img')).toHaveAttribute('src', '/default-avatar.png');
});
```

**Prioritize edge cases for:**
- Bugs reported in conversation
- Features that required multiple fixes
- Areas user expressed concern about

## 3. Commonalize Test Setup

DRY applies to tests. No copy-paste setup.

```javascript
// BAD: Same 10 lines in every test file
beforeEach(() => {
  jest.clearAllMocks();
  localStorage.clear();
  mockRouter.push.mockClear();
  jest.useFakeTimers();
  mockApi.reset();
  // ... 5 more lines
});

// GOOD: Shared helper
// tests/setup/jest.setup.ts
beforeEach(() => {
  jest.clearAllMocks();
  localStorage.clear();
  // Common setup for ALL tests
});

// tests/setup/testUtils.ts
export function setupAuthenticatedUser(user = defaultUser) {
  localStorage.setItem('token', 'test-token');
  mockApi.setUser(user);
}

// In test file - clean and minimal
import { setupAuthenticatedUser } from '../setup/testUtils';

beforeEach(() => {
  setupAuthenticatedUser();
});
```

**Rule of thumb:**
- 3+ files need same setup → create helper function
- 5+ files need same mock → add to global jest.setup
- Same test data in multiple files → create fixture factory

## 4. Integration Tests = Unique Flows Only

One integration test per distinct user journey.

```javascript
// GOOD: Distinct flows get their own tests
test('guest user can browse products', async () => { /* ... */ });
test('guest user can add to cart', async () => { /* ... */ });
test('logged-in user can checkout', async () => { /* ... */ });
test('logged-in user can view order history', async () => { /* ... */ });

// BAD: Testing edge case variants in integration
test('checkout with invalid zip code', async () => { /* ... */ });
test('checkout with invalid phone', async () => { /* ... */ });
test('checkout with invalid email', async () => { /* ... */ });
// These should be UNIT tests on the validation function!
```

**Integration test when:**
- Different user states (logged in/out, admin/user)
- Different major paths (success/failure flows)
- Multi-component interactions

**Unit test when:**
- Input validation variants
- Data transformation edge cases
- Individual component states

## 5. Short, Single-Purpose Integration Tests

Each integration test = one user story.

```javascript
// GOOD: Single flow, ~10 lines
test('user can reset password', async () => {
  await goToLogin();
  await clickForgotPassword();
  await enterEmail('test@example.com');
  await submitResetRequest();

  expect(await getSuccessMessage()).toContain('Check your email');
});

// BAD: Multiple flows, 50+ lines
test('authentication flows', async () => {
  // Login flow
  await goToLogin();
  await login('user', 'pass');
  expect(/* ... */);

  // Logout flow
  await logout();
  expect(/* ... */);

  // Reset password flow
  await goToLogin();
  await clickForgotPassword();
  // ... 20 more lines
});
```

**Guidelines:**
- Max ~15 actions per integration test
- If test needs comments to explain sections, split it
- Test name should fully describe what's tested

## 6. Coverage Within Reason

High coverage on logic, don't chase 100%.

```javascript
// WORTH TESTING: Business logic
function calculateShipping(weight, distance, expedited) {
  const baseRate = weight * 0.5;
  const distanceRate = distance * 0.1;
  const expeditedMultiplier = expedited ? 1.5 : 1;
  return (baseRate + distanceRate) * expeditedMultiplier;
}
// → Test all branches, edge cases, rounding

// NOT WORTH UNIT TESTING: Pass-through wrapper
function getShippingLabel(orderId) {
  return shippingService.generateLabel(orderId);
}
// → Covered by integration test, no logic to unit test

// NOT WORTH TESTING: Trivial component
function Spacer({ size = 'md' }) {
  return <div className={`spacer-${size}`} />;
}
// → No logic, just CSS class
```

**Coverage priorities:**
1. Functions with conditional logic
2. Data transformation functions
3. Error handling paths
4. Code that has broken before
5. Public API functions

**Skip coverage for:**
- Simple getters/setters
- Library wrappers with no logic
- Config/constant files

</axioms>

<examples>

### Example 1: Unit Tests for Utility Function

**Target function:**
```javascript
// src/utils/price.ts
export function formatPrice(cents, currency = 'USD') {
  if (typeof cents !== 'number' || isNaN(cents)) {
    throw new Error('Invalid price');
  }
  const dollars = cents / 100;
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency,
  }).format(dollars);
}
```

**Pain points from conversation:**
- "Price shows NaN sometimes"
- "Negative prices displayed weird"

**Generated tests:**
```javascript
// src/utils/price.test.ts
import { formatPrice } from './price';

describe('formatPrice', () => {
  // Happy path
  it('formats cents to USD by default', () => {
    expect(formatPrice(1999)).toBe('$19.99');
  });

  it('formats with specified currency', () => {
    expect(formatPrice(1999, 'EUR')).toBe('€19.99');
  });

  // Edge cases
  it('handles zero', () => {
    expect(formatPrice(0)).toBe('$0.00');
  });

  it('handles large amounts', () => {
    expect(formatPrice(99999999)).toBe('$999,999.99');
  });

  // Pain point: NaN issue
  it('throws for NaN input', () => {
    expect(() => formatPrice(NaN)).toThrow('Invalid price');
  });

  it('throws for non-number input', () => {
    expect(() => formatPrice('19.99')).toThrow('Invalid price');
  });

  // Pain point: Negative prices
  it('formats negative prices with minus sign', () => {
    expect(formatPrice(-500)).toBe('-$5.00');
  });
});
```

---

### Example 2: Commonalized Test Setup

**Before (repeated in 8 files):**
```javascript
// Every test file had this:
import { render } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from 'react-query';
import { AuthProvider } from '../context/AuthContext';
import { ThemeProvider } from '../context/ThemeContext';

const queryClient = new QueryClient({
  defaultOptions: { queries: { retry: false } },
});

function renderWithProviders(ui) {
  return render(
    <QueryClientProvider client={queryClient}>
      <AuthProvider>
        <ThemeProvider>{ui}</ThemeProvider>
      </AuthProvider>
    </QueryClientProvider>
  );
}
```

**After (centralized):**
```javascript
// tests/setup/testUtils.tsx
import { render } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from 'react-query';
import { AuthProvider } from '../../src/context/AuthContext';
import { ThemeProvider } from '../../src/context/ThemeContext';

export function createTestQueryClient() {
  return new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });
}

export function renderWithProviders(ui, { user = null } = {}) {
  const queryClient = createTestQueryClient();

  return {
    ...render(
      <QueryClientProvider client={queryClient}>
        <AuthProvider initialUser={user}>
          <ThemeProvider>{ui}</ThemeProvider>
        </AuthProvider>
      </QueryClientProvider>
    ),
    queryClient,
  };
}

// In test files - just import and use
import { renderWithProviders } from '../setup/testUtils';

test('Dashboard shows user name', () => {
  renderWithProviders(<Dashboard />, { user: { name: 'Test' } });
  // ...
});
```

---

### Example 3: Integration Tests - Right Granularity

**User flows identified:**
1. Browse products as guest
2. Add to cart as guest
3. Sign up
4. Login
5. Checkout (logged in)
6. View order history

**Generated integration tests:**
```javascript
// tests/integration/checkout.test.ts
import { test, expect } from '@playwright/test';
import { loginAs, seedProduct } from '../setup/integrationHelpers';

test.describe('Checkout Flow', () => {
  test('logged-in user can complete checkout', async ({ page }) => {
    await seedProduct({ id: 'test-product', price: 1999 });
    await loginAs(page, 'testuser@example.com');

    await page.goto('/products/test-product');
    await page.click('[data-testid="add-to-cart"]');
    await page.click('[data-testid="go-to-checkout"]');
    await page.fill('[name="address"]', '123 Test St');
    await page.fill('[name="card"]', '4111111111111111');
    await page.click('[data-testid="place-order"]');

    await expect(page.locator('.confirmation')).toContainText('Order confirmed');
  });

  test('checkout fails gracefully with invalid card', async ({ page }) => {
    await seedProduct({ id: 'test-product', price: 1999 });
    await loginAs(page, 'testuser@example.com');

    await page.goto('/products/test-product');
    await page.click('[data-testid="add-to-cart"]');
    await page.click('[data-testid="go-to-checkout"]');
    await page.fill('[name="address"]', '123 Test St');
    await page.fill('[name="card"]', '0000000000000000');
    await page.click('[data-testid="place-order"]');

    await expect(page.locator('.error')).toContainText('Invalid card');
  });
});

// NOTE: We do NOT create separate integration tests for:
// - Each validation error (unit test the validation function)
// - Different product types (same flow)
// - Different addresses (same flow)
```

---

### Example 4: Coverage Decision Making

**Coverage report shows uncovered:**
```
src/utils/api.ts:          45% (lines 23-30, 45-50 uncovered)
src/components/Button.tsx: 60% (hover state uncovered)
src/hooks/useAuth.ts:      80% (error handling uncovered)
src/config/constants.ts:   0%  (no tests)
```

**Decisions:**
```
src/utils/api.ts - Lines 23-30 (error handling)
→ ADD UNIT TESTS - Error handling is critical business logic

src/utils/api.ts - Lines 45-50 (retry logic)
→ ADD UNIT TESTS - Complex logic that could break

src/components/Button.tsx - Hover state
→ SKIP - Visual state, covered by visual regression or manual QA

src/hooks/useAuth.ts - Error handling
→ ADD UNIT TESTS - Auth errors affect user experience

src/config/constants.ts
→ SKIP - No logic, just values
```

</examples>

<safety>

### Before Creating Tests:
- Verify test framework is properly configured
- Check for existing test patterns to match
- Don't overwrite existing tests without reviewing them

### When Modifying Test Setup:
- Ensure changes don't break existing tests
- Run full test suite after modifying shared setup
- Document what shared utilities do

### Test Independence:
- Never create tests that depend on other tests running first
- Each test should set up and tear down its own state
- Use beforeEach/afterEach for cleanup

### Coverage Targets:
- Don't sacrifice test quality for coverage numbers
- Skip coverage for genuinely untestable code
- Document why certain code is excluded from coverage

</safety>
