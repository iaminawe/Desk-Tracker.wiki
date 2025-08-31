# Code Standards and Conventions

Comprehensive coding standards, conventions, and best practices for the Office Tracker project.

## Project Overview

The Office Tracker is built with modern technologies and follows strict quality standards:

- **Framework**: Next.js 15 with App Router
- **Language**: TypeScript with strict mode
- **Styling**: Tailwind CSS 4
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: NextAuth.js
- **Testing**: Playwright (E2E) + Jest (Unit)
- **Build Tool**: Turbopack

## TypeScript Standards

### Configuration

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "paths": {
      "@/*": ["./*"]
    }
  }
}
```

### Type Definitions

**Use explicit types for all exports:**
```typescript
// ✅ Good
export interface User {
  id: string;
  email: string;
  name: string | null;
  role: UserRole;
  createdAt: Date;
  updatedAt: Date;
}

export type UserRole = 'ADMIN' | 'USER';

// ❌ Bad
export const user = {
  id: "123",
  email: "user@example.com"
  // Missing types
};
```

**Use utility types appropriately:**
```typescript
// ✅ Good - Partial for updates
type UserUpdate = Partial<Pick<User, 'name' | 'email'>>;

// ✅ Good - Omit for creation
type CreateUser = Omit<User, 'id' | 'createdAt' | 'updatedAt'>;

// ✅ Good - Union types for status
type BookingStatus = 'PENDING' | 'CONFIRMED' | 'CANCELLED';
```

**Avoid `any` and use proper typing:**
```typescript
// ❌ Bad
function processData(data: any): any {
  return data.transform();
}

// ✅ Good
function processData<T extends { transform: () => U }, U>(data: T): U {
  return data.transform();
}

// ✅ Good - Use unknown for truly unknown data
function handleApiResponse(response: unknown): ProcessedData {
  if (isValidResponse(response)) {
    return processValidResponse(response);
  }
  throw new Error('Invalid response');
}
```

## Code Organization

### File Structure

```
src/
├── app/                          # Next.js App Router
│   ├── (auth)/                  # Route groups
│   │   ├── login/
│   │   └── register/
│   ├── api/                     # API routes
│   │   ├── auth/
│   │   ├── bookings/
│   │   └── users/
│   ├── dashboard/
│   ├── admin/
│   ├── layout.tsx               # Root layout
│   ├── page.tsx                 # Home page
│   └── globals.css              # Global styles
├── components/                  # React components
│   ├── ui/                      # Base UI components
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   └── Modal.tsx
│   ├── forms/                   # Form components
│   │   ├── LoginForm.tsx
│   │   └── BookingForm.tsx
│   └── layout/                  # Layout components
│       ├── Header.tsx
│       ├── Sidebar.tsx
│       └── Footer.tsx
├── lib/                         # Utilities and configs
│   ├── auth.ts                  # NextAuth config
│   ├── db.ts                    # Database client
│   ├── utils.ts                 # Helper functions
│   └── validations.ts           # Zod schemas
└── types/                       # Type definitions
    ├── auth.ts
    ├── booking.ts
    └── api.ts
```

### Naming Conventions

**Files and Directories:**
- **Components**: PascalCase (`BookingForm.tsx`)
- **Utilities**: camelCase (`utils.ts`)
- **API routes**: kebab-case (`booking-stats.ts`)
- **Pages**: kebab-case directories (`user-profile/`)

**Variables and Functions:**
- **Variables**: camelCase (`currentUser`, `isLoading`)
- **Functions**: camelCase (`getUserById`, `validateBooking`)
- **Constants**: SCREAMING_SNAKE_CASE (`MAX_BOOKING_DAYS`, `API_ENDPOINTS`)
- **Types/Interfaces**: PascalCase (`User`, `BookingResponse`)

**Components:**
```typescript
// ✅ Good - Component names
export function BookingForm({ onSubmit }: BookingFormProps) {}
export function UserProfile({ user }: UserProfileProps) {}

// ✅ Good - Hook names
export function useBookings(userId: string) {}
export function useAuth() {}

// ✅ Good - Utility names  
export function formatDate(date: Date): string {}
export function validateEmail(email: string): boolean {}
```

## React/Next.js Standards

### Component Patterns

**Prefer function components with hooks:**
```typescript
// ✅ Good
interface BookingFormProps {
  onSubmit: (booking: CreateBooking) => Promise<void>;
  initialData?: Partial<CreateBooking>;
}

export function BookingForm({ onSubmit, initialData }: BookingFormProps) {
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [errors, setErrors] = useState<Record<string, string>>({});

  const handleSubmit = async (data: CreateBooking) => {
    try {
      setIsSubmitting(true);
      await onSubmit(data);
    } catch (error) {
      setErrors(parseValidationError(error));
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      {/* Form content */}
    </form>
  );
}
```

**Use proper prop interfaces:**
```typescript
// ✅ Good - Explicit props interface
interface ButtonProps {
  children: React.ReactNode;
  variant: 'primary' | 'secondary' | 'outline';
  size: 'sm' | 'md' | 'lg';
  disabled?: boolean;
  onClick?: () => void;
}

// ❌ Bad - Inline props
function Button(props: {
  children: any;
  variant: string;
  // ... other props
}) {}
```

### Server vs Client Components

**Server Components (Default):**
```typescript
// ✅ Good - Server component for data fetching
import { getServerSession } from "next-auth/next";
import { authOptions } from "@/lib/auth";
import { db } from "@/lib/db";

export default async function DashboardPage() {
  const session = await getServerSession(authOptions);
  const bookings = await db.booking.findMany({
    where: { userId: session!.user.id },
  });

  return <BookingList bookings={bookings} />;
}
```

**Client Components (When Needed):**
```typescript
// ✅ Good - Client component for interactivity
'use client';

import { useState } from 'react';
import { useSession } from 'next-auth/react';

export function InteractiveBookingForm() {
  const { data: session } = useSession();
  const [selectedDate, setSelectedDate] = useState<Date>();

  // Interactive functionality
  return (
    <div>
      <DatePicker 
        selected={selectedDate} 
        onSelect={setSelectedDate} 
      />
    </div>
  );
}
```

### Custom Hooks

**Follow hook conventions:**
```typescript
// ✅ Good - Custom hook
export function useBookings(userId: string) {
  const [bookings, setBookings] = useState<Booking[]>([]);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    async function fetchBookings() {
      try {
        setIsLoading(true);
        const response = await fetch(`/api/bookings?userId=${userId}`);
        
        if (!response.ok) {
          throw new Error('Failed to fetch bookings');
        }
        
        const data = await response.json();
        setBookings(data);
        setError(null);
      } catch (err) {
        setError(err instanceof Error ? err.message : 'Unknown error');
      } finally {
        setIsLoading(false);
      }
    }

    if (userId) {
      fetchBookings();
    }
  }, [userId]);

  return { bookings, isLoading, error, refetch: () => fetchBookings() };
}
```

## API Design Standards

### Route Structure

**RESTful endpoints:**
```typescript
// ✅ Good - RESTful API design
GET    /api/bookings              // List bookings
POST   /api/bookings              // Create booking
GET    /api/bookings/[id]         // Get booking
PUT    /api/bookings/[id]         // Update booking
DELETE /api/bookings/[id]         // Delete booking

GET    /api/users/[id]/bookings   // User's bookings
POST   /api/bookings/[id]/checkin // Booking actions
```

**Route handlers:**
```typescript
// app/api/bookings/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { getServerSession } from 'next-auth/next';
import { authOptions } from '@/lib/auth';
import { db } from '@/lib/db';
import { createBookingSchema } from '@/lib/validations';

export async function GET(request: NextRequest) {
  try {
    const session = await getServerSession(authOptions);
    
    if (!session) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
    }

    const bookings = await db.booking.findMany({
      where: { userId: session.user.id },
      include: { desk: true, user: true },
      orderBy: { createdAt: 'desc' },
    });

    return NextResponse.json(bookings);
  } catch (error) {
    console.error('Failed to fetch bookings:', error);
    return NextResponse.json(
      { error: 'Internal server error' }, 
      { status: 500 }
    );
  }
}

export async function POST(request: NextRequest) {
  try {
    const session = await getServerSession(authOptions);
    
    if (!session) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
    }

    const body = await request.json();
    const validatedData = createBookingSchema.parse(body);

    const booking = await db.booking.create({
      data: {
        ...validatedData,
        userId: session.user.id,
      },
      include: { desk: true },
    });

    return NextResponse.json(booking, { status: 201 });
  } catch (error) {
    if (error instanceof ZodError) {
      return NextResponse.json(
        { error: 'Validation failed', details: error.errors },
        { status: 400 }
      );
    }

    console.error('Failed to create booking:', error);
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    );
  }
}
```

### Validation with Zod

```typescript
// lib/validations.ts
import { z } from 'zod';

export const createBookingSchema = z.object({
  deskId: z.string().uuid(),
  date: z.string().datetime(),
  startTime: z.string().time(),
  endTime: z.string().time(),
}).refine(
  (data) => new Date(`${data.date}T${data.endTime}`) > new Date(`${data.date}T${data.startTime}`),
  {
    message: 'End time must be after start time',
    path: ['endTime'],
  }
);

export type CreateBooking = z.infer<typeof createBookingSchema>;
```

## Database Standards (Prisma)

### Schema Design

```prisma
// prisma/schema.prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  role      UserRole @default(USER)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  bookings Booking[]
  sessions Session[]
  accounts Account[]

  @@map("users")
}

model Booking {
  id        String        @id @default(cuid())
  userId    String
  deskId    String
  date      DateTime
  startTime String
  endTime   String
  status    BookingStatus @default(PENDING)
  createdAt DateTime      @default(now())
  updatedAt DateTime      @updatedAt

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
  desk Desk @relation(fields: [deskId], references: [id])

  @@unique([deskId, date, startTime])
  @@index([userId])
  @@index([date])
  @@map("bookings")
}

enum UserRole {
  ADMIN
  USER
}

enum BookingStatus {
  PENDING
  CONFIRMED
  CANCELLED
  CHECKED_IN
  COMPLETED
}
```

### Query Patterns

```typescript
// ✅ Good - Efficient queries with proper includes
export async function getUserBookings(userId: string) {
  return db.booking.findMany({
    where: { userId },
    include: {
      desk: {
        select: {
          id: true,
          name: true,
          location: {
            select: { name: true },
          },
        },
      },
    },
    orderBy: { date: 'asc' },
  });
}

// ✅ Good - Transactions for data consistency
export async function createBookingWithCheckin(bookingData: CreateBooking) {
  return db.$transaction(async (tx) => {
    const booking = await tx.booking.create({
      data: bookingData,
    });

    await tx.desk.update({
      where: { id: bookingData.deskId },
      data: { lastBookedAt: new Date() },
    });

    return booking;
  });
}

// ✅ Good - Proper error handling
export async function findBookingById(id: string): Promise<Booking | null> {
  try {
    return await db.booking.findUnique({
      where: { id },
      include: { user: true, desk: true },
    });
  } catch (error) {
    console.error(`Failed to find booking ${id}:`, error);
    return null;
  }
}
```

## Testing Standards

### Test Structure

```typescript
// __tests__/components/BookingForm.test.tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { BookingForm } from '@/components/forms/BookingForm';

describe('BookingForm', () => {
  const mockOnSubmit = jest.fn();
  
  beforeEach(() => {
    mockOnSubmit.mockClear();
  });

  it('should render all form fields', () => {
    render(<BookingForm onSubmit={mockOnSubmit} />);
    
    expect(screen.getByLabelText('Desk')).toBeInTheDocument();
    expect(screen.getByLabelText('Date')).toBeInTheDocument();
    expect(screen.getByLabelText('Start Time')).toBeInTheDocument();
    expect(screen.getByLabelText('End Time')).toBeInTheDocument();
  });

  it('should validate required fields', async () => {
    const user = userEvent.setup();
    render(<BookingForm onSubmit={mockOnSubmit} />);
    
    const submitButton = screen.getByRole('button', { name: /book desk/i });
    await user.click(submitButton);
    
    expect(screen.getByText('Desk is required')).toBeInTheDocument();
    expect(mockOnSubmit).not.toHaveBeenCalled();
  });

  it('should submit valid form data', async () => {
    const user = userEvent.setup();
    const expectedData = {
      deskId: 'desk-1',
      date: '2024-01-15',
      startTime: '09:00',
      endTime: '17:00',
    };

    render(<BookingForm onSubmit={mockOnSubmit} />);
    
    // Fill form
    await user.selectOptions(screen.getByLabelText('Desk'), 'desk-1');
    await user.type(screen.getByLabelText('Date'), '2024-01-15');
    await user.type(screen.getByLabelText('Start Time'), '09:00');
    await user.type(screen.getByLabelText('End Time'), '17:00');
    
    // Submit
    await user.click(screen.getByRole('button', { name: /book desk/i }));
    
    await waitFor(() => {
      expect(mockOnSubmit).toHaveBeenCalledWith(expectedData);
    });
  });
});
```

### E2E Testing with Playwright

```typescript
// __tests__/e2e/booking-flow.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Booking Flow', () => {
  test.beforeEach(async ({ page }) => {
    // Login as regular user
    await page.goto('/login');
    await page.fill('[data-testid="email"]', 'user@example.com');
    await page.fill('[data-testid="password"]', 'password123');
    await page.click('[data-testid="submit"]');
    
    await expect(page).toHaveURL('/dashboard');
  });

  test('should create a booking successfully', async ({ page }) => {
    // Navigate to booking page
    await page.click('[data-testid="create-booking"]');
    await expect(page).toHaveURL('/bookings/create');

    // Fill booking form
    await page.selectOption('[data-testid="desk-select"]', 'desk-1');
    await page.fill('[data-testid="date-input"]', '2024-12-25');
    await page.fill('[data-testid="start-time"]', '09:00');
    await page.fill('[data-testid="end-time"]', '17:00');

    // Submit booking
    await page.click('[data-testid="submit-booking"]');

    // Verify success
    await expect(page.locator('[data-testid="success-message"]')).toBeVisible();
    await expect(page).toHaveURL('/bookings');
    
    // Verify booking appears in list
    await expect(page.locator('[data-testid="booking-item"]')).toContainText('December 25');
  });

  test('should show validation error for overlapping bookings', async ({ page }) => {
    // Attempt to create overlapping booking
    await page.goto('/bookings/create');
    
    await page.selectOption('[data-testid="desk-select"]', 'desk-1');
    await page.fill('[data-testid="date-input"]', '2024-12-25'); // Same date as existing
    await page.fill('[data-testid="start-time"]', '10:00');
    await page.fill('[data-testid="end-time"]', '16:00');
    
    await page.click('[data-testid="submit-booking"]');
    
    // Verify error message
    await expect(page.locator('[data-testid="error-message"]')).toContainText('Desk is not available');
  });
});
```

## Error Handling Standards

### API Error Handling

```typescript
// lib/errors.ts
export class APIError extends Error {
  constructor(
    message: string,
    public status: number,
    public code?: string
  ) {
    super(message);
    this.name = 'APIError';
  }
}

export class ValidationError extends APIError {
  constructor(message: string, public errors: Record<string, string>) {
    super(message, 400, 'VALIDATION_ERROR');
  }
}

export class NotFoundError extends APIError {
  constructor(resource: string) {
    super(`${resource} not found`, 404, 'NOT_FOUND');
  }
}

// Error handler utility
export function handleAPIError(error: unknown): NextResponse {
  console.error('API Error:', error);

  if (error instanceof ValidationError) {
    return NextResponse.json(
      { error: error.message, details: error.errors },
      { status: 400 }
    );
  }

  if (error instanceof APIError) {
    return NextResponse.json(
      { error: error.message, code: error.code },
      { status: error.status }
    );
  }

  return NextResponse.json(
    { error: 'Internal server error' },
    { status: 500 }
  );
}
```

### Client Error Handling

```typescript
// lib/api-client.ts
export async function apiCall<T>(
  url: string,
  options?: RequestInit
): Promise<T> {
  try {
    const response = await fetch(url, {
      headers: {
        'Content-Type': 'application/json',
        ...options?.headers,
      },
      ...options,
    });

    if (!response.ok) {
      const errorData = await response.json().catch(() => ({}));
      throw new APIError(
        errorData.error || 'Request failed',
        response.status,
        errorData.code
      );
    }

    return response.json();
  } catch (error) {
    if (error instanceof APIError) {
      throw error;
    }
    
    throw new APIError('Network error', 0, 'NETWORK_ERROR');
  }
}
```

## Performance Standards

### Code Splitting

```typescript
// ✅ Good - Dynamic imports for large components
import dynamic from 'next/dynamic';

const BookingAnalytics = dynamic(
  () => import('@/components/BookingAnalytics'),
  {
    loading: () => <div>Loading analytics...</div>,
    ssr: false, // Client-side only if needed
  }
);
```

### Database Optimization

```typescript
// ✅ Good - Efficient queries with proper indexing
export async function getAvailableDesks(date: string, startTime: string, endTime: string) {
  return db.desk.findMany({
    where: {
      isActive: true,
      NOT: {
        bookings: {
          some: {
            date: new Date(date),
            AND: [
              { startTime: { lt: endTime } },
              { endTime: { gt: startTime } },
            ],
            status: { not: 'CANCELLED' },
          },
        },
      },
    },
    include: {
      location: { select: { name: true } },
    },
    orderBy: { name: 'asc' },
  });
}
```

## Security Standards

### Input Validation

```typescript
// ✅ Good - Always validate input
export async function updateUser(id: string, data: unknown) {
  const validatedData = updateUserSchema.parse(data);
  
  return db.user.update({
    where: { id },
    data: validatedData,
  });
}
```

### Authentication Checks

```typescript
// ✅ Good - Consistent auth checking
export async function requireAuth(request: NextRequest) {
  const session = await getServerSession(authOptions);
  
  if (!session) {
    throw new APIError('Authentication required', 401, 'UNAUTHORIZED');
  }
  
  return session;
}

export async function requireAdmin(request: NextRequest) {
  const session = await requireAuth(request);
  
  if (session.user.role !== 'ADMIN') {
    throw new APIError('Admin access required', 403, 'FORBIDDEN');
  }
  
  return session;
}
```

## Code Quality Tools

### ESLint Configuration

```javascript
// eslint.config.mjs
const eslintConfig = [
  ...compat.extends("next/core-web-vitals", "next/typescript"),
  {
    ignores: [
      "node_modules/**",
      ".next/**",
      "out/**",
      "build/**",
    ],
  },
  {
    files: ["**/*.test.*", "**/*.spec.*"],
    rules: {
      "@typescript-eslint/no-unused-vars": "off",
    },
  },
];
```

### Pre-commit Hooks

```json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{json,css,scss,md}": [
      "prettier --write"
    ],
    "*.{ts,tsx}": [
      "tsc --noEmit"
    ]
  }
}
```

## Documentation Standards

### Code Comments

```typescript
/**
 * Creates a new booking for a user
 * @param userId - The ID of the user making the booking
 * @param bookingData - The booking details
 * @returns Promise resolving to the created booking
 * @throws {ValidationError} When booking data is invalid
 * @throws {ConflictError} When desk is not available
 * 
 * @example
 * ```typescript
 * const booking = await createBooking('user-123', {
 *   deskId: 'desk-456',
 *   date: '2024-01-15',
 *   startTime: '09:00',
 *   endTime: '17:00'
 * });
 * ```
 */
export async function createBooking(
  userId: string,
  bookingData: CreateBookingData
): Promise<Booking> {
  // Implementation
}
```

### README Sections

Each feature should include:
- Purpose and functionality
- API endpoints (if applicable)
- Database schema changes
- Testing approach
- Performance considerations

Following these standards ensures consistent, maintainable, and high-quality code across the Office Tracker project.