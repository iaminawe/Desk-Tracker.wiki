# Task Templates

Templates for creating detailed, actionable tasks in the Office Tracker project. These templates follow SPARC methodology and CCPM structure for systematic development.

## Task Template Structure

All tasks follow the **CCPM** structure and integrate with SPARC phases. Each task should be:
- **Specific**: Clear, unambiguous description
- **Measurable**: Quantifiable acceptance criteria  
- **Achievable**: Realistic scope for 1-3 days of work
- **Relevant**: Aligned with epic goals
- **Time-bound**: Clear effort estimate

## Template 1: Feature Development Task

Use this template for implementing new functionality.

```markdown
---
name: [Task Name]
task_id: [001-999]
epic: [Epic Name]
status: open
priority: medium
created: [ISO datetime]
updated: [ISO datetime]
estimated_effort: [XS/S/M/L/XL] # XS=2h, S=4h, M=1d, L=2d, XL=3d
actual_effort: [filled after completion]
github_issue: [GitHub issue URL - updated after sync]
depends_on: [001, 002] # Task dependencies
parallel: true # Can run in parallel with other tasks
conflicts_with: [003] # Tasks that modify same files/systems
assignee: [GitHub username]
reviewer: [GitHub username for code review]
---

# Task: [Task Name]

## Description

Clear, concise description of what needs to be implemented. Include:
- **What**: The specific functionality to build
- **Where**: Which part of the system (frontend, backend, database)
- **Why**: How this contributes to the overall epic goal

## Context

### Epic Relationship
This task is part of **[Epic Name]** and specifically addresses:
- User story requirement: [Specific requirement]
- Business value: [How this task delivers value]
- Technical necessity: [Why this implementation is needed]

### System Impact
- **Components Affected**: List of components that will be modified
- **API Changes**: New endpoints or modifications to existing ones  
- **Database Changes**: Schema changes, new tables, indexes
- **UI Changes**: New pages, components, or modifications

## Acceptance Criteria

### Functional Requirements
- [ ] **Primary Function**: Core functionality works as specified
- [ ] **Input Validation**: All inputs properly validated with appropriate error messages
- [ ] **Output Format**: Response/display format matches requirements
- [ ] **Integration**: Properly integrates with existing systems

### Non-Functional Requirements  
- [ ] **Performance**: Response time < [X]ms for 95th percentile
- [ ] **Security**: Input sanitization, authorization checks implemented
- [ ] **Accessibility**: Keyboard navigation, screen reader support
- [ ] **Error Handling**: Graceful error handling with user-friendly messages

### Code Quality Requirements
- [ ] **Tests Written**: Unit tests with >95% coverage
- [ ] **Code Review**: Code reviewed and approved
- [ ] **Documentation**: Code commented, API documented
- [ ] **Linting**: Passes ESLint and Prettier checks

### Integration Requirements
- [ ] **E2E Tests**: End-to-end tests for critical user flows
- [ ] **Database Migration**: Migration scripts tested and documented
- [ ] **API Documentation**: OpenAPI/Swagger documentation updated
- [ ] **Type Safety**: Full TypeScript coverage with no `any` types

## Technical Details

### Implementation Approach
1. **Step 1**: [First implementation step]
2. **Step 2**: [Second implementation step]  
3. **Step 3**: [Third implementation step]
4. **Step 4**: [Final implementation step]

### Key Considerations
- **Data Flow**: How data moves through the system
- **State Management**: How state is managed (if applicable)
- **Error Scenarios**: Edge cases and error conditions
- **Performance**: Optimization strategies

### Files to Create/Modify
```
Modified Files:
├── src/app/api/[route]/route.ts          # API endpoint
├── src/components/[Component].tsx        # UI component
├── src/lib/[utility].ts                  # Helper functions
├── prisma/schema.prisma                  # Database schema
└── __tests__/[feature].spec.ts           # Tests

Created Files:
├── src/types/[feature].ts                # Type definitions
├── src/app/[route]/page.tsx              # New page (if needed)
└── __tests__/components/[Component].test.tsx # Component tests
```

### Database Schema Changes
```sql
-- Example SQL changes
CREATE TABLE [table_name] (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  [column1] VARCHAR(255) NOT NULL,
  [column2] INTEGER,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Add index for performance
CREATE INDEX idx_[table]_[column] ON [table]([column]);
```

### API Specification
```typescript
// Request/Response types
interface CreateRequest {
  field1: string;
  field2: number;
}

interface CreateResponse {
  id: string;
  field1: string;
  field2: number;
  createdAt: Date;
}

// Endpoint specification
POST /api/[resource]
- Body: CreateRequest
- Response: CreateResponse | ErrorResponse
- Auth: Required
- Rate Limit: 100 requests/minute
```

## SPARC Phase Integration

### S - Specification (Already Defined)
- **Requirements**: Defined in task acceptance criteria
- **User Stories**: Linked to epic user stories
- **Edge Cases**: Documented in technical details

### P - Pseudocode Phase
**Algorithm Design**:
```
FUNCTION handleUserAction(input)
  1. Validate input parameters
  2. Check user permissions  
  3. Process business logic
  4. Update database
  5. Return formatted response
  6. Log action for audit
END FUNCTION
```

**Data Structures**:
```typescript
// Key data structures for this task
interface TaskData {
  // Define the main data structure
}

type TaskState = 'idle' | 'loading' | 'success' | 'error';
```

### A - Architecture Phase
**Integration Points**:
- How this component integrates with existing system
- API contracts and interfaces
- Database relationships
- Frontend-backend communication

**Design Patterns**:
- Which patterns will be used (Repository, Factory, etc.)
- Component composition strategy
- State management approach

### R - Refinement Phase
**Optimization Strategy**:
- Performance bottlenecks to avoid
- Caching strategies
- Database query optimization
- Bundle size considerations

**Error Handling**:
- Input validation strategy
- Network error handling
- Database error recovery
- User feedback for errors

### C - Code Phase
**Implementation Checklist**:
- [ ] Core functionality implemented
- [ ] Unit tests written and passing
- [ ] Integration tests written and passing  
- [ ] Code reviewed and approved
- [ ] Documentation updated

## Test Requirements

### Unit Tests
```typescript
// Example test structure
describe('[Component/Function Name]', () => {
  beforeEach(() => {
    // Setup
  });

  it('should handle valid input correctly', () => {
    // Test positive case
  });

  it('should handle invalid input gracefully', () => {
    // Test error cases
  });

  it('should meet performance requirements', () => {
    // Performance test
  });
});
```

### E2E Test Scenarios
1. **Happy Path**: User successfully completes the main flow
2. **Error Path**: User encounters errors and sees appropriate feedback
3. **Edge Cases**: Boundary conditions and unusual inputs
4. **Performance**: Load testing if applicable

### Test Data Requirements
- Mock data for unit tests
- Test fixtures for integration tests
- Seed data for E2E tests
- Performance test data sets

## Risk Assessment

### Technical Risks
| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| [Risk 1] | Low/Med/High | Low/Med/High | [Mitigation strategy] |
| [Risk 2] | Low/Med/High | Low/Med/High | [Mitigation strategy] |

### Dependencies
- **Internal Dependencies**: Other tasks that must complete first
- **External Dependencies**: Third-party services or APIs
- **Resource Dependencies**: Specific team members or expertise needed

## Definition of Done

### Code Complete
- [ ] Implementation matches acceptance criteria
- [ ] All tests written and passing
- [ ] Code review completed and approved
- [ ] No linting errors or warnings

### Documentation Complete  
- [ ] Code comments added for complex logic
- [ ] API documentation updated (if applicable)
- [ ] README updated (if applicable)
- [ ] Migration scripts documented

### Quality Assurance
- [ ] Manual testing completed
- [ ] Performance requirements verified
- [ ] Security review passed (if applicable)
- [ ] Accessibility requirements met

### Integration Complete
- [ ] Feature branch merged to main
- [ ] CI/CD pipeline passing
- [ ] Deployed to staging environment
- [ ] Stakeholder approval received

## Notes and Comments

### Implementation Notes
- Any specific implementation decisions or trade-offs
- Assumptions made during development
- Future improvement opportunities

### Review Comments
- Feedback from code review
- Changes made during implementation
- Lessons learned

---

**Task Size**: [XS/S/M/L/XL]  
**Estimated Duration**: [X hours/days]  
**Complexity**: [Low/Medium/High]  
**Risk Level**: [Low/Medium/High]
```

## Template 2: Bug Fix Task

Use this template for addressing bugs and issues.

```markdown
---
name: Fix [Bug Description]
task_id: [001-999]
epic: [Epic Name or "Maintenance"]
status: open
priority: high # Usually higher priority for bugs
type: bug_fix
created: [ISO datetime]
updated: [ISO datetime]
estimated_effort: [XS/S/M/L] # Usually smaller for bug fixes
github_issue: [GitHub issue URL]
bug_report: [Link to original bug report]
severity: [low/medium/high/critical]
---

# Task: Fix [Bug Description]

## Bug Summary

### Problem Description
Clear description of the bug:
- **What happens**: Current incorrect behavior
- **What should happen**: Expected correct behavior
- **Impact**: Who is affected and how

### Bug Details
- **Environment**: Where the bug occurs (production, staging, development)
- **Frequency**: How often it occurs
- **User Impact**: How many users are affected
- **Data Impact**: Any data corruption or loss risk

## Root Cause Analysis

### Investigation Steps
1. **Step 1**: How to reproduce the bug
2. **Step 2**: System investigation performed
3. **Step 3**: Code analysis completed
4. **Step 4**: Root cause identified

### Root Cause
- **Primary Cause**: Main reason for the bug
- **Contributing Factors**: Other factors that made it worse
- **Why It Wasn't Caught**: Why tests didn't prevent this

### Affected Components
- **Frontend**: UI components affected
- **Backend**: API endpoints or business logic affected  
- **Database**: Data integrity issues
- **Third-party**: External service integration problems

## Solution Approach

### Fix Strategy
1. **Immediate Fix**: Quick solution to stop the bleeding
2. **Root Cause Fix**: Address the underlying issue
3. **Prevention**: Ensure it doesn't happen again

### Implementation Plan
1. **Reproduce**: Reliably reproduce the bug
2. **Fix**: Implement the solution
3. **Test**: Verify the fix works
4. **Regression**: Ensure no new bugs introduced

## Acceptance Criteria

### Bug Resolution
- [ ] **Bug Fixed**: Original issue no longer occurs
- [ ] **Regression Test**: Fix doesn't break existing functionality
- [ ] **Edge Cases**: Related edge cases also fixed
- [ ] **Performance**: Fix doesn't degrade performance

### Quality Assurance
- [ ] **Unit Tests**: Tests added to prevent regression
- [ ] **Integration Tests**: E2E tests verify fix
- [ ] **Code Review**: Fix reviewed and approved
- [ ] **Documentation**: Root cause and fix documented

## Test Requirements

### Reproduction Test
```typescript
describe('Bug Fix: [Bug Name]', () => {
  it('should reproduce the original bug', () => {
    // Test that demonstrates the bug exists
    // This test should fail before the fix
  });

  it('should fix the bug', () => {
    // Test that demonstrates the bug is fixed
    // This test should pass after the fix
  });
});
```

### Regression Tests
- Tests to ensure the fix doesn't break other functionality
- Edge case testing around the fixed area
- Performance tests if applicable

## Risk Assessment

### Fix Risks
- **Scope**: How much code needs to change
- **Complexity**: Technical complexity of the fix
- **Impact**: Risk of introducing new bugs

### Rollback Plan
- How to quickly revert if fix causes issues
- Monitoring to detect problems
- Escalation process for critical issues

---

**Bug Severity**: [Low/Medium/High/Critical]  
**Fix Complexity**: [Simple/Medium/Complex]  
**Risk Level**: [Low/Medium/High]
```

## Template 3: Technical Debt Task

Use this template for refactoring and technical improvements.

```markdown
---
name: Refactor [Component/System Name]
task_id: [001-999]
epic: [Technical Debt Epic or "Technical Improvement"]
status: open
priority: medium
type: technical_debt
created: [ISO datetime]
updated: [ISO datetime]
estimated_effort: [S/M/L/XL] # Usually larger for refactoring
github_issue: [GitHub issue URL]
---

# Task: Refactor [Component/System Name]

## Current State Analysis

### Technical Debt Description
- **Current Issues**: What makes the current code problematic
- **Pain Points**: How it affects development velocity
- **Quality Metrics**: Current complexity, test coverage, performance
- **Maintenance Burden**: Time spent working around issues

### Code Quality Issues
- **Complexity**: Cyclomatic complexity scores, deeply nested code
- **Duplication**: Repeated code patterns
- **Test Coverage**: Areas with insufficient testing
- **Documentation**: Missing or outdated documentation

### Performance Issues
- **Bottlenecks**: Performance problems identified
- **Resource Usage**: Memory or CPU inefficiencies
- **Scalability**: Limitations for handling growth

## Refactoring Objectives

### Goals
- [ ] **Reduce Complexity**: Lower cyclomatic complexity by X%
- [ ] **Improve Performance**: Reduce response time by X%
- [ ] **Increase Test Coverage**: Achieve >95% coverage
- [ ] **Eliminate Duplication**: Remove repeated code patterns

### Success Metrics
- **Code Quality**: Complexity score below X
- **Performance**: X% improvement in key metrics
- **Developer Experience**: X% reduction in time to implement features
- **Reliability**: X% reduction in bugs

## Refactoring Plan

### Phase 1: Preparation
1. **Backup**: Ensure comprehensive test coverage before changes
2. **Analysis**: Document current architecture and behavior
3. **Planning**: Create detailed refactoring plan

### Phase 2: Core Refactoring
1. **Extract**: Extract reusable components
2. **Simplify**: Reduce complexity and improve readability
3. **Optimize**: Improve performance and resource usage

### Phase 3: Cleanup
1. **Remove**: Delete unused code
2. **Document**: Update documentation
3. **Verify**: Ensure all functionality preserved

## Implementation Strategy

### Refactoring Techniques
- **Extract Method**: Break large functions into smaller ones
- **Extract Class**: Create focused, single-responsibility classes
- **Replace Conditional with Polymorphism**: Simplify complex conditionals
- **Introduce Design Patterns**: Apply appropriate patterns

### Code Changes
```
Files to Refactor:
├── src/[component]/[file1].ts        # Main component
├── src/[component]/[file2].ts        # Helper functions
└── src/[component]/[file3].ts        # Utilities

New Files:
├── src/[component]/types.ts          # Extracted types
├── src/[component]/utils.ts          # Extracted utilities
└── src/[component]/[new-component].ts # New abstraction
```

## Acceptance Criteria

### Functional Requirements
- [ ] **Behavior Preserved**: All existing functionality works exactly the same
- [ ] **Tests Pass**: All existing tests continue to pass
- [ ] **Performance Maintained**: No performance degradation
- [ ] **API Compatibility**: External interfaces unchanged

### Quality Improvements
- [ ] **Complexity Reduced**: Measurable reduction in code complexity
- [ ] **Test Coverage**: Improved test coverage
- [ ] **Documentation**: Updated and improved documentation
- [ ] **Code Style**: Consistent with project standards

### Non-Functional Improvements
- [ ] **Maintainability**: Easier to understand and modify
- [ ] **Extensibility**: Easier to add new features
- [ ] **Reusability**: Components can be reused elsewhere
- [ ] **Performance**: Measured performance improvements

## Risk Mitigation

### Refactoring Risks
- **Breaking Changes**: Risk of introducing bugs
- **Scope Creep**: Refactoring expanding beyond original plan
- **Timeline Impact**: Taking longer than estimated

### Safety Measures
- **Comprehensive Testing**: Full test suite before and after
- **Incremental Changes**: Small, reviewable commits
- **Feature Flags**: Ability to quickly rollback if needed
- **Monitoring**: Performance and error monitoring

---

**Refactoring Scope**: [Small/Medium/Large]  
**Risk Level**: [Low/Medium/High]  
**Performance Impact**: [None/Positive/Negative]
```

## Task Creation Workflow

### Step 1: Task Planning

```bash
# After epic decomposition, review generated tasks
ls .claude/epics/[epic-name]/

# Edit tasks for specific implementation details
# Ensure each task follows template structure
```

### Step 2: Task Refinement

1. **Review Dependencies**: Ensure task order makes sense
2. **Size Appropriately**: Each task should be 1-3 days max
3. **Define Acceptance Criteria**: Clear, testable criteria
4. **Assign Reviewers**: Who will review the code

### Step 3: GitHub Sync

```bash
# Sync tasks to GitHub issues  
/pm:epic-sync [epic-name]

# This creates GitHub issues with:
# - Proper labels (task, epic relationship)
# - Milestone assignment
# - Dependencies tracking
# - Assignee and reviewer information
```

### Step 4: Task Execution

```bash
# Start working on specific task
/pm:issue-start [github-issue-number]

# This automatically:
# - Executes SPARC phases for the task
# - Tracks progress
# - Updates GitHub issue status
```

## Task Quality Checklist

### Planning Quality
- [ ] Clear, specific description
- [ ] Measurable acceptance criteria
- [ ] Realistic effort estimate
- [ ] Dependencies identified

### Technical Quality
- [ ] SPARC phases planned
- [ ] Implementation approach outlined
- [ ] Test requirements specified
- [ ] Risk assessment completed

### Integration Quality
- [ ] Links to epic and user stories
- [ ] GitHub issue synchronization
- [ ] Reviewer assignment
- [ ] Definition of done clear

### Execution Quality
- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] Code reviewed and approved
- [ ] Documentation updated

Following these task templates ensures systematic, high-quality development with clear accountability and measurable progress toward epic goals.