# Contributing Guide

Comprehensive guide for contributing to the Office Tracker project, covering development workflow, code standards, testing requirements, and collaboration processes.

## Getting Started as a Contributor

### Prerequisites

Before contributing, ensure you have:
- **Technical Setup**: Followed the [Getting Started Guide](Getting-Started.md)
- **Understanding**: Read the [SPARC Workflow Guide](SPARC-Workflow.md)  
- **Code Knowledge**: Reviewed [Code Standards](Code-Standards.md)
- **Project Context**: Familiar with the Office Tracker application

### Access Requirements

1. **GitHub Access**: Repository access with appropriate permissions
2. **Development Environment**: Local setup working and tested
3. **Testing Environment**: Able to run full test suite
4. **Communication**: Access to team communication channels

## Contribution Workflow

### 1. Finding Work

#### Using Project Management System

```bash
# See available work
/pm:status                    # Overall project status
/pm:next                     # Next priority issue
/pm:search [keyword]         # Search for specific issues

# Browse specific epics
ls .claude/epics/           # See all available epics
cat .claude/epics/[epic-name]/epic.md  # Review epic details
```

#### GitHub Issues

- **Good First Issues**: Look for `good-first-issue` label
- **Help Wanted**: Issues labeled `help-wanted`
- **Epic Issues**: Major features broken into tasks
- **Bug Reports**: Issues labeled `bug` or `critical`

#### Self-Directed Work

- **Technical Debt**: Identify and address code quality issues
- **Documentation**: Improve project documentation
- **Testing**: Increase test coverage
- **Performance**: Optimize slow operations

### 2. Work Assignment

#### Claiming Work

```bash
# Start work on GitHub issue
/pm:issue-start [issue-number]

# This automatically:
# - Assigns you to the issue
# - Creates development branch
# - Initializes SPARC workflow
# - Sets up tracking
```

#### Self-Assignment Process

1. **Comment on Issue**: Express interest and ask for assignment
2. **Wait for Approval**: Maintainer will assign issue
3. **Start Development**: Begin work after assignment
4. **Regular Updates**: Provide progress updates

### 3. Development Process

#### SPARC Methodology

All development must follow the SPARC workflow:

```bash
# Automated SPARC execution
mcp__claude-flow__sparc_mode mode=dev task_description="[your task]"

# Manual SPARC phases
# S - Specification: Review requirements
# P - Pseudocode: Design solution  
# A - Architecture: Plan integration
# R - Refinement: Optimize approach
# C - Code: Implement with tests
```

#### Branch Strategy

```bash
# Create feature branch
git checkout -b feature/[issue-number]-[short-description]
git checkout -b bug/[issue-number]-[bug-name]
git checkout -b refactor/[issue-number]-[refactor-scope]

# Examples:
git checkout -b feature/123-real-time-notifications
git checkout -b bug/456-booking-validation-error
git checkout -b refactor/789-auth-service-cleanup
```

#### Development Standards

**Code Quality Requirements:**
- Follow [Code Standards](Code-Standards.md)
- Write comprehensive tests (>95% coverage)
- Include documentation for complex logic
- Ensure TypeScript strict mode compliance

**Testing Requirements:**
```bash
# Run tests before committing
npm test                    # Unit tests
npm run test:e2e           # E2E tests
npm run lint               # Linting
npm run type-check         # TypeScript

# Test coverage
npm run test:coverage      # Generate coverage report
```

**Commit Standards:**
```bash
# Conventional commit format
git commit -m "feat(bookings): add real-time availability updates"
git commit -m "fix(auth): resolve session timeout issue"  
git commit -m "refactor(ui): simplify booking form component"
git commit -m "test(api): add comprehensive booking endpoint tests"
git commit -m "docs(readme): update deployment instructions"

# Commit message format:
# <type>(<scope>): <description>
# 
# Types: feat, fix, refactor, test, docs, style, chore
# Scope: component/feature area affected
# Description: imperative mood, lowercase, no period
```

#### Code Review Preparation

**Before Requesting Review:**
- [ ] All tests passing
- [ ] Code follows project standards
- [ ] Documentation updated
- [ ] Self-review completed
- [ ] Commits are clean and logical

**Self-Review Checklist:**
- [ ] Code is readable and self-documenting
- [ ] No debugging code or commented-out sections
- [ ] Error handling is comprehensive
- [ ] Performance considerations addressed
- [ ] Security implications reviewed

### 4. Pull Request Process

#### Creating Pull Requests

```bash
# Push branch and create PR
git push -u origin feature/123-real-time-notifications

# Create PR via GitHub CLI (if available)
gh pr create --title "feat: Add real-time booking notifications" --body-file pr-template.md
```

#### PR Description Template

```markdown
## Summary

Brief description of changes and motivation.

## Changes Made

### Code Changes
- [ ] Added new component: `NotificationProvider`
- [ ] Updated API endpoint: `/api/notifications`
- [ ] Modified database schema: `notifications` table
- [ ] Enhanced UI: Real-time notification display

### Test Changes  
- [ ] Unit tests for notification service
- [ ] Integration tests for WebSocket connections
- [ ] E2E tests for user notification flow
- [ ] Performance tests for concurrent users

## SPARC Compliance

- [x] **S - Specification**: Requirements documented in issue #123
- [x] **P - Pseudocode**: Algorithm design in PR description
- [x] **A - Architecture**: System design reviewed with team
- [x] **R - Refinement**: Performance optimized, error handling added
- [x] **C - Code**: Implementation complete with comprehensive tests

## Testing

### Test Coverage
- Unit tests: 98% coverage
- Integration tests: All critical paths covered
- E2E tests: Primary user flows tested

### Manual Testing
- [x] Feature works in development environment
- [x] Edge cases handled appropriately  
- [x] Error scenarios tested
- [x] Performance acceptable under load

## Deployment Notes

### Database Changes
```sql
-- Migration script included
CREATE TABLE notifications (
  id UUID PRIMARY KEY,
  -- ... schema details
);
```

### Environment Variables
```env
# New environment variables required
ENABLE_REAL_TIME_NOTIFICATIONS=true
```

### Rollback Plan
If issues arise:
1. Disable feature flag `ENABLE_REAL_TIME_NOTIFICATIONS=false`
2. Revert database migration if necessary
3. Monitor for any residual issues

## Review Checklist

- [ ] Code follows project standards
- [ ] Tests comprehensive and passing
- [ ] Documentation updated
- [ ] Performance impact assessed
- [ ] Security implications reviewed
- [ ] Backward compatibility maintained

## Screenshots/Demos

[Include screenshots or GIFs demonstrating the feature]

Closes #123
```

#### PR Review Process

**Review Timeline:**
- **Initial Review**: Within 24 hours
- **Follow-up**: Within 12 hours after updates
- **Final Approval**: After all feedback addressed

**Review Criteria:**
- **Functionality**: Does it work as specified?
- **Code Quality**: Follows standards and best practices?
- **Test Coverage**: Adequate testing provided?
- **Documentation**: Clear and complete?
- **Performance**: No negative impact?
- **Security**: No vulnerabilities introduced?

#### Addressing Review Feedback

```bash
# Make requested changes
git add .
git commit -m "fix: address review feedback - improve error handling"
git push

# Force push if rebasing (use carefully)
git rebase -i HEAD~3  # Interactive rebase
git push --force-with-lease
```

**Feedback Response Guidelines:**
- **Acknowledge**: Confirm you understand feedback
- **Discuss**: Ask questions if feedback is unclear
- **Implement**: Make requested changes promptly
- **Document**: Explain your reasoning for any decisions

### 5. Merging and Deployment

#### Pre-Merge Requirements

- [ ] **All Reviews Approved**: Required reviewers have approved
- [ ] **CI/CD Passing**: All automated checks pass
- [ ] **Conflicts Resolved**: No merge conflicts
- [ ] **Tests Passing**: Full test suite passes
- [ ] **Documentation Updated**: All docs current

#### Merge Process

```bash
# Maintainers will merge using one of:
# 1. Squash and Merge (for feature branches)
# 2. Rebase and Merge (for clean history)
# 3. Standard Merge (for complex branches)

# After merge, clean up
git checkout main
git pull origin main
git branch -d feature/123-real-time-notifications
git push origin --delete feature/123-real-time-notifications
```

#### Post-Merge Activities

```bash
# Update issue status
/pm:issue-sync [issue-number]

# Monitor deployment
# Check application logs
# Verify feature works in production
# Monitor performance metrics
```

## Collaboration Guidelines

### Communication

#### Daily Standup Format

```markdown
## Yesterday
- Completed: [What was accomplished]
- Blocked by: [Any blockers encountered]

## Today  
- Planning: [What will be worked on]
- Need help with: [Any assistance needed]

## Issues
- [Any impediments or concerns]
```

#### Code Review Etiquette

**As a Reviewer:**
- **Be Constructive**: Suggest improvements, don't just criticize
- **Be Specific**: Point to exact lines and explain reasoning
- **Be Timely**: Respond to review requests promptly
- **Be Thorough**: Check functionality, tests, and documentation

**As a Reviewee:**
- **Be Responsive**: Address feedback quickly
- **Be Open**: Accept criticism constructively
- **Be Explanatory**: Explain your decisions and reasoning
- **Be Collaborative**: Work with reviewers to improve code

#### Conflict Resolution

1. **Discussion First**: Try to resolve through discussion
2. **Technical Lead**: Escalate to technical lead if needed
3. **Team Decision**: Bring to team if architecture-level decision
4. **Documentation**: Document decisions for future reference

### Knowledge Sharing

#### Documentation Responsibilities

- **Code Comments**: Complex logic should be well-commented
- **API Documentation**: All endpoints documented in OpenAPI
- **README Updates**: Keep setup instructions current
- **Architecture Decisions**: Document significant decisions

#### Learning and Growth

- **Code Reviews**: Use reviews as learning opportunities
- **Pair Programming**: Collaborate on complex features
- **Tech Talks**: Share knowledge about new technologies
- **Mentoring**: Senior developers mentor juniors

## Quality Assurance

### Testing Strategy

#### Test Pyramid

```
                    ┌─────────────────┐
                    │   E2E Tests     │ (20 tests)
                    │   - User flows  │ - Critical paths only
                    │   - Integration │ - Real user scenarios
                    └─────────────────┘
                  ┌─────────────────────┐
                  │  Integration Tests  │ (100 tests)  
                  │  - API endpoints    │ - Component integration
                  │  - Database ops     │ - Service boundaries
                  └─────────────────────┘
              ┌───────────────────────────┐
              │      Unit Tests           │ (500+ tests)
              │   - Pure functions        │ - Fast execution
              │   - Business logic        │ - Isolated components
              │   - Component behavior    │ - Edge cases
              └───────────────────────────┘
```

#### Testing Requirements by Contribution Type

**New Features:**
- [ ] Unit tests for all new functions (>95% coverage)
- [ ] Integration tests for API endpoints
- [ ] E2E tests for primary user flows
- [ ] Performance tests if applicable

**Bug Fixes:**
- [ ] Regression test that reproduces the bug
- [ ] Fix implementation
- [ ] Verification that fix works
- [ ] Related edge case testing

**Refactoring:**
- [ ] All existing tests still pass
- [ ] No change in external behavior
- [ ] Performance maintained or improved
- [ ] Code quality metrics improved

### Continuous Integration

#### CI Pipeline Stages

```yaml
# Simplified CI pipeline
stages:
  - lint:           # ESLint, Prettier, TypeScript
  - test-unit:      # Jest unit tests
  - test-integration: # API integration tests  
  - build:          # Next.js build
  - test-e2e:       # Playwright E2E tests
  - security:       # Security scanning
  - performance:    # Performance benchmarks
```

#### Quality Gates

**Must Pass for Merge:**
- [ ] All linting checks pass
- [ ] Unit test coverage >95%
- [ ] All integration tests pass
- [ ] Build completes successfully
- [ ] E2E tests for modified flows pass
- [ ] No high-severity security issues
- [ ] Performance within acceptable bounds

### Performance Standards

#### Response Time Requirements

- **API Endpoints**: <200ms for 95th percentile
- **Page Load**: <2s initial load, <1s subsequent
- **Database Queries**: <50ms for simple queries
- **Real-time Features**: <100ms notification delivery

#### Monitoring Requirements

```typescript
// Performance monitoring example
export async function monitoredFunction<T>(
  name: string,
  fn: () => Promise<T>
): Promise<T> {
  const start = Date.now();
  try {
    const result = await fn();
    const duration = Date.now() - start;
    
    // Log performance metric
    console.log(`${name} completed in ${duration}ms`);
    
    // Alert if too slow
    if (duration > PERFORMANCE_THRESHOLDS[name]) {
      console.warn(`${name} exceeded performance threshold: ${duration}ms`);
    }
    
    return result;
  } catch (error) {
    console.error(`${name} failed:`, error);
    throw error;
  }
}
```

## Security Guidelines

### Secure Coding Practices

#### Input Validation

```typescript
// Always validate and sanitize input
import { z } from 'zod';

const createBookingSchema = z.object({
  deskId: z.string().uuid(),
  date: z.string().datetime(),
  startTime: z.string().time(),
  endTime: z.string().time(),
}).refine(
  (data) => new Date(`${data.date}T${data.endTime}`) > new Date(`${data.date}T${data.startTime}`),
  { message: 'End time must be after start time' }
);

// Use schema validation in API routes
export async function POST(request: Request) {
  try {
    const body = await request.json();
    const validatedData = createBookingSchema.parse(body);
    // ... proceed with validated data
  } catch (error) {
    return Response.json({ error: 'Invalid input' }, { status: 400 });
  }
}
```

#### Authentication & Authorization

```typescript
// Always check authentication
export async function requireAuth() {
  const session = await getServerSession(authOptions);
  if (!session) {
    throw new Error('Authentication required');
  }
  return session;
}

// Check specific permissions
export async function requireAdmin() {
  const session = await requireAuth();
  if (session.user.role !== 'ADMIN') {
    throw new Error('Admin access required');
  }
  return session;
}
```

#### Data Protection

- **Encryption**: Sensitive data encrypted at rest and in transit
- **Access Control**: Principle of least privilege
- **Audit Logging**: Track access to sensitive operations
- **Data Retention**: Comply with privacy regulations

### Security Review Process

**Security Checklist for PRs:**
- [ ] Input validation implemented
- [ ] Authentication/authorization checked
- [ ] No secrets in code
- [ ] SQL injection prevention
- [ ] XSS prevention measures
- [ ] CSRF protection enabled
- [ ] Error messages don't leak information
- [ ] Dependencies up to date

## Common Scenarios

### Your First Contribution

1. **Start Small**: Pick a `good-first-issue`
2. **Ask Questions**: Don't hesitate to ask for help
3. **Follow Process**: Use SPARC methodology
4. **Learn from Reviews**: Code reviews are learning opportunities
5. **Be Patient**: First contributions take longer

### Reporting Bugs

```markdown
## Bug Report Template

### Environment
- **OS**: [Operating System]
- **Browser**: [Browser and version]  
- **Application Version**: [Version/commit hash]
- **Environment**: [development/staging/production]

### Description
Clear description of what went wrong.

### Steps to Reproduce
1. Step 1
2. Step 2  
3. Step 3
4. Bug occurs

### Expected Behavior
What should have happened.

### Actual Behavior  
What actually happened.

### Screenshots/Logs
[Include relevant screenshots or log entries]

### Additional Context
Any other relevant information.
```

### Proposing New Features

1. **Create Discussion**: Start with GitHub discussion or issue
2. **Gather Feedback**: Get input from maintainers and community
3. **Create Epic**: Use epic template for large features
4. **Break Down**: Divide into manageable tasks
5. **Implement**: Follow SPARC methodology

### Working on Large Features

1. **Epic Planning**: Create comprehensive epic
2. **Task Breakdown**: Use task templates
3. **Incremental Development**: Deliver in phases
4. **Regular Sync**: Keep team updated on progress
5. **Integration Testing**: Test integration points early

## Getting Help

### Documentation Resources

- **[Getting Started](Getting-Started.md)**: Initial setup guide
- **[SPARC Workflow](SPARC-Workflow.md)**: Development methodology  
- **[Code Standards](Code-Standards.md)**: Coding conventions
- **[Claude Flow Integration](Claude-Flow-Integration.md)**: Advanced workflows

### Support Channels

- **GitHub Issues**: Technical questions and bug reports
- **GitHub Discussions**: Feature requests and general discussion
- **Code Reviews**: Learning through review feedback
- **Team Members**: Direct help from maintainers

### FAQ

**Q: How do I know what to work on?**
A: Check `/pm:next` for priority issues, look for `good-first-issue` labels, or ask maintainers.

**Q: My tests are failing in CI but pass locally?**
A: Check for environment differences, timing issues, or missing dependencies in CI.

**Q: How long should code reviews take?**
A: Initial review within 24 hours, follow-ups within 12 hours.

**Q: Can I work on multiple issues simultaneously?**
A: Focus on one issue at a time for better quality and faster reviews.

**Q: What if I can't finish an assigned issue?**
A: Communicate early, provide status updates, ask for help or reassignment.

## Contributor Recognition

### Acknowledgment

- **Contributors File**: All contributors listed in CONTRIBUTORS.md
- **Release Notes**: Significant contributions highlighted
- **GitHub Profiles**: Contributions visible in GitHub activity
- **Team Recognition**: Outstanding contributions recognized in team meetings

### Growth Opportunities

- **Code Reviews**: Opportunity to review others' code
- **Mentoring**: Help onboard new contributors  
- **Architecture**: Input on technical decisions
- **Leadership**: Take ownership of features or components

---

Thank you for contributing to the Office Tracker project! Your contributions help build better software for everyone. 🚀