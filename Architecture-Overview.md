# Architecture Overview

## System Architecture

The Office Tracker application follows a modern, scalable architecture built on Next.js 14 with TypeScript throughout the stack.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Client Browser                        │
│  React Components │ Hooks │ Context │ Real-time Updates  │
└─────────────────────────────────────────────────────────┘
                            ↓ HTTP/SSE
┌─────────────────────────────────────────────────────────┐
│                 Next.js 14 App Router                    │
│  Server Components │ API Routes │ Middleware │ SSR       │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                    Business Logic                        │
│  Auth (NextAuth) │ Booking Logic │ Analytics │ Events   │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                    Data Layer                            │
│        Prisma ORM │ PostgreSQL │ Redis Cache            │
└─────────────────────────────────────────────────────────┘
```

## Technology Stack

### Frontend
- **Framework**: Next.js 14 with App Router
- **Language**: TypeScript (strict mode)
- **Styling**: Tailwind CSS with custom theme system
- **UI Components**: Custom React components with Radix UI
- **State Management**: React Context + SWR for data fetching
- **Real-time**: Server-Sent Events (SSE) with custom hooks

### Backend
- **Runtime**: Node.js 18+
- **API**: Next.js API routes (RESTful)
- **Authentication**: NextAuth.js with JWT strategy
- **ORM**: Prisma with PostgreSQL
- **Caching**: Redis (optional)
- **Real-time**: Server-Sent Events

### Infrastructure
- **Container**: Docker with multi-stage builds
- **Orchestration**: Docker Compose
- **Database**: PostgreSQL 15+
- **Reverse Proxy**: Nginx (production)
- **Monitoring**: Health check endpoints

## Design Patterns

### 1. Provider Pattern
Layered providers for cross-cutting concerns:

```typescript
// app/components/Providers.tsx
<SessionProvider>
  <ThemeProvider>
    <RealTimeProvider>
      <NotificationProvider>
        {children}
      </NotificationProvider>
    </RealTimeProvider>
  </ThemeProvider>
</SessionProvider>
```

### 2. Repository Pattern
Centralized data access through Prisma:

```typescript
// lib/prisma.ts
const prismaClientSingleton = () => {
  return new PrismaClient()
}
const prisma = globalThis.prisma ?? prismaClientSingleton()
```

### 3. Hook Pattern
Custom hooks for reusable logic:

```typescript
// app/hooks/useRealTimeUpdates.ts
export function useRealTimeUpdates() {
  // SSE connection management
  // Automatic reconnection
  // Event handling
}
```

### 4. Middleware Pattern
Authentication and authorization middleware:

```typescript
// middleware.ts
export function middleware(request: NextRequest) {
  // Route protection
  // Role-based access control
  // Request logging
}
```

## Directory Structure

```
/workspaces/liatrio-app/
├── app/                    # Next.js App Router
│   ├── api/               # API routes
│   ├── (auth)/           # Auth pages (grouped)
│   ├── (dashboard)/      # Dashboard pages
│   ├── components/       # React components
│   ├── hooks/           # Custom React hooks
│   └── layout.tsx       # Root layout
├── lib/                   # Shared utilities
│   ├── prisma.ts        # Database client
│   ├── auth.ts          # Auth configuration
│   └── utils.ts         # Helper functions
├── prisma/               # Database schema
│   ├── schema.prisma    # Data models
│   └── seed.ts         # Seed data
├── public/              # Static assets
├── __tests__/           # Test suites
└── docker/              # Container configs
```

## Component Architecture

### Server Components (Default)
- Data fetching on server
- Direct database access
- No client-side JavaScript
- SEO optimized

### Client Components
- Interactive features
- Real-time updates
- Form handling
- Browser APIs

### Component Organization
```
components/
├── layout/              # Layout components
│   ├── Header.tsx
│   ├── Sidebar.tsx
│   └── Footer.tsx
├── features/           # Feature components
│   ├── booking/
│   ├── analytics/
│   └── admin/
├── ui/                # Generic UI components
│   ├── Button.tsx
│   ├── Modal.tsx
│   └── Card.tsx
└── providers/         # Context providers
```

## Data Flow

### 1. Request Flow
```
Client Request → Next.js Router → API Route → Business Logic → Database → Response
```

### 2. Real-time Updates
```
Database Change → Event Emitter → SSE Stream → Client Hook → Component Update
```

### 3. Authentication Flow
```
Login Request → NextAuth → Credentials Check → JWT Generation → Session Creation
```

## API Architecture

### RESTful Endpoints
```
GET    /api/[resource]       # List resources
GET    /api/[resource]/[id]  # Get single resource
POST   /api/[resource]       # Create resource
PUT    /api/[resource]/[id]  # Update resource
DELETE /api/[resource]/[id]  # Delete resource
```

### Response Format
```json
{
  "success": true,
  "data": {},
  "error": null,
  "metadata": {
    "timestamp": "2025-01-30T12:00:00Z",
    "version": "1.0.0"
  }
}
```

### Error Handling
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "The requested resource was not found",
    "details": {}
  }
}
```

## Database Architecture

### Core Models
- **User**: Authentication and profile
- **Location**: Office locations
- **Desk**: Individual desks
- **Booking**: Desk reservations
- **CheckIn**: Actual desk usage

### Relationships
```
User 1:N Bookings
Desk 1:N Bookings
Location 1:N Desks
User 1:N CheckIns
Desk 1:N CheckIns
```

### Indexes
- User email (unique)
- Booking date ranges
- Desk availability
- Location active status

## Security Architecture

### Authentication
- JWT-based authentication
- Role-based access control (USER/ADMIN)
- Session management with NextAuth

### Authorization
- Middleware-based route protection
- API endpoint authorization
- Resource-level permissions

### Data Protection
- Input validation
- SQL injection prevention (Prisma)
- XSS protection
- CSRF tokens

## Performance Optimizations

### Frontend
- Server-side rendering (SSR)
- Static generation where possible
- Image optimization
- Code splitting
- Lazy loading

### Backend
- Database connection pooling
- Query optimization
- Caching strategy
- Rate limiting
- Request batching

### Caching Strategy
```
1. Static pages: CDN cache
2. API responses: Redis cache
3. Database queries: Query result cache
4. Session data: In-memory cache
```

## Scalability Considerations

### Horizontal Scaling
- Stateless application design
- External session storage
- Database read replicas
- Load balancing ready

### Vertical Scaling
- Optimized database queries
- Efficient memory usage
- Connection pooling
- Resource monitoring

## Monitoring & Observability

### Health Checks
```typescript
GET /api/health
{
  "status": "healthy",
  "database": "connected",
  "cache": "connected",
  "uptime": 3600
}
```

### Metrics
- Request latency
- Error rates
- Database performance
- Memory usage
- Active connections

## Development Architecture

### SPARC Methodology
All development follows SPARC phases:
- **S**pecification
- **P**seudocode
- **A**rchitecture
- **R**efinement
- **C**ode

### Swarm Orchestration
Parallel execution using Claude Flow:
- Hierarchical topology for features
- Mesh topology for reviews
- Star topology for fixes

---
*Part of the Office Tracker Development Documentation*