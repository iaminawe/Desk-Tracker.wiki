# Office Tracker - Project Wiki

Welcome to the Office Tracker development wiki! This comprehensive documentation follows the SPARC methodology with Claude Flow orchestration.

## 🚀 Quick Links

- [Development Methodology](Development-Methodology)
- [Swarm Orchestration](Swarm-Orchestration) - AI-powered parallel execution
- [Project Management](Project-Management) - Epic > Task workflow
- [Architecture Overview](Architecture-Overview)
- [API Documentation](API-Documentation)
- [Testing Strategy](Testing-Strategy)
- [Deployment Guide](Deployment-Guide)

## 📋 Project Overview

Office Tracker is a Next.js 14 application for managing office presence, built with:
- **Frontend**: Next.js 14 App Router, TypeScript, Tailwind CSS
- **Backend**: Prisma ORM, PostgreSQL
- **Auth**: NextAuth.js with JWT
- **Real-time**: Server-Sent Events (SSE)
- **Testing**: Playwright (420+ E2E tests)

## 🎯 Development Methodology

We follow **SPARC-driven development** with swarm orchestration:

```
S - Specification: Define requirements
P - Pseudocode: Design algorithms
A - Architecture: Plan system design
R - Refinement: Optimize iteratively  
C - Code: Implement with tests
```

## 📊 Project Structure

```
Epic (Feature/Initiative)
├── Task 001: Setup and configuration
├── Task 002: Database implementation
├── Task 003: API endpoints
├── Task 004: Frontend components
├── Task 005: Testing suite
└── Task 006: Documentation
```

Each task includes SPARC phase integration and can be executed in parallel using swarm orchestration.

## 🔄 Current Status

- **Version**: 1.0.0
- **Test Coverage**: 100% pass rate (420+ tests)
- **Active Epics**: See [Project Board](https://github.com/iaminawe/liatrio-app/projects)
- **Next Release**: v1.1.0

## 📚 Key Documentation

### For Developers
- [Getting Started](Getting-Started) - Setup and installation
- [SPARC Workflow](SPARC-Workflow) - Development process
- [Claude Flow Integration](Claude-Flow-Integration) - AI swarm orchestration
- [Code Standards](Code-Standards) - Style guide and best practices

### For Project Managers
- [Epic Templates](Epic-Templates) - Standard epic structures
- [Task Templates](Task-Templates) - Task format and metadata
- [Task Breakdown](Task-Breakdown) - Work decomposition guide
- [Progress Tracking](Progress-Tracking) - Metrics and reporting
- [Swarm Orchestration](Swarm-Orchestration) - Execution strategies

### For DevOps
- [CI/CD Pipeline](CICD-Pipeline) - GitHub Actions workflows
- [Environment Setup](Environment-Setup) - Configuration guide
- [Monitoring](Monitoring) - Performance and error tracking
- [Database Management](Database-Management) - Migrations and backups

## 🛠️ Quick Commands

```bash
# Development
npm run dev           # Start development server
npm run build        # Build for production
npm test             # Run all tests
npm run lint         # Run ESLint
npm run typecheck    # TypeScript checking

# Database
npx prisma generate  # Generate Prisma client
npx prisma migrate dev # Run migrations
npx prisma db seed   # Seed database

# SPARC Mode
mcp__ruv-swarm__swarm_init topology=hierarchical
mcp__claude-flow__sparc_mode mode=dev task_description="[feature]"
```

## 📈 Metrics & Performance

- **Build Time**: ~45 seconds
- **Test Suite**: ~3 minutes
- **Memory Efficiency**: 71% (optimal)
- **CPU Load**: 0.39 (25-100% utilization)

## 🤝 Contributing

Please review our [Contributing Guide](Contributing-Guide) and follow the SPARC methodology for all contributions.

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/iaminawe/liatrio-app/issues)
- **Discussions**: [GitHub Discussions](https://github.com/iaminawe/liatrio-app/discussions)
- **Documentation**: This wiki

---
*Last updated: January 2025*