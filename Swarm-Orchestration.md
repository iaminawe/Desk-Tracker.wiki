# Swarm Orchestration Guide

## Overview

Swarm orchestration is the core execution engine that powers SPARC development methodology. It enables parallel execution, intelligent agent coordination, and autonomous task completion through Claude Flow and ruv-swarm integration.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    SPARC Methodology                      │
│  Specification → Pseudocode → Architecture → Refine → Code│
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                  Swarm Orchestration                      │
│         Topology Selection → Agent Spawning               │
│              ↓                    ↓                       │
│      Task Distribution → Parallel Execution               │
│              ↓                    ↓                       │
│       Coordination Sync → Result Aggregation              │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                   GitHub Integration                      │
│       Issue Updates → PR Creation → Merge                 │
└─────────────────────────────────────────────────────────┘
```

## Swarm Topologies

### 1. Hierarchical Topology (Recommended for SPARC)

```bash
mcp__ruv-swarm__swarm_init topology=hierarchical maxAgents=10 strategy=adaptive
```

**Structure:**
```
      Coordinator
          │
    ┌─────┼─────┐
    │     │     │
 Agent1 Agent2 Agent3
    │     │     │
  Sub1  Sub2  Sub3
```

**Best For:**
- Complex feature development
- SPARC phase coordination
- Epic decomposition
- Multi-layer task dependencies

**Use Cases:**
- Full feature implementation
- Major refactoring projects
- System architecture changes
- Cross-module integrations

### 2. Mesh Topology (Peer-to-Peer)

```bash
mcp__ruv-swarm__swarm_init topology=mesh maxAgents=8 strategy=balanced
```

**Structure:**
```
   Agent1 ←→ Agent2
      ↕   ✕   ↕
   Agent3 ←→ Agent4
```

**Best For:**
- Collaborative tasks
- Code reviews
- Consensus building
- Knowledge sharing

**Use Cases:**
- Team code reviews
- Architecture decisions
- Performance optimization
- Security audits

### 3. Star Topology (Centralized)

```bash
mcp__ruv-swarm__swarm_init topology=star maxAgents=5 strategy=specialized
```

**Structure:**
```
     Agent2
        ↑
Agent1←Hub→Agent3
        ↓
     Agent4
```

**Best For:**
- Simple coordinated tasks
- Quick fixes
- Single-point orchestration
- Resource-constrained environments

**Use Cases:**
- Bug fixes
- Small enhancements
- Documentation updates
- Configuration changes

### 4. Ring Topology (Sequential)

```bash
mcp__ruv-swarm__swarm_init topology=ring maxAgents=6 strategy=sequential
```

**Structure:**
```
Agent1 → Agent2
   ↑        ↓
Agent4 ← Agent3
```

**Best For:**
- Pipeline processing
- Sequential workflows
- Validation chains
- Step-by-step processes

**Use Cases:**
- CI/CD pipelines
- Data processing workflows
- Multi-stage builds
- Progressive enhancement

## Agent Types & Specializations

### Core Agent Types

#### 1. Coordinator Agent
```bash
mcp__ruv-swarm__agent_spawn type=coordinator name=MainCoord capabilities=["orchestration","delegation"]
```
- Manages task distribution
- Monitors progress
- Aggregates results
- Handles dependencies

#### 2. Analyst Agent
```bash
mcp__ruv-swarm__agent_spawn type=analyst name=SpecAnalyst capabilities=["requirements","user-stories"]
```
- Requirements gathering
- User story creation
- Acceptance criteria definition
- Edge case identification

#### 3. Architect Agent
```bash
mcp__ruv-swarm__agent_spawn type=architect name=SystemArch capabilities=["design-patterns","integration"]
```
- System design
- API contracts
- Component architecture
- Integration planning

#### 4. Coder Agent
```bash
mcp__ruv-swarm__agent_spawn type=coder name=FeatureDev capabilities=["typescript","react","testing"]
```
- Code implementation
- Unit test creation
- Integration testing
- Documentation

#### 5. Optimizer Agent
```bash
mcp__ruv-swarm__agent_spawn type=optimizer name=PerfOpt capabilities=["performance","scalability"]
```
- Performance analysis
- Bottleneck identification
- Optimization strategies
- Benchmark execution

### Specialized Agents

#### File Analyzer
```bash
Task subagent_type=file-analyzer prompt="Analyze build logs and extract key errors"
```
- Log file analysis
- Error extraction
- Pattern recognition
- Summary generation

#### Code Analyzer
```bash
Task subagent_type=code-analyzer prompt="Trace authentication flow and identify vulnerabilities"
```
- Code flow analysis
- Security scanning
- Dependency tracking
- Vulnerability detection

#### Test Runner
```bash
Task subagent_type=test-runner prompt="Execute E2E tests and analyze failures"
```
- Test execution
- Failure analysis
- Coverage reporting
- Regression detection

## Task Orchestration Strategies

### 1. Adaptive Strategy (Default)
```bash
mcp__ruv-swarm__task_orchestrate task="Implement user authentication" strategy=adaptive
```
- Dynamic resource allocation
- Self-adjusting parallelism
- Intelligent bottleneck resolution
- Automatic scaling

### 2. Parallel Strategy
```bash
mcp__ruv-swarm__task_orchestrate task="Generate API endpoints" strategy=parallel maxAgents=8
```
- Maximum concurrent execution
- Independent task processing
- Optimal for CPU-bound tasks
- Result aggregation at completion

### 3. Sequential Strategy
```bash
mcp__ruv-swarm__task_orchestrate task="Database migration" strategy=sequential
```
- Ordered execution
- Dependency preservation
- State management
- Rollback capability

### 4. Balanced Strategy
```bash
mcp__ruv-swarm__task_orchestrate task="Code refactoring" strategy=balanced
```
- Resource-aware distribution
- Load balancing
- Mixed parallelism
- Efficiency optimization

## SPARC Integration Workflows

### Complete Feature Development

```yaml
# Phase 1: Specification (Divergent Thinking)
swarm_init:
  topology: hierarchical
  maxAgents: 10
  
agents:
  - type: analyst
    name: SpecAnalyst
    capabilities: [requirements, user-stories]
  - type: analyst
    name: EdgeCaseAnalyst
    capabilities: [edge-cases, validation]

task: "Define feature specifications"
output: PRD, acceptance criteria, user stories

# Phase 2: Pseudocode (Systems Thinking)
agents:
  - type: architect
    name: AlgorithmDesigner
    capabilities: [algorithms, data-structures]
  
task: "Design core algorithms"
output: Pseudocode, flow diagrams, complexity analysis

# Phase 3: Architecture (Critical Thinking)
agents:
  - type: architect
    name: SystemArchitect
    capabilities: [design-patterns, integration]
  - type: architect
    name: APIDesigner
    capabilities: [rest, graphql, contracts]

task: "Design system architecture"
output: Architecture diagrams, API specs, interfaces

# Phase 4: Refinement (Convergent Thinking)
agents:
  - type: optimizer
    name: PerfOptimizer
    capabilities: [performance, benchmarking]
  - type: optimizer
    name: SecurityAuditor
    capabilities: [security, vulnerability]

task: "Optimize and secure design"
output: Performance benchmarks, security review, optimizations

# Phase 5: Code (Implementation)
agents:
  - type: coder
    name: BackendDev
    capabilities: [nodejs, prisma, api]
  - type: coder
    name: FrontendDev
    capabilities: [react, nextjs, typescript]
  - type: coder
    name: TestDev
    capabilities: [playwright, jest, testing]

task: "Implement feature with tests"
strategy: parallel
output: Production code, test suites, documentation
```

### Bug Fix Workflow

```yaml
swarm_init:
  topology: star
  maxAgents: 3
  
workflow:
  1. Reproduce:
    agent: analyst
    task: "Reproduce and document bug"
    
  2. Fix:
    agent: coder
    task: "Implement fix with regression test"
    
  3. Validate:
    agent: test-runner
    task: "Run full test suite"
```

### Performance Optimization

```yaml
swarm_init:
  topology: mesh
  maxAgents: 8
  
workflow:
  1. Benchmark:
    agents: [optimizer1, optimizer2, optimizer3]
    task: "Run performance benchmarks"
    strategy: parallel
    
  2. Analyze:
    coordination: consensus
    task: "Identify bottlenecks"
    
  3. Optimize:
    agents: [all]
    task: "Implement optimizations"
    strategy: adaptive
    
  4. Validate:
    task: "Compare before/after metrics"
```

## Command Reference

### Swarm Management

```bash
# Initialize swarm
mcp__ruv-swarm__swarm_init topology=[type] maxAgents=[n] strategy=[strategy]

# Check swarm status
mcp__ruv-swarm__swarm_status verbose=true

# Monitor in real-time
mcp__ruv-swarm__swarm_monitor duration=60 interval=5

# Scale swarm
mcp__claude-flow__swarm_scale targetSize=15

# Destroy swarm
mcp__claude-flow__swarm_destroy
```

### Agent Operations

```bash
# Spawn agent
mcp__ruv-swarm__agent_spawn type=[type] name=[name] capabilities=[array]

# List agents
mcp__ruv-swarm__agent_list filter=active

# Get agent metrics
mcp__ruv-swarm__agent_metrics agentId=[id] metric=performance

# Coordinate agents
mcp__claude-flow__coordination_sync
```

### Task Execution

```bash
# Orchestrate task
mcp__ruv-swarm__task_orchestrate task="[description]" strategy=[strategy] priority=[level]

# Check task status
mcp__ruv-swarm__task_status taskId=[id] detailed=true

# Get task results
mcp__ruv-swarm__task_results taskId=[id] format=detailed
```

### Performance & Optimization

```bash
# Run benchmarks
mcp__ruv-swarm__benchmark_run type=all iterations=10

# Detect features
mcp__ruv-swarm__features_detect category=all

# Check memory usage
mcp__ruv-swarm__memory_usage detail=by-agent

# Optimize topology
mcp__claude-flow__topology_optimize
```

### Neural & AI Operations

```bash
# Neural network status
mcp__ruv-swarm__neural_status

# Train neural patterns
mcp__ruv-swarm__neural_train iterations=50

# Analyze patterns
mcp__ruv-swarm__neural_patterns pattern=all

# Cognitive analysis
mcp__claude-flow__cognitive_analyze behavior="task_completion"
```

### DAA (Decentralized Autonomous Agents)

```bash
# Initialize DAA
mcp__ruv-swarm__daa_init enableCoordination=true enableLearning=true

# Create DAA agent
mcp__ruv-swarm__daa_agent_create id="daa-001" cognitivePattern=adaptive

# Agent adaptation
mcp__ruv-swarm__daa_agent_adapt agentId="daa-001" feedback="Improve error handling"

# Knowledge sharing
mcp__ruv-swarm__daa_knowledge_share sourceAgentId="daa-001" targetAgentIds=["daa-002","daa-003"]
```

## Best Practices

### Do's
- ✅ Choose appropriate topology for task complexity
- ✅ Spawn specialized agents for each SPARC phase
- ✅ Use parallel execution for independent tasks
- ✅ Monitor swarm health during execution
- ✅ Clean up swarms after completion
- ✅ Use adaptive strategy for complex tasks
- ✅ Leverage DAA for learning patterns
- ✅ Cache results in persistent memory

### Don'ts
- ❌ Over-provision agents (wastes resources)
- ❌ Use mesh topology for simple tasks
- ❌ Skip coordination sync for parallel tasks
- ❌ Ignore memory efficiency warnings
- ❌ Mix synchronous and async patterns
- ❌ Forget to handle agent failures
- ❌ Skip performance benchmarking

## Troubleshooting

### Common Issues & Solutions

#### Swarm Not Coordinating
```bash
# Check coordination status
mcp__claude-flow__coordination_sync

# Restart swarm if needed
mcp__claude-flow__swarm_destroy
mcp__ruv-swarm__swarm_init topology=hierarchical maxAgents=10
```

#### Memory Efficiency Low
```bash
# Check memory usage
mcp__ruv-swarm__memory_usage detail=by-agent

# Optimize or scale down
mcp__claude-flow__swarm_scale targetSize=5
```

#### Task Execution Slow
```bash
# Run performance analysis
mcp__ruv-swarm__benchmark_run type=task

# Switch to parallel strategy
mcp__ruv-swarm__task_orchestrate task="[task]" strategy=parallel
```

#### Agent Failures
```bash
# Check agent health
mcp__ruv-swarm__agent_metrics agentId=[id]

# Respawn with different capabilities
mcp__ruv-swarm__agent_spawn type=coder capabilities=["typescript","debugging"]
```

## Integration Examples

### With Project Manager (/pm)

```bash
# 1. Create epic from PRD
/pm:prd-new user-dashboard

# 2. Initialize swarm for development
mcp__ruv-swarm__swarm_init topology=hierarchical maxAgents=10

# 3. Parse and decompose with swarm assistance
/pm:epic-decompose user-dashboard

# 4. Execute tasks with swarm
mcp__ruv-swarm__task_orchestrate task="Implement dashboard from epic" strategy=adaptive

# 5. Sync progress to GitHub
/pm:epic-sync user-dashboard
```

### With GitHub Integration

```bash
# 1. Analyze repository
mcp__claude-flow__github_repo_analyze repo="owner/repo" analysis_type=code_quality

# 2. Create review swarm
mcp__ruv-swarm__swarm_init topology=mesh maxAgents=5

# 3. Review pull request
mcp__claude-flow__github_pr_manage repo="owner/repo" pr_number=123 action=review

# 4. Auto-merge if approved
mcp__claude-flow__github_pr_manage repo="owner/repo" pr_number=123 action=merge
```

### With Testing Pipeline

```bash
# 1. Initialize test swarm
mcp__ruv-swarm__swarm_init topology=star maxAgents=4

# 2. Spawn test runner
Task subagent_type=test-runner prompt="Run E2E test suite"

# 3. Parallel test execution
mcp__ruv-swarm__task_orchestrate task="Run all test suites" strategy=parallel

# 4. Aggregate results
mcp__ruv-swarm__task_results taskId=[id] format=detailed
```

## Metrics & Monitoring

### Key Performance Indicators

1. **Swarm Efficiency**
   - Agent utilization rate
   - Task completion time
   - Memory efficiency
   - CPU load distribution

2. **Task Metrics**
   - Average execution time
   - Success/failure rate
   - Parallelization factor
   - Resource consumption

3. **Quality Metrics**
   - Code coverage achieved
   - Bugs found/fixed
   - Performance improvements
   - Security vulnerabilities detected

### Monitoring Commands

```bash
# Real-time monitoring
mcp__ruv-swarm__swarm_monitor duration=300 interval=10

# Performance report
mcp__claude-flow__performance_report format=detailed timeframe=24h

# Bottleneck analysis
mcp__claude-flow__bottleneck_analyze component="swarm"

# Token usage analysis
mcp__claude-flow__token_usage operation="feature_development" timeframe=7d
```

## Advanced Patterns

### Multi-Stage Pipeline

```yaml
pipeline:
  stages:
    - name: Analysis
      topology: star
      agents: [analyst]
      
    - name: Design
      topology: mesh
      agents: [architect1, architect2]
      
    - name: Implementation
      topology: hierarchical
      agents: [coordinator, coder1, coder2, coder3]
      
    - name: Testing
      topology: parallel
      agents: [test1, test2, test3]
      
    - name: Deployment
      topology: sequential
      agents: [deployer]
```

### Fault-Tolerant Swarm

```bash
# Enable fault tolerance
mcp__ruv-swarm__daa_fault_tolerance agentId="coordinator" strategy="redundant"

# Set up backup agents
mcp__ruv-swarm__agent_spawn type=coordinator name=BackupCoord capabilities=["failover"]

# Enable auto-recovery
mcp__claude-flow__daa_lifecycle_manage agentId="all" action="enable-recovery"
```

### Learning Swarm

```bash
# Initialize with learning
mcp__ruv-swarm__daa_init enableLearning=true

# Train on patterns
mcp__ruv-swarm__neural_train pattern_type=coordination training_data="historical_tasks"

# Apply learned patterns
mcp__ruv-swarm__daa_cognitive_pattern action=change pattern=adaptive
```

---
*Part of the Office Tracker Development Documentation*