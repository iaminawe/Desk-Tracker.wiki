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

### Topology Types

#### Hierarchical (Recommended for SPARC)
```bash
mcp__ruv-swarm__swarm_init topology=hierarchical maxAgents=10 strategy=adaptive
```
- Best for: Phase coordination, complex features
- Structure: Tree-like with coordinator at top
- Use when: Building new features, major refactoring

#### Mesh
```bash
mcp__ruv-swarm__swarm_init topology=mesh maxAgents=8 strategy=balanced
```
- Best for: Peer-to-peer collaboration
- Structure: Fully connected agents
- Use when: Code reviews, collaborative debugging

#### Star
```bash
mcp__ruv-swarm__swarm_init topology=star maxAgents=5 strategy=specialized
```
- Best for: Centralized coordination
- Structure: Central hub with radiating agents
- Use when: Simple tasks, quick fixes

## Workflow Examples

### Feature Development
```yaml
1. Initialize SPARC swarm:
   mcp__ruv-swarm__swarm_init topology=hierarchical maxAgents=10

2. Specification Phase:
   /pm:prd-new [feature-name]
   Spawn: SpecAnalyst agent

3. Pseudocode Phase:
   /pm:prd-parse [feature-name]
   Spawn: PseudoDesigner agent

4. Architecture Phase:
   /pm:epic-decompose [feature-name]
   Spawn: SystemArchitect agent

5. Refinement Phase:
   Spawn: Refiner agent
   Run performance benchmarks

6. Code Phase:
   /pm:epic-sync [feature-name]
   Spawn: Parallel coder swarm
   Execute with tests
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