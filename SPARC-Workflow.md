# SPARC Workflow Guide

Comprehensive guide to the SPARC methodology for structured, high-quality development in the Office Tracker project.

## SPARC Overview

**SPARC** is our core development methodology that ensures systematic, thoughtful development:

- **S** - **Specification**: Define requirements and acceptance criteria
- **P** - **Pseudocode**: Design algorithms and data structures  
- **A** - **Architecture**: Plan system design and integration
- **R** - **Refinement**: Iterative improvement and optimization
- **C** - **Code**: Implementation with comprehensive tests

## SPARC Phase Details

### Phase S: Specification (Divergent Thinking)

**Goal**: Clear, comprehensive requirements definition

**Activities**:
- Analyze user stories and acceptance criteria
- Define functional and non-functional requirements
- Identify constraints and assumptions
- Establish success metrics
- Document edge cases and error scenarios

**Deliverables**:
```markdown
## Specification Document

### Requirements
- **Functional**: What the system must do
- **Non-functional**: Performance, security, usability
- **Constraints**: Technology, time, resource limitations

### Acceptance Criteria
- [ ] Specific, measurable criteria
- [ ] User experience requirements
- [ ] Error handling requirements

### Success Metrics
- Performance benchmarks
- User satisfaction targets
- Quality gates
```

**Example - Add Real-time Notifications**:
```markdown
### Requirements
- **Functional**: Users receive instant notifications for booking changes
- **Non-functional**: <100ms notification delivery, 99.9% uptime
- **Constraints**: Must work with existing Next.js architecture

### Acceptance Criteria
- [ ] Users receive notifications within 100ms of events
- [ ] Notifications persist if user is offline
- [ ] Users can customize notification preferences
- [ ] System handles 1000+ concurrent users
```

### Phase P: Pseudocode (Systems Thinking)

**Goal**: Algorithm design and data structure planning

**Activities**:
- Design core algorithms
- Plan data structures and models
- Define function signatures and interfaces
- Map data flow and transformations
- Identify reusable components

**Deliverables**:
```
## Pseudocode Design

### Core Algorithm
```
FUNCTION handleBookingNotification(booking)
  1. Validate booking data
  2. Determine affected users
  3. Create notification payload
  4. Queue notification for delivery
  5. Track delivery status
  6. Handle delivery failures
END FUNCTION
```

### Data Structures
```typescript
interface NotificationEvent {
  id: string
  type: 'booking_created' | 'booking_cancelled' | 'booking_updated'
  userId: string
  payload: BookingData
  timestamp: Date
  delivered: boolean
}
```

### Example - Real-time Notifications Pseudocode**:
```
## WebSocket Connection Management
FUNCTION initializeWebSocket(userId)
  1. Create WebSocket connection
  2. Authenticate user session
  3. Subscribe to user-specific channels
  4. Set up heartbeat mechanism
  5. Handle connection errors and reconnection
END

## Event Processing Pipeline  
FUNCTION processBookingEvent(event)
  1. Validate event structure
  2. Determine notification recipients
  3. Transform event to notification format
  4. Queue notification with priority
  5. Track processing metrics
END
```

### Phase A: Architecture (Systems + Critical Thinking)

**Goal**: System design and integration planning

**Activities**:
- Design system architecture
- Define API contracts and interfaces  
- Plan database schema changes
- Design integration points
- Consider scalability and maintainability
- Plan error handling and recovery

**Deliverables**:
```markdown
## Architecture Design

### System Components
- WebSocket server for real-time connections
- Event queue for notification processing
- Database models for notification persistence
- Client-side notification display system

### API Contracts
```typescript
// WebSocket Events
interface NotificationWebSocketEvents {
  'notification:send': (data: NotificationPayload) => void
  'notification:ack': (notificationId: string) => void  
  'connection:heartbeat': () => void
}

// REST Endpoints
POST /api/notifications/preferences
GET /api/notifications/history
DELETE /api/notifications/:id
```

### Database Schema
```sql
CREATE TABLE notifications (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  type VARCHAR(50) NOT NULL,
  title VARCHAR(255) NOT NULL,
  message TEXT,
  data JSONB,
  read BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_notifications_user_unread 
ON notifications(user_id) WHERE read = false;
```

### Integration Points
- Next.js API routes for REST endpoints
- WebSocket integration with existing auth
- Real-time updates for booking system
- Email fallback for critical notifications
```

### Phase R: Refinement (Critical + Convergent Thinking)

**Goal**: Optimization and quality assurance

**Activities**:
- Performance optimization
- Security review
- Error handling improvement
- Code review and refactoring
- Test coverage analysis
- Documentation updates

**Focus Areas**:
- **Performance**: Identify bottlenecks, optimize algorithms
- **Security**: Validate input, secure connections, rate limiting
- **Reliability**: Error recovery, graceful degradation
- **Maintainability**: Clean code, documentation, tests
- **Scalability**: Connection pooling, load balancing

**Deliverables**:
```markdown
## Refinement Report

### Performance Optimizations
- Connection pooling for WebSocket management
- Event batching to reduce notification spam
- Efficient database indexing for user lookups
- Client-side notification deduplication

### Security Enhancements  
- WebSocket authentication validation
- Rate limiting for notification endpoints
- Input sanitization for notification content
- CSRF protection for API endpoints

### Error Handling
- WebSocket reconnection with exponential backoff
- Notification delivery retry mechanism
- Graceful fallback to polling if WebSocket fails
- User-friendly error messages

### Quality Assurance
- 100% test coverage for notification logic
- Performance benchmarks for delivery times
- Security audit for WebSocket implementation
- Load testing for concurrent connections
```

### Phase C: Code (Convergent Thinking + Parallel Execution)

**Goal**: High-quality implementation with comprehensive tests

**Activities**:
- Implement code following specifications
- Write comprehensive tests (unit, integration, E2E)
- Ensure code quality and standards compliance
- Document code and APIs
- Conduct code review

**Implementation Patterns**:
```typescript
// Clean, well-documented implementation
export class NotificationService {
  /**
   * Send real-time notification to user
   * @param userId - Target user identifier
   * @param notification - Notification payload
   * @throws {NotificationError} When delivery fails
   */
  async sendNotification(
    userId: string, 
    notification: NotificationPayload
  ): Promise<NotificationResult> {
    // Input validation
    this.validateNotificationPayload(notification);
    
    // Business logic
    const result = await this.deliverNotification(userId, notification);
    
    // Error handling
    if (!result.success) {
      await this.handleDeliveryFailure(userId, notification, result.error);
    }
    
    return result;
  }
}
```

**Test Implementation**:
```typescript
describe('NotificationService', () => {
  it('should deliver notification within 100ms', async () => {
    const startTime = Date.now();
    const result = await notificationService.sendNotification(userId, mockNotification);
    const deliveryTime = Date.now() - startTime;
    
    expect(result.success).toBe(true);
    expect(deliveryTime).toBeLessThan(100);
  });
  
  it('should handle offline users gracefully', async () => {
    mockWebSocketManager.setUserOffline(userId);
    
    const result = await notificationService.sendNotification(userId, mockNotification);
    
    expect(result.queued).toBe(true);
    expect(result.fallbackMethod).toBe('email');
  });
});
```

## SPARC Workflow Integration

### With Project Management

```bash
# 1. Start SPARC workflow for GitHub issue
/pm:issue-start 123

# This automatically executes:
# S - Load requirements from PRD/epic
# P - Generate pseudocode design  
# A - Plan architecture integration
# R - Optimize and refine approach
# C - Implement with comprehensive tests

# 2. Track progress through SPARC phases
/pm:issue-sync 123  # Updates GitHub with SPARC progress
```

### With Claude Flow Swarm Orchestration

```bash
# Initialize SPARC-optimized swarm
mcp__ruv-swarm__swarm_init topology=hierarchical maxAgents=10 strategy=adaptive

# Spawn specialized agents for each SPARC phase
mcp__ruv-swarm__agent_spawn type=analyst name=SpecAgent      # S - Specification
mcp__ruv-swarm__agent_spawn type=architect name=PseudoAgent   # P - Pseudocode  
mcp__ruv-swarm__agent_spawn type=architect name=ArchAgent     # A - Architecture
mcp__ruv-swarm__agent_spawn type=optimizer name=RefineAgent   # R - Refinement
mcp__ruv-swarm__agent_spawn type=coder name=CodeAgent         # C - Code

# Execute SPARC workflow
mcp__claude-flow__sparc_mode mode=dev task_description="Add real-time notifications"
mcp__ruv-swarm__task_orchestrate task="Execute SPARC phases" strategy=sequential
```

## SPARC Best Practices

### Documentation Standards

Each SPARC phase should produce clear documentation:

```markdown
# Feature: Real-time Notifications

## S - Specification ✅
- Requirements defined in PRD
- Acceptance criteria documented
- Edge cases identified

## P - Pseudocode ✅  
- Core algorithms designed
- Data structures planned
- Function interfaces defined

## A - Architecture ✅
- System components mapped
- API contracts specified  
- Database schema designed

## R - Refinement ✅
- Performance optimized
- Security reviewed
- Error handling improved

## C - Code ✅
- Implementation complete
- Tests passing (100% coverage)
- Code reviewed and approved
```

### Quality Gates

Each SPARC phase has specific quality gates:

**Specification Gate**:
- [ ] Requirements are clear and testable
- [ ] Acceptance criteria are specific
- [ ] Success metrics are defined

**Pseudocode Gate**:
- [ ] Algorithms are logically sound
- [ ] Data structures are appropriate
- [ ] Interfaces are well-defined

**Architecture Gate**:
- [ ] System design is scalable
- [ ] Integration points are defined
- [ ] Security is considered

**Refinement Gate**:
- [ ] Performance is optimized
- [ ] Error handling is comprehensive
- [ ] Code quality is high

**Code Gate**:
- [ ] Implementation matches design
- [ ] Tests provide full coverage
- [ ] Documentation is complete

### Cognitive Pattern Matching

Match cognitive patterns to SPARC phases:

- **S (Specification)**: **Divergent thinking** - Explore all requirements
- **P (Pseudocode)**: **Systems thinking** - Design holistic solutions
- **A (Architecture)**: **Critical + Systems** - Evaluate design decisions
- **R (Refinement)**: **Critical + Convergent** - Optimize and improve
- **C (Code)**: **Convergent thinking** - Focus on implementation

### Parallel SPARC Execution

For complex features, run SPARC phases in parallel:

```bash
# Start multiple SPARC workflows simultaneously
mcp__claude-flow__sparc_mode mode=dev task_description="WebSocket server" &
mcp__claude-flow__sparc_mode mode=dev task_description="Notification UI" &  
mcp__claude-flow__sparc_mode mode=dev task_description="Event processing" &

# Coordinate integration in Architecture phase
mcp__ruv-swarm__task_orchestrate task="Integrate notification components" strategy=adaptive
```

## Common SPARC Patterns

### Bug Fix SPARC (Focused)

```markdown
S - SPECIFICATION (5 min):
  - Reproduce bug
  - Define fix criteria
  - Identify affected systems

P - PSEUDOCODE (10 min):  
  - Design fix approach
  - Consider edge cases
  - Plan testing strategy

R - REFINEMENT (15 min):
  - Validate fix doesn't break functionality
  - Optimize solution
  - Review security implications

C - CODE (30 min):
  - Implement fix
  - Add regression tests
  - Update documentation
```

### Feature Enhancement SPARC (Full)

```markdown
S - SPECIFICATION (1 hour):
  - Analyze enhancement request
  - Define detailed requirements
  - Create acceptance criteria

P - PSEUDOCODE (2 hours):
  - Design new algorithms
  - Plan data transformations
  - Define component interfaces

A - ARCHITECTURE (2 hours):
  - Plan system integration  
  - Design API changes
  - Consider database impacts

R - REFINEMENT (1 hour):
  - Optimize performance
  - Review security
  - Plan deployment strategy

C - CODE (4-8 hours):
  - Implement features
  - Write comprehensive tests
  - Update documentation
```

### Performance Optimization SPARC

```markdown
S - SPECIFICATION:
  - Define performance targets
  - Identify bottlenecks
  - Set measurement criteria

A - ARCHITECTURE:
  - Design optimization strategy
  - Plan caching layers
  - Consider scaling options

R - REFINEMENT (Primary Focus):
  - Profile application performance
  - Optimize database queries
  - Implement caching strategies
  - A/B test improvements

C - CODE:
  - Implement optimizations
  - Add performance tests
  - Document improvements
```

## SPARC Anti-patterns to Avoid

### ❌ Specification Anti-patterns
- Vague, untestable requirements
- Missing error scenarios
- Undefined success criteria
- Scope creep without re-evaluation

### ❌ Pseudocode Anti-patterns  
- Implementation details in pseudocode
- Missing error handling logic
- Undefined data structures
- Algorithms without complexity analysis

### ❌ Architecture Anti-patterns
- Over-engineering simple solutions
- Ignoring existing system patterns
- Missing integration points
- Security as an afterthought

### ❌ Refinement Anti-patterns
- Skipping performance analysis
- Inadequate error handling
- Missing edge case testing
- No rollback planning

### ❌ Code Anti-patterns
- Implementation without tests
- Ignoring established patterns
- Missing documentation
- Code that doesn't match design

## SPARC Success Metrics

### Development Quality
- **Requirements Traceability**: Every line of code traces to requirements
- **Design Consistency**: Implementation matches architecture
- **Test Coverage**: >95% coverage for critical paths
- **Documentation**: Self-documenting code with clear comments

### Development Velocity
- **Specification Time**: 10-20% of total development time
- **Architecture Time**: 15-25% of total development time  
- **Refinement Time**: 10-15% of total development time
- **Coding Time**: 50-65% of total development time

### Quality Outcomes
- **Bug Rate**: <5% post-deployment issues
- **Performance**: All performance targets met
- **Security**: Security review passed
- **Maintainability**: Code complexity within acceptable bounds

The SPARC methodology ensures systematic, high-quality development that produces maintainable, scalable, and robust code for the Office Tracker project.