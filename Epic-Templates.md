# Epic Templates

Templates for creating comprehensive epics in the Office Tracker project. These templates ensure consistency, completeness, and alignment with SPARC methodology.

## Epic Template Structure

All epics follow the **CCPM** (Claude Code Project Management) structure and integrate with SPARC phases for systematic development.

## Template 1: Feature Epic

Use this template for major new features or functionality.

```markdown
---
epic_id: [auto-generated]
title: [Feature Name]
status: open
priority: medium
created: [ISO datetime]
updated: [ISO datetime]
estimated_effort: [XS/S/M/L/XL/XXL]
github_epic: [GitHub issue URL - filled after sync]
---

# Epic: [Feature Name]

## Executive Summary

Brief description of the feature and its business value (2-3 sentences).

## Problem Statement

### Current State
- What is the current situation?
- What pain points exist?
- What limitations are we facing?

### Desired State
- What should the system do after implementation?
- How will user experience improve?
- What business value will be delivered?

## Requirements Overview

### Functional Requirements
- [ ] **Core Feature 1**: Description of main functionality
- [ ] **Core Feature 2**: Description of secondary functionality
- [ ] **Integration Requirements**: How it connects to existing systems
- [ ] **User Interface Requirements**: UI/UX specifications

### Non-Functional Requirements
- [ ] **Performance**: Response time < 200ms, handle 1000+ concurrent users
- [ ] **Security**: Role-based access, input validation, audit logging
- [ ] **Scalability**: Support 10x growth in users/data
- [ ] **Accessibility**: WCAG 2.1 AA compliance
- [ ] **Reliability**: 99.9% uptime, graceful error handling

### Technical Constraints
- Must work with existing Next.js 15 architecture
- Database changes must be backward compatible
- API must maintain existing contracts
- Should not impact current performance

## User Stories

### Story 1: [Primary User Flow]
**As a** [user type]
**I want** [functionality]
**So that** [benefit/value]

**Acceptance Criteria:**
- [ ] Given [context], when [action], then [outcome]
- [ ] Given [context], when [action], then [outcome]
- [ ] Error handling: Given [error condition], then [graceful response]

### Story 2: [Secondary User Flow]
**As a** [user type]
**I want** [functionality]
**So that** [benefit/value]

**Acceptance Criteria:**
- [ ] Given [context], when [action], then [outcome]
- [ ] Given [context], when [action], then [outcome]

### Story 3: [Admin/Management Flow]
**As an** admin
**I want** [admin functionality]
**So that** [management benefit]

**Acceptance Criteria:**
- [ ] Admin-specific criteria
- [ ] Audit and monitoring requirements
- [ ] Configuration and control features

## Success Metrics

### Key Performance Indicators (KPIs)
- **User Adoption**: Target X% of users use feature within 30 days
- **Usage Frequency**: Average X uses per user per week
- **Performance**: Response time < Xms for 95th percentile
- **Quality**: Bug rate < X% in first 3 months

### Technical Metrics
- **Test Coverage**: >95% for critical paths
- **Code Quality**: Complexity score < X
- **Performance**: Page load time < Xms
- **Security**: Pass security scan with 0 high-severity issues

## Technical Architecture Overview

### System Components
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend       │    │   Database      │
│   - Next.js     │◄──►│   - API Routes  │◄──►│   - PostgreSQL  │
│   - Components  │    │   - Business    │    │   - New Tables  │
│   - Pages       │    │     Logic       │    │   - Indexes     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              │
                              ▼
                       ┌─────────────────┐
                       │   External      │
                       │   - Third Party │
                       │   - Services    │
                       └─────────────────┘
```

### Database Schema Impact
```sql
-- New tables to be created
CREATE TABLE [table_name] (
  id UUID PRIMARY KEY,
  -- columns
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Existing tables to be modified
ALTER TABLE [existing_table] 
ADD COLUMN [new_column] [type];
```

### API Endpoints
- `GET /api/[resource]` - List resources
- `POST /api/[resource]` - Create resource
- `GET /api/[resource]/[id]` - Get specific resource
- `PUT /api/[resource]/[id]` - Update resource
- `DELETE /api/[resource]/[id]` - Delete resource

## Implementation Strategy

### Phase 1: Foundation (Weeks 1-2)
- Database schema design and migration
- Basic API endpoints
- Core business logic
- Unit tests for critical functions

### Phase 2: Core Feature (Weeks 3-4)
- Frontend components
- User interface implementation
- Integration with existing systems
- E2E test coverage

### Phase 3: Enhancement (Weeks 5-6)
- Advanced features
- Performance optimization
- Security hardening
- Admin functionality

### Phase 4: Polish (Week 7)
- Bug fixes and refinements
- Documentation
- Performance tuning
- User acceptance testing

## Dependencies and Risks

### Internal Dependencies
- [ ] **Dependency 1**: Description and impact if delayed
- [ ] **Dependency 2**: Description and impact if delayed

### External Dependencies
- [ ] **Third-party Service**: Impact on timeline if unavailable
- [ ] **Infrastructure**: Required infrastructure changes

### Identified Risks
| Risk | Probability | Impact | Mitigation Strategy |
|------|-------------|--------|-------------------|
| Technical complexity | Medium | High | Prototype critical components early |
| Performance impact | Low | Medium | Load testing and monitoring |
| User adoption | Medium | High | User research and beta testing |

## SPARC Integration Plan

### S - Specification Phase
- **Duration**: 2-3 days
- **Deliverables**: Detailed requirements, acceptance criteria
- **Stakeholder Review**: Product owner approval required

### P - Pseudocode Phase  
- **Duration**: 3-5 days
- **Deliverables**: Algorithm design, data structure planning
- **Technical Review**: Architecture team approval

### A - Architecture Phase
- **Duration**: 3-5 days  
- **Deliverables**: System design, API contracts, database schema
- **Security Review**: Security team approval

### R - Refinement Phase
- **Duration**: 2-3 days
- **Deliverables**: Performance optimization, error handling
- **Quality Gates**: Code review, security scan

### C - Code Phase
- **Duration**: 2-4 weeks
- **Deliverables**: Implementation, tests, documentation
- **Definition of Done**: All acceptance criteria met, tests passing

## Testing Strategy

### Test Pyramid
```
                    ┌─────────────────┐
                    │   E2E Tests     │ (10-20 tests)
                    │   - User flows  │
                    │   - Integration │
                    └─────────────────┘
                  ┌─────────────────────┐
                  │  Integration Tests  │ (50-100 tests)
                  │  - API endpoints    │
                  │  - Database ops     │
                  └─────────────────────┘
              ┌───────────────────────────┐
              │      Unit Tests           │ (200+ tests)
              │   - Pure functions        │
              │   - Business logic        │
              │   - Component behavior    │
              └───────────────────────────┘
```

### Test Coverage Requirements
- **Unit Tests**: >95% line coverage for business logic
- **Integration Tests**: All API endpoints covered
- **E2E Tests**: Primary user flows covered
- **Performance Tests**: Load testing for critical paths

## Documentation Plan

### Technical Documentation
- [ ] API documentation (OpenAPI/Swagger)
- [ ] Database schema documentation
- [ ] Component documentation (Storybook)
- [ ] Architecture decision records (ADRs)

### User Documentation
- [ ] Feature guide for end users
- [ ] Admin guide for system administrators
- [ ] Troubleshooting guide
- [ ] FAQ section

## Rollout Strategy

### Beta Release (10% of users)
- Feature flags enabled for selected users
- Monitor performance and error rates
- Collect user feedback
- Iterate based on feedback

### Gradual Rollout (25%, 50%, 100%)
- Phased rollout with monitoring
- A/B testing for key metrics
- Rollback plan if issues arise
- Performance monitoring at scale

### Success Criteria for Full Release
- [ ] Performance metrics within acceptable range
- [ ] Error rates below threshold (< 0.1%)
- [ ] User feedback positive (>80% satisfaction)
- [ ] No critical security vulnerabilities

## Maintenance Plan

### Ongoing Support
- **Bug Fixes**: Critical bugs fixed within 24 hours
- **Feature Requests**: Evaluated monthly
- **Performance Monitoring**: Automated alerts for degradation
- **Security Updates**: Regular dependency updates

### Knowledge Transfer
- [ ] Code walkthrough sessions
- [ ] Documentation handover
- [ ] Monitoring setup training
- [ ] Troubleshooting runbooks

---

## Task Breakdown Preview

This epic will be broken down into the following task categories:

1. **Setup & Infrastructure Tasks** (001-010)
2. **Database & API Tasks** (011-020)  
3. **Frontend & UI Tasks** (021-030)
4. **Integration & Testing Tasks** (031-040)
5. **Documentation & Deployment Tasks** (041-050)

Each task will follow SPARC methodology and include:
- Clear acceptance criteria
- Effort estimates
- Dependencies mapping
- Test requirements
```

## Template 2: Technical Debt Epic

Use this template for addressing technical debt, refactoring, or infrastructure improvements.

```markdown
---
epic_id: [auto-generated]
title: [Technical Improvement Name]
status: open
priority: medium
type: technical_debt
created: [ISO datetime]
updated: [ISO datetime]
estimated_effort: [XS/S/M/L/XL/XXL]
github_epic: [GitHub issue URL - filled after sync]
---

# Epic: [Technical Improvement Name]

## Technical Debt Overview

### Current Technical Issues
- **Issue 1**: Description of technical problem and impact
- **Issue 2**: Description of technical problem and impact
- **Issue 3**: Description of technical problem and impact

### Business Impact
- **Development Velocity**: How current issues slow development
- **Maintenance Cost**: Ongoing cost of maintaining current state
- **Risk Assessment**: Risks of not addressing technical debt
- **Quality Impact**: Effect on system reliability and performance

## Problem Analysis

### Root Cause Analysis
1. **Primary Cause**: Why did this technical debt accumulate?
2. **Contributing Factors**: What made the problem worse?
3. **Historical Context**: How did we get to this state?

### Current Pain Points
- **Developer Experience**: How it affects daily development
- **System Performance**: Performance degradation
- **Maintenance Overhead**: Time spent working around issues
- **Quality Issues**: Bugs and reliability problems

## Proposed Solution

### Technical Approach
- **Strategy**: High-level approach to addressing the debt
- **Technology Choices**: Tools and technologies to be used
- **Migration Plan**: How to transition from current to desired state

### Implementation Phases
1. **Phase 1**: Immediate improvements with minimal risk
2. **Phase 2**: Core refactoring and restructuring
3. **Phase 3**: Advanced optimizations and cleanup

### Success Criteria
- [ ] **Performance Improvement**: X% faster response times
- [ ] **Code Quality**: Reduce complexity score by X%
- [ ] **Test Coverage**: Increase coverage to X%
- [ ] **Developer Velocity**: X% reduction in development time

## Risk Assessment

### Implementation Risks
| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Breaking existing functionality | Medium | High | Comprehensive testing |
| Timeline overrun | High | Medium | Phased approach |
| Team bandwidth | Medium | Medium | Dedicated sprint allocation |

### Rollback Plan
- **Backup Strategy**: How to preserve current working state
- **Rollback Triggers**: Conditions that require rollback
- **Recovery Process**: Steps to revert changes if needed

## SPARC Integration

### S - Specification
- Document current architecture and issues
- Define target architecture and requirements
- Create detailed refactoring specifications

### P - Pseudocode  
- Design refactoring algorithms
- Plan data migration strategies
- Outline component restructuring

### A - Architecture
- Design improved system architecture
- Plan integration with existing systems
- Define new interfaces and contracts

### R - Refinement
- Optimize refactoring approach
- Minimize risk and downtime
- Plan performance improvements

### C - Code
- Implement refactoring in phases
- Maintain full test coverage
- Document architectural changes

## Testing Strategy

### Regression Testing
- Full E2E test suite before changes
- Automated regression testing during development
- Performance benchmarking

### Quality Assurance
- Code review for all changes
- Security review for architectural changes
- Performance testing for optimization claims

---

*This epic addresses technical debt to improve system maintainability, performance, and developer productivity.*
```

## Template 3: Integration Epic

Use this template for integrating with external services or major system integrations.

```markdown
---
epic_id: [auto-generated]
title: [Integration Name]
status: open  
priority: medium
type: integration
created: [ISO datetime]
updated: [ISO datetime]
estimated_effort: [XS/S/M/L/XL/XXL]
github_epic: [GitHub issue URL - filled after sync]
---

# Epic: [Integration Name]

## Integration Overview

### External System Details
- **System Name**: [Third-party service or internal system]
- **Purpose**: What functionality does this provide?
- **Documentation**: Links to external API docs, specs
- **SLA/Availability**: Uptime guarantees and performance expectations

### Business Requirements
- **User Story**: Why do users need this integration?
- **Business Value**: ROI and strategic importance
- **Success Metrics**: How will we measure success?

## Technical Integration Plan

### API Analysis
- **Authentication**: How will we authenticate with the external system?
- **Rate Limits**: API call limits and throttling strategy
- **Data Format**: JSON, XML, or other data formats
- **Error Handling**: How errors are communicated and handled

### Architecture Impact

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ Office Tracker  │    │   Integration   │    │ External System │
│                 │◄──►│    Layer        │◄──►│                 │
│ - User requests │    │ - Auth handling │    │ - Third-party   │
│ - Data display  │    │ - Rate limiting │    │   API           │
│ - Error handling│    │ - Caching       │    │ - Data source   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Data Flow
1. **Inbound**: How data flows from external system to us
2. **Outbound**: How data flows from us to external system  
3. **Synchronization**: How we keep data in sync
4. **Conflict Resolution**: How we handle data conflicts

## Implementation Strategy

### Phase 1: Connection Setup
- API credentials and authentication
- Basic connectivity testing
- Error handling framework
- Logging and monitoring

### Phase 2: Core Integration
- Primary data synchronization
- User interface integration
- Basic error handling
- Initial testing

### Phase 3: Advanced Features
- Real-time sync (if applicable)
- Advanced error recovery
- Performance optimization
- Admin configuration

### Phase 4: Production Readiness
- Security hardening
- Performance tuning
- Monitoring and alerting
- Documentation

## Error Handling & Resilience

### Failure Scenarios
- **Network Failures**: Connection timeouts, DNS issues
- **Authentication Failures**: Invalid credentials, expired tokens
- **Rate Limiting**: API quota exceeded
- **Data Issues**: Malformed responses, validation errors

### Resilience Strategies
- **Retry Logic**: Exponential backoff for transient failures
- **Circuit Breaker**: Prevent cascading failures
- **Fallback**: Graceful degradation when service unavailable
- **Caching**: Reduce dependency on external service

### Monitoring Plan
- **Health Checks**: Regular API connectivity tests
- **Performance Metrics**: Response times, success rates
- **Error Tracking**: Failed requests, error categorization
- **Alerting**: Notification for service degradation

## Security Considerations

### Data Protection
- **Encryption**: Data encryption in transit and at rest
- **Access Control**: Who can access integrated data
- **Audit Logging**: Track all integration activities
- **Data Retention**: How long we keep external data

### Compliance Requirements
- [ ] GDPR compliance for EU data
- [ ] SOC2 requirements for business data
- [ ] Industry-specific regulations
- [ ] Internal security policies

## Testing Strategy

### Integration Testing
- **API Contract Testing**: Verify API behavior matches docs
- **Error Scenario Testing**: Test all failure modes
- **Performance Testing**: Load testing with realistic data
- **Security Testing**: Authentication and authorization

### Test Environment
- **Sandbox Setup**: Use external system's test environment
- **Test Data**: Realistic but safe test data
- **Mock Services**: Fallback for testing when external service unavailable

---

*This epic integrates Office Tracker with [External System] to provide enhanced functionality and user value.*
```

## Epic Creation Workflow

### Step 1: Epic Creation

```bash
# Create new epic using CCPM
/pm:prd-new [epic-name]
# Generates: .claude/prds/[epic-name].md

# Parse PRD into technical epic  
/pm:prd-parse [epic-name]
# Generates: .claude/epics/[epic-name]/epic.md
```

### Step 2: Epic Refinement

1. **Review and Refine**: Edit the generated epic with specific details
2. **Stakeholder Review**: Get approval from product owner and tech leads
3. **Risk Assessment**: Identify and document potential risks
4. **Resource Planning**: Confirm team availability and skills

### Step 3: Task Decomposition

```bash
# Break epic into actionable tasks
/pm:epic-decompose [epic-name]
# Generates: 001.md, 002.md, 003.md... task files
```

### Step 4: GitHub Sync

```bash
# Sync epic and tasks to GitHub issues
/pm:epic-sync [epic-name]
# Creates GitHub issues with proper relationships
# Updates local files with GitHub issue numbers
```

## Epic Quality Checklist

### Business Requirements
- [ ] Clear problem statement and business value
- [ ] Measurable success criteria
- [ ] User stories with acceptance criteria
- [ ] Stakeholder sign-off

### Technical Specifications
- [ ] Architecture diagram and impact analysis
- [ ] Database schema changes documented
- [ ] API endpoints defined
- [ ] Performance requirements specified

### Implementation Planning
- [ ] SPARC phases planned with timelines
- [ ] Dependencies identified and managed
- [ ] Risks assessed with mitigation strategies
- [ ] Testing strategy comprehensive

### Quality Assurance
- [ ] Definition of Done clearly stated
- [ ] Test coverage requirements specified
- [ ] Security considerations addressed
- [ ] Documentation plan included

Following these epic templates ensures systematic, well-planned development that aligns with business objectives and technical excellence standards.