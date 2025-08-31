# Testing Strategy

## Overview

The Office Tracker project maintains comprehensive test coverage through multiple testing layers, achieving 100% pass rate across 420+ tests.

## Testing Philosophy

### Core Principles
- **Test-Driven Development (TDD)**: Write tests before implementation
- **Comprehensive Coverage**: Every feature must have tests
- **Fast Feedback**: Tests run in parallel for quick results
- **Real Environment**: No mocks for external services
- **Debugging Focus**: Verbose output for troubleshooting

## Testing Layers

### 1. End-to-End Testing (E2E)
**Framework**: Playwright
**Tests**: 420+ tests across 6 parallel suites
**Coverage**: Complete user workflows

```bash
# Run all E2E tests
npm run test:e2e

# Run specific suite
npm run test:e2e -- auth.spec.ts

# Debug mode with UI
npm run test:e2e -- --debug
```

### 2. Integration Testing
**Framework**: Jest + Supertest
**Focus**: API endpoints and database operations

```bash
# Run integration tests
npm run test:integration
```

### 3. Unit Testing
**Framework**: Jest + React Testing Library
**Focus**: Components and utility functions

```bash
# Run unit tests
npm run test:unit

# Watch mode
npm run test:unit -- --watch
```

## E2E Test Organization

Tests are organized by feature area with parallel execution:

```
__tests__/e2e/
├── auth.spec.ts          # Authentication flows
├── booking.spec.ts       # Booking management
├── desk.spec.ts          # Desk operations
├── analytics.spec.ts     # Analytics dashboard
├── admin.spec.ts         # Admin functions
└── realtime.spec.ts      # SSE and real-time
```

### Parallel Execution Strategy

```typescript
// playwright.config.ts
export default defineConfig({
  workers: 6,  // Run 6 test suites in parallel
  projects: [
    { name: 'auth', testMatch: '**/auth.spec.ts' },
    { name: 'booking', testMatch: '**/booking.spec.ts' },
    { name: 'desk', testMatch: '**/desk.spec.ts' },
    { name: 'analytics', testMatch: '**/analytics.spec.ts' },
    { name: 'admin', testMatch: '**/admin.spec.ts' },
    { name: 'realtime', testMatch: '**/realtime.spec.ts' }
  ]
});
```

## Test Patterns

### Page Object Model
```typescript
// pages/LoginPage.ts
export class LoginPage {
  constructor(private page: Page) {}
  
  async login(email: string, password: string) {
    await this.page.fill('[data-testid="email"]', email);
    await this.page.fill('[data-testid="password"]', password);
    await this.page.click('[data-testid="submit"]');
  }
  
  async assertLoginSuccess() {
    await expect(this.page).toHaveURL('/dashboard');
  }
}
```

### Test Fixtures
```typescript
// fixtures/test-data.ts
export const testUsers = {
  admin: {
    email: 'admin@test.com',
    password: 'password',
    role: 'ADMIN'
  },
  user: {
    email: 'user@test.com',
    password: 'password',
    role: 'USER'
  }
};
```

### Custom Matchers
```typescript
// matchers/booking-matchers.ts
expect.extend({
  toHaveValidBooking(received) {
    const pass = 
      received.id &&
      received.date &&
      received.deskId &&
      received.userId;
    
    return {
      pass,
      message: () => `Expected valid booking structure`
    };
  }
});
```

## Test Data Management

### Database Seeding
```typescript
// __tests__/e2e/test-seed.ts
async function seedTestData() {
  // Clear existing data
  await prisma.booking.deleteMany();
  await prisma.user.deleteMany();
  
  // Create test users
  await createTestUsers();
  
  // Create test desks
  await createTestDesks();
  
  // Create sample bookings
  await createSampleBookings();
}
```

### Test Isolation
```typescript
// Each test runs in isolation
test.beforeEach(async ({ page }) => {
  // Reset database state
  await resetDatabase();
  
  // Clear cookies/storage
  await page.context().clearCookies();
});
```

## Coverage Requirements

### Minimum Coverage Targets
- **Overall**: 80%
- **Critical Paths**: 100%
- **API Endpoints**: 90%
- **UI Components**: 75%
- **Utilities**: 100%

### Coverage Reports
```bash
# Generate coverage report
npm run test:coverage

# View HTML report
open coverage/index.html
```

## Test Categories

### 1. Authentication Tests
- Login/logout flows
- Session management
- Role-based access
- Token validation
- Password reset

### 2. Booking Tests
- Create/edit/cancel bookings
- Conflict detection
- Availability checking
- Recurring bookings
- Notification triggers

### 3. Desk Management Tests
- Desk CRUD operations
- Equipment filtering
- Location assignment
- Availability status
- Maintenance mode

### 4. Analytics Tests
- Dashboard metrics
- Report generation
- Data accuracy
- Real-time updates
- Export functionality

### 5. Admin Tests
- User management
- System configuration
- Bulk operations
- Audit logging
- Permission validation

### 6. Real-time Tests
- SSE connections
- Event delivery
- Reconnection logic
- Message ordering
- Connection limits

## Performance Testing

### Load Testing
```typescript
// __tests__/performance/load-test.ts
test('handles 100 concurrent bookings', async () => {
  const promises = Array(100).fill(null).map(() => 
    createBooking(randomDesk(), randomUser())
  );
  
  const results = await Promise.all(promises);
  expect(results.filter(r => r.success)).toHaveLength(100);
});
```

### Response Time Testing
```typescript
test('API responds within 200ms', async () => {
  const start = Date.now();
  await fetch('/api/desks');
  const duration = Date.now() - start;
  
  expect(duration).toBeLessThan(200);
});
```

## Security Testing

### SQL Injection Prevention
```typescript
test('prevents SQL injection', async () => {
  const maliciousInput = "'; DROP TABLE users; --";
  const response = await api.post('/api/bookings', {
    deskId: maliciousInput
  });
  
  expect(response.status).toBe(400);
  expect(await prisma.user.count()).toBeGreaterThan(0);
});
```

### XSS Prevention
```typescript
test('sanitizes user input', async () => {
  const xssPayload = '<script>alert("XSS")</script>';
  await page.fill('[data-testid="notes"]', xssPayload);
  
  const displayed = await page.textContent('.notes');
  expect(displayed).not.toContain('<script>');
});
```

## Mobile Testing

### Device Emulation
```typescript
// playwright.config.ts
projects: [
  {
    name: 'Mobile Chrome',
    use: { ...devices['Pixel 5'] }
  },
  {
    name: 'Mobile Safari',
    use: { ...devices['iPhone 12'] }
  }
]
```

### Responsive Testing
```typescript
test('responsive on mobile', async ({ page }) => {
  await page.setViewportSize({ width: 375, height: 667 });
  await page.goto('/dashboard');
  
  // Check mobile menu
  await expect(page.locator('.mobile-menu')).toBeVisible();
  
  // Check responsive layout
  await expect(page.locator('.desk-grid')).toHaveCSS(
    'grid-template-columns', '1fr'
  );
});
```

## Accessibility Testing

### ARIA Compliance
```typescript
test('meets WCAG standards', async ({ page }) => {
  const violations = await checkA11y(page);
  expect(violations).toHaveLength(0);
});
```

### Keyboard Navigation
```typescript
test('keyboard accessible', async ({ page }) => {
  await page.keyboard.press('Tab');
  await expect(page.locator(':focus')).toHaveAttribute(
    'data-testid', 'first-interactive'
  );
});
```

## CI/CD Integration

### GitHub Actions Workflow
```yaml
name: Test Suite

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        shard: [1, 2, 3, 4, 5, 6]
    
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm run test:e2e -- --shard=${{ matrix.shard }}/6
      - uses: actions/upload-artifact@v3
        if: failure()
        with:
          name: test-results-${{ matrix.shard }}
          path: test-results/
```

## Test Debugging

### Debug Mode
```bash
# Run with headed browser
npm run test:e2e -- --headed

# Pause on failure
npm run test:e2e -- --debug

# Generate trace
npm run test:e2e -- --trace on
```

### Trace Viewer
```bash
# View test traces
npx playwright show-trace trace.zip
```

### Screenshot on Failure
```typescript
test.afterEach(async ({ page }, testInfo) => {
  if (testInfo.status !== 'passed') {
    await page.screenshot({
      path: `screenshots/${testInfo.title}.png`
    });
  }
});
```

## Test Reporting

### HTML Report
```bash
# Generate HTML report
npx playwright show-report
```

### Custom Reporters
```typescript
// reporters/slack-reporter.ts
class SlackReporter implements Reporter {
  onEnd(result: FullResult) {
    const summary = {
      passed: result.passed,
      failed: result.failed,
      duration: result.duration
    };
    
    sendToSlack(summary);
  }
}
```

## Best Practices

### Do's
- ✅ Write tests before implementation
- ✅ Use descriptive test names
- ✅ Keep tests independent
- ✅ Test edge cases
- ✅ Use data-testid attributes
- ✅ Clean up after tests
- ✅ Run tests in parallel
- ✅ Use Page Object Model

### Don'ts
- ❌ Use arbitrary waits
- ❌ Test implementation details
- ❌ Share state between tests
- ❌ Mock external services
- ❌ Ignore flaky tests
- ❌ Skip error scenarios

## Test Maintenance

### Regular Tasks
- Review and update test data weekly
- Refactor duplicate test code
- Update selectors when UI changes
- Monitor test execution time
- Address flaky tests immediately

### Test Review Checklist
- [ ] Tests are readable and clear
- [ ] Edge cases are covered
- [ ] Error paths are tested
- [ ] Tests run in isolation
- [ ] No hardcoded values
- [ ] Proper assertions used
- [ ] Clean up performed

---
*Part of the Office Tracker Development Documentation*