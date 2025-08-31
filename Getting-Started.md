# Getting Started

Quick start guide for developers to set up the Office Tracker application locally.

## Prerequisites

### Required Software

- **Node.js** 18+ ([Download](https://nodejs.org/))
- **npm** 9+ (comes with Node.js)
- **Git** ([Download](https://git-scm.com/))
- **PostgreSQL** 15+ ([Download](https://www.postgresql.org/)) *or use Docker*
- **Docker** & **Docker Compose** (optional but recommended)

### System Requirements

- **OS**: Windows 10+, macOS 10.15+, or Linux
- **RAM**: 4GB minimum, 8GB recommended
- **Storage**: 2GB free space
- **Ports**: 3000, 5432, 6379 available

## Quick Setup (5 minutes)

### Option 1: Docker Setup (Recommended)

```bash
# 1. Clone repository
git clone <repository-url>
cd liatrio-app

# 2. Copy environment file
cp .env.example .env

# 3. Start all services
docker-compose up -d

# 4. Initialize database
docker-compose exec app npm run db:migrate
docker-compose exec app npm run db:seed

# 5. Open application
open http://localhost:3000
```

### Option 2: Local Development Setup

```bash
# 1. Clone repository
git clone <repository-url>
cd liatrio-app

# 2. Install dependencies
npm install

# 3. Set up environment
cp .env.example .env
# Edit .env with your database URL

# 4. Set up database
npm run db:generate
npm run db:migrate
npm run db:seed

# 5. Start development server
npm run dev

# 6. Open application
open http://localhost:3000
```

## Environment Configuration

### Minimal .env Setup

```env
# Database
DATABASE_URL="postgresql://office_tracker:office_tracker_password@localhost:5432/office_tracker"

# Authentication
NEXTAUTH_SECRET="your-secret-key-for-development"
NEXTAUTH_URL="http://localhost:3000"

# Development
NODE_ENV="development"
```

### Full Development .env

```env
# Database
DATABASE_URL="postgresql://office_tracker:office_tracker_password@localhost:5432/office_tracker"

# Authentication
NEXTAUTH_SECRET="dev-secret-change-in-production"
NEXTAUTH_URL="http://localhost:3000"

# OAuth (Optional)
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"

# Redis (Optional)
REDIS_URL="redis://localhost:6379"

# Development Settings
NODE_ENV="development"
LOG_LEVEL="debug"
ENABLE_REAL_TIME_UPDATES=true
ENABLE_QR_CHECKIN=true

# Disable telemetry
NEXT_TELEMETRY_DISABLED=1
```

## Database Setup

### Using Docker (Easiest)

```bash
# Start PostgreSQL with Docker
docker run --name office-tracker-postgres \
  -e POSTGRES_USER=office_tracker \
  -e POSTGRES_PASSWORD=office_tracker_password \
  -e POSTGRES_DB=office_tracker \
  -p 5432:5432 \
  -d postgres:15-alpine
```

### Manual PostgreSQL Setup

```bash
# Install PostgreSQL (Ubuntu/Debian)
sudo apt update
sudo apt install postgresql postgresql-contrib

# Install PostgreSQL (macOS with Homebrew)
brew install postgresql
brew services start postgresql

# Create database and user
sudo -u postgres psql
CREATE USER office_tracker WITH PASSWORD 'office_tracker_password';
CREATE DATABASE office_tracker OWNER office_tracker;
GRANT ALL PRIVILEGES ON DATABASE office_tracker TO office_tracker;
\q
```

## Development Workflow

### Daily Development Commands

```bash
# Start development server with hot reload
npm run dev

# Run tests
npm test                 # Unit tests
npm run test:e2e        # End-to-end tests
npm run test:watch      # Watch mode

# Code quality
npm run lint            # Check linting
npm run lint:fix        # Fix linting issues
npm run format          # Format code
npm run type-check      # TypeScript check

# Database operations
npm run db:generate     # Generate Prisma client
npm run db:push         # Push schema changes
npm run db:migrate      # Run migrations
npm run db:studio       # Open database GUI
npm run db:seed         # Seed test data
```

### Project Structure

```
liatrio-app/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── api/               # API routes
│   │   ├── auth/              # Authentication pages
│   │   ├── dashboard/         # Dashboard pages
│   │   ├── admin/             # Admin pages
│   │   └── globals.css        # Global styles
│   ├── components/            # React components
│   │   ├── ui/               # Base UI components
│   │   ├── forms/            # Form components
│   │   └── layout/           # Layout components
│   ├── lib/                   # Utilities and configurations
│   │   ├── auth.ts           # NextAuth config
│   │   ├── db.ts             # Database client
│   │   └── utils.ts          # Helper functions
│   └── types/                 # TypeScript type definitions
├── prisma/                    # Database schema and migrations
├── __tests__/                 # Test files
├── public/                    # Static assets
├── docker-compose.yml         # Docker configuration
├── package.json              # Dependencies and scripts
└── tailwind.config.ts        # Tailwind CSS config
```

## Key Features Overview

### Authentication System
- **NextAuth.js** with JWT strategy
- Email/password and OAuth providers
- Session management
- Role-based access control

### Database Layer
- **PostgreSQL** database
- **Prisma ORM** for type-safe queries
- Automated migrations
- Seeding scripts

### Real-time Features
- **Server-Sent Events** for live updates
- Real-time desk availability
- Live booking updates
- Instant notifications

### Testing Infrastructure
- **420+ E2E tests** with Playwright
- Unit tests with Jest
- Component testing with React Testing Library
- Comprehensive test coverage

## Development Tips

### Hot Reload & Fast Refresh

```bash
# Start with Turbopack for faster development
npm run dev  # Uses --turbopack by default

# Manual refresh if needed
# Ctrl+C then npm run dev
```

### Database Development

```bash
# Reset database during development
npm run db:push --force-reset
npm run db:seed

# View database with GUI
npm run db:studio
# Opens http://localhost:5555
```

### Code Quality Tools

```bash
# Pre-commit hooks (automatically run)
npm run prepare  # Sets up Husky

# Manual code quality check
npm run lint && npm run format && npm run type-check
```

### Testing During Development

```bash
# Run specific test file
npx playwright test test-auth-login.spec.ts

# Run tests in headed mode (see browser)
npm run test:e2e -- --headed

# Debug mode for tests
npm run test:e2e:debug

# Run tests with UI
npm run test:e2e:ui
```

## Common Development Scenarios

### Creating New Features

1. **Design database schema** in `prisma/schema.prisma`
2. **Run migration** with `npm run db:migrate`
3. **Create API routes** in `src/app/api/`
4. **Build UI components** in `src/components/`
5. **Add pages** in `src/app/`
6. **Write tests** in `__tests__/`

### Working with Authentication

```typescript
// Get session in server component
import { getServerSession } from "next-auth/next"
import { authOptions } from "@/lib/auth"

const session = await getServerSession(authOptions)

// Get session in client component
import { useSession } from "next-auth/react"

const { data: session, status } = useSession()
```

### Database Operations

```typescript
// Using Prisma client
import { db } from "@/lib/db"

// Create record
const booking = await db.booking.create({
  data: { userId: 1, deskId: 1, date: new Date() }
})

// Query with relations
const user = await db.user.findUnique({
  where: { id: 1 },
  include: { bookings: true }
})
```

## Troubleshooting

### Common Issues

1. **Port 3000 already in use**
   ```bash
   # Kill process on port 3000
   npx kill-port 3000
   # Or use different port
   PORT=3001 npm run dev
   ```

2. **Database connection issues**
   ```bash
   # Check if PostgreSQL is running
   docker ps  # For Docker setup
   brew services list | grep postgresql  # For Homebrew

   # Reset database connection
   npm run db:generate
   ```

3. **Dependencies issues**
   ```bash
   # Clear npm cache and reinstall
   rm -rf node_modules package-lock.json
   npm cache clean --force
   npm install
   ```

4. **TypeScript errors**
   ```bash
   # Clear Next.js cache
   rm -rf .next
   npm run type-check
   ```

### Getting Help

- **Check application logs** for error messages
- **Use browser dev tools** for client-side debugging
- **Check database with** `npm run db:studio`
- **Review test output** with `npm run test:e2e -- --reporter=html`
- **Examine Docker logs** with `docker-compose logs app`

## Next Steps

1. **Explore the codebase** - Check out key files and components
2. **Run the test suite** - Understand how tests are structured
3. **Read the SPARC Workflow guide** - Learn our development methodology
4. **Check Code Standards** - Understand project conventions
5. **Start developing** - Pick up issues from the project board

## Additional Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Prisma Documentation](https://www.prisma.io/docs)
- [NextAuth.js Documentation](https://next-auth.js.org/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Playwright Documentation](https://playwright.dev/)

Welcome to the Office Tracker project! 🚀