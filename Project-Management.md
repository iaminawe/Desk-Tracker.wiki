# Project Management Guide

## Epic > Ticket > Task Model

### Hierarchy Overview

```
📦 Epic (Feature/Initiative)
  └── 🎫 Ticket (User Story)
      └── ✅ Task (Implementation Unit)
```

## Epic Structure

### Definition
An **Epic** represents a large feature or initiative that delivers significant value. Epics typically span multiple sprints.

### Epic Template
```markdown
# Epic: [Feature Name]

## Business Value
[Describe the business value and user impact]

## Success Criteria
- [ ] Metric 1: [Measurable outcome]
- [ ] Metric 2: [Measurable outcome]
- [ ] Metric 3: [Measurable outcome]

## Technical Overview
[High-level technical approach]

## Dependencies
- [List any dependencies on other epics/systems]

## Risks & Mitigations
- Risk: [Description] → Mitigation: [Strategy]

## Tickets
- [ ] TICKET-001: [User Story 1]
- [ ] TICKET-002: [User Story 2]
- [ ] TICKET-003: [User Story 3]

## Timeline
- Start: [Date]
- Target: [Date]
- Status: [Planning/In Progress/Complete]
```

### Epic Labels
- `epic` - Main epic identifier
- `priority:high/medium/low` - Business priority
- `size:xl/l/m` - Effort estimation
- `quarter:q1/q2/q3/q4` - Planning quarter

## Ticket Structure

### Definition
A **Ticket** represents a user story or feature that delivers value within an epic. Tickets should be completable within a sprint.

### Ticket Template
```markdown
# Ticket: [User Story Title]

## User Story
As a [user type]
I want to [action/feature]
So that [benefit/value]

## Acceptance Criteria
- [ ] Given [context], when [action], then [outcome]
- [ ] Given [context], when [action], then [outcome]
- [ ] Given [context], when [action], then [outcome]

## Technical Details
- **Component**: [Frontend/Backend/Database/API]
- **Affected Files**: [List key files]
- **API Endpoints**: [If applicable]
- **Database Changes**: [If applicable]

## Tasks
- [ ] TASK-001: [Implementation task]
- [ ] TASK-002: [Testing task]
- [ ] TASK-003: [Documentation task]

## Definition of Done
- [ ] Code implemented and reviewed
- [ ] Unit tests written and passing
- [ ] Integration tests passing
- [ ] Documentation updated
- [ ] Deployed to staging

## Estimates
- **Story Points**: [1/2/3/5/8/13]
- **Sprint**: [Sprint number]
```

### Ticket Labels
- `ticket` - Ticket identifier
- `epic:[epic-name]` - Parent epic
- `type:feature/bug/enhancement` - Ticket type
- `component:frontend/backend/database` - Technical area
- `status:ready/in-progress/review/done` - Current status

## Task Structure

### Definition
A **Task** is the smallest unit of work, representing a specific implementation, test, or documentation activity.

### Task Template
```markdown
# Task: [Specific Action]

## Description
[Clear, concise description of what needs to be done]

## Implementation Details
- [ ] Step 1: [Specific action]
- [ ] Step 2: [Specific action]
- [ ] Step 3: [Specific action]

## SPARC Phase
- Phase: [S/P/A/R/C]
- Focus: [What aspect of the phase]

## Success Criteria
- [ ] [Specific measurable outcome]
- [ ] [Specific measurable outcome]

## Dependencies
- Depends on: [TASK-XXX]
- Blocks: [TASK-YYY]

## Time Estimate
- Hours: [1-8]
- Complexity: [simple/medium/complex]
```

### Task Labels
- `task` - Task identifier
- `ticket:[ticket-id]` - Parent ticket
- `sparc:s/p/a/r/c` - SPARC phase
- `effort:xs/s/m/l` - Effort size
- `parallel` - Can be done in parallel

## GitHub Project Board Setup

### Board Columns

1. **📋 Backlog**
   - All unstarted epics, tickets, and tasks
   - Prioritized top to bottom

2. **🎯 Ready**
   - Items with all dependencies met
   - Fully specified and estimated

3. **🚀 Sprint**
   - Current sprint items
   - Limited by team capacity

4. **💻 In Progress**
   - Actively being worked on
   - Assigned to developer

5. **👀 Review**
   - Code complete, in review
   - Tests passing

6. **✅ Done**
   - Meets definition of done
   - Deployed or ready to deploy

### Automation Rules

```yaml
Project Automation:
  - When issue created → Add to Backlog
  - When issue assigned → Move to In Progress
  - When PR linked → Move to Review
  - When PR merged → Move to Done
  - When issue closed → Archive after 2 weeks
```

## Workflow Commands

### Create New Epic
```bash
# Using CCPM
/pm:prd-new [feature-name]
/pm:prd-parse [feature-name]
/pm:epic-decompose [feature-name]
/pm:epic-sync [feature-name]
```

### Work on Ticket
```bash
# Start work
/pm:issue-start [issue-number]

# Update progress
/pm:issue-sync [issue-number]

# Complete ticket
/pm:issue-close [issue-number]
```

### Project Status
```bash
# Overall status
/pm:status

# Epic progress
/pm:epic-status [feature-name]

# Daily standup
/pm:standup
```

## Metrics & Reporting

### Velocity Metrics
- **Sprint Velocity**: Story points completed per sprint
- **Epic Burndown**: Progress toward epic completion
- **Cycle Time**: Time from start to done
- **Lead Time**: Time from creation to done

### Quality Metrics
- **Defect Rate**: Bugs per story point
- **Test Coverage**: % of code covered
- **Review Time**: Average PR review time
- **Rework Rate**: % of tickets requiring fixes

### Team Health
- **WIP Limit**: Items in progress per developer
- **Blocked Items**: Number and duration
- **Sprint Completion**: % of committed items done
- **Estimation Accuracy**: Actual vs estimated

## Best Practices

### Epic Management
- ✅ Keep epics under 3 months duration
- ✅ Define clear success metrics
- ✅ Break down into 5-10 tickets
- ✅ Regular epic reviews and updates

### Ticket Writing
- ✅ User-focused story format
- ✅ Clear acceptance criteria
- ✅ Testable requirements
- ✅ Include technical context
- ✅ Size appropriately (3-5 days max)

### Task Breakdown
- ✅ Tasks under 8 hours
- ✅ Single responsibility
- ✅ Clear dependencies
- ✅ Parallel where possible
- ✅ Link to SPARC phase

### Board Hygiene
- ✅ Daily board updates
- ✅ WIP limits enforced
- ✅ Regular backlog grooming
- ✅ Sprint retrospectives
- ✅ Archive completed items

## Templates Library

### Quick Templates

**Feature Epic**
```bash
/pm:prd-new feature-[name]
# Generates full epic with tickets
```

**Bug Fix Ticket**
```markdown
# Bug: [Description]
## Steps to Reproduce
## Expected vs Actual
## Root Cause
## Fix Approach
```

**Tech Debt Ticket**
```markdown
# Tech Debt: [Area]
## Current State
## Desired State
## Benefits
## Implementation Plan
```

**Research Spike**
```markdown
# Spike: [Question to Answer]
## Goals
## Approach
## Time Box: [Hours]
## Deliverables
```

---
*Part of the Office Tracker Project Management Documentation*