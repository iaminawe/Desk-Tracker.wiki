# Development Methodology

## SPARC-Driven Development with Swarm Orchestration

### Overview

The Office Tracker project follows the **SPARC methodology** enhanced with **Claude Flow** swarm orchestration for efficient, high-quality development.

## SPARC Phases

### S - Specification (Divergent Thinking)
**Goal**: Define clear requirements and acceptance criteria

**Activities**:
- Gather user requirements
- Define acceptance criteria
- Create user stories
- Document edge cases

**Agents Used**:
```bash
mcp__ruv-swarm__agent_spawn type=analyst name=SpecAnalyst capabilities=["requirements","user-stories"]
```

**Deliverables**:
- Product Requirements Document (PRD)
- User stories with acceptance criteria
- Technical requirements

### P - Pseudocode (Systems Thinking)
**Goal**: Design algorithms and data structures

**Activities**:
- Algorithm design
- Data structure planning
- Flow diagrams
- Logic documentation

**Agents Used**:
```bash
mcp__ruv-swarm__agent_spawn type=architect name=PseudoDesigner capabilities=["algorithms","data-structures"]
```

**Deliverables**:
- Pseudocode documentation
- Algorithm specifications
- Data flow diagrams

### A - Architecture (Systems + Critical Thinking)
**Goal**: Plan system design and integration

**Activities**:
- System design
- API contract definition
- Integration planning
- Component architecture

**Agents Used**:
```bash
mcp__ruv-swarm__agent_spawn type=architect name=SystemArchitect capabilities=["design-patterns","integration"]
```

**Deliverables**:
- Architecture diagrams
- API specifications
- Integration documentation
- Component interfaces

### R - Refinement (Critical + Convergent Thinking)
**Goal**: Iterative improvement and optimization

**Activities**:
- Performance optimization
- Code review
- Security analysis
- Edge case handling

**Agents Used**:
```bash
mcp__ruv-swarm__agent_spawn type=optimizer name=Refiner capabilities=["performance","code-quality"]
```

**Deliverables**:
- Optimized designs
- Performance benchmarks
- Security review
- Refined specifications

### C - Code (Convergent Thinking + Parallel Execution)
**Goal**: Implementation with comprehensive testing

**Activities**:
- Code implementation
- Unit testing
- Integration testing
- Documentation

**Agents Used**:
```bash
mcp__ruv-swarm__agent_spawn type=coder name=SPARCCoder capabilities=["typescript","testing"]
mcp__ruv-swarm__task_orchestrate task="Implement from pseudocode" strategy=adaptive
```

**Deliverables**:
- Production code
- Test suites
- Documentation
- Deployment artifacts

## Swarm Orchestration

> **For comprehensive swarm orchestration details, see the dedicated [Swarm Orchestration](Swarm-Orchestration) guide.**

### Quick Reference: Topology Selection

#### Hierarchical (Recommended for SPARC)
```bash
mcp__ruv-swarm__swarm_init topology=hierarchical maxAgents=10 strategy=adaptive
```
- **Best for**: Phase coordination, complex features, epic execution
- **Structure**: Tree-like with coordinator managing sub-agents
- **Use when**: Building new features, major refactoring, SPARC workflow

#### Mesh (Peer Collaboration)
```bash
mcp__ruv-swarm__swarm_init topology=mesh maxAgents=8 strategy=balanced
```
- **Best for**: Peer-to-peer collaboration, consensus building
- **Structure**: Fully connected agents with equal authority
- **Use when**: Code reviews, collaborative debugging, architecture decisions

#### Star (Simple Coordination)
```bash
mcp__ruv-swarm__swarm_init topology=star maxAgents=5 strategy=specialized
```
- **Best for**: Centralized coordination, quick tasks
- **Structure**: Central hub with specialized radiating agents
- **Use when**: Simple tasks, bug fixes, focused improvements

#### Ring (Sequential Processing)
```bash
mcp__ruv-swarm__swarm_init topology=ring maxAgents=6 strategy=sequential
```
- **Best for**: Pipeline processing, ordered workflows
- **Structure**: Circular chain of agents
- **Use when**: Multi-stage builds, validation chains, CI/CD

## Workflow Examples

### Feature Development (Full SPARC + Swarm)
```yaml
1. Initialize SPARC swarm:
   mcp__ruv-swarm__swarm_init topology=hierarchical maxAgents=10
   mcp__ruv-swarm__agent_spawn type=coordinator name=SPARCCoord

2. Specification Phase:
   /pm:prd-new [feature-name]
   mcp__ruv-swarm__agent_spawn type=analyst name=SpecAnalyst
   mcp__ruv-swarm__agent_spawn type=analyst name=EdgeCaseAnalyst
   mcp__ruv-swarm__task_orchestrate task="Define specifications" strategy=adaptive

3. Pseudocode Phase:
   /pm:prd-parse [feature-name]
   mcp__ruv-swarm__agent_spawn type=architect name=PseudoDesigner
   mcp__ruv-swarm__task_orchestrate task="Design algorithms" strategy=sequential

4. Architecture Phase:
   /pm:epic-decompose [feature-name]
   mcp__ruv-swarm__agent_spawn type=architect name=SystemArchitect
   mcp__ruv-swarm__agent_spawn type=architect name=APIDesigner
   mcp__ruv-swarm__task_orchestrate task="Design architecture" strategy=balanced

5. Refinement Phase:
   mcp__ruv-swarm__agent_spawn type=optimizer name=PerfOptimizer
   mcp__ruv-swarm__agent_spawn type=optimizer name=SecurityAuditor
   mcp__ruv-swarm__benchmark_run type=all iterations=10
   mcp__ruv-swarm__task_orchestrate task="Optimize design" strategy=parallel

6. Code Phase:
   /pm:epic-sync [feature-name]
   mcp__ruv-swarm__agent_spawn type=coder name=BackendDev capabilities=["nodejs","prisma"]
   mcp__ruv-swarm__agent_spawn type=coder name=FrontendDev capabilities=["react","nextjs"]
   mcp__ruv-swarm__agent_spawn type=coder name=TestDev capabilities=["playwright","jest"]
   mcp__ruv-swarm__task_orchestrate task="Implement with tests" strategy=parallel
   
7. Validation:
   mcp__ruv-swarm__task_status detailed=true
   mcp__ruv-swarm__task_results format=detailed
```

### Bug Fix
```yaml
1. Quick swarm init:
   mcp__ruv-swarm__swarm_init topology=star maxAgents=3

2. Specification:
   Analyze bug report
   Define fix criteria

3. Skip to Refinement:
   Validate fix approach

4. Code:
   Implement fix with regression test
```

### Performance Optimization
```yaml
1. Performance swarm:
   mcp__ruv-swarm__swarm_init topology=mesh maxAgents=8

2. Specification:
   Define performance targets

3. Architecture:
   Design optimization strategy

4. Refinement (Main focus):
   Run benchmarks
   Parallel optimization attempts
   A/B testing

5. Code:
   Implement optimizations
```

## Best Practices

### Do's
- ✅ Always complete all SPARC phases for features
- ✅ Use appropriate swarm topology for task type
- ✅ Document decisions at each phase
- ✅ Run tests in parallel during Code phase
- ✅ Use specialized agents for each phase

### Don'ts
- ❌ Skip phases (except for simple bug fixes)
- ❌ Mix concerns between phases
- ❌ Over-engineer in early phases
- ❌ Implement without specifications
- ❌ Deploy without refinement phase

## Metrics & Monitoring

### Phase Metrics
- **Specification**: Requirements coverage %
- **Pseudocode**: Algorithm complexity score
- **Architecture**: Integration points count
- **Refinement**: Performance improvement %
- **Code**: Test coverage %, build success rate

### Swarm Performance
```bash
# Monitor swarm health
mcp__ruv-swarm__swarm_monitor

# Check agent metrics
mcp__ruv-swarm__agent_metrics

# View memory usage
mcp__ruv-swarm__memory_usage
```

## Troubleshooting

### Common Issues

**Issue**: Swarm agents not coordinating
```bash
# Solution: Check and restart coordination
mcp__claude-flow__coordination_sync
mcp__ruv-swarm__swarm_status
```

**Issue**: Phase taking too long
```bash
# Solution: Scale swarm
mcp__ruv-swarm__swarm_scale targetSize=15
```

**Issue**: Memory efficiency low
```bash
# Solution: Optimize topology
mcp__claude-flow__topology_optimize
```

---
*Part of the Office Tracker Development Documentation*