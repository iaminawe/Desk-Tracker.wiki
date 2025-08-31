# API Documentation

## Overview

The Office Tracker API provides RESTful endpoints for managing office desk bookings, locations, analytics, and real-time updates. All API routes are built using Next.js 14 App Router.

## Base URL

```
Development: http://localhost:3000/api
Production: https://your-domain.com/api
```

## Authentication

The API uses JWT-based authentication via NextAuth.js.

### Authentication Headers

```http
Authorization: Bearer <jwt-token>
Content-Type: application/json
```

### Session Management

Sessions are managed through NextAuth with the following configuration:
- Strategy: JWT
- Session duration: 30 days
- Role-based access: USER, ADMIN

## API Endpoints

### Authentication

#### POST /api/auth/signin
Authenticate a user and create a session.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "password"
}
```

**Response:**
```json
{
  "success": true,
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "name": "John Doe",
    "role": "USER"
  },
  "token": "jwt-token"
}
```

#### POST /api/auth/signout
End the current session.

#### GET /api/auth/session
Get current session information.

### Bookings

#### GET /api/bookings
List all bookings with optional filters.

**Query Parameters:**
- `userId` - Filter by user ID
- `deskId` - Filter by desk ID
- `date` - Filter by date (ISO 8601)
- `status` - Filter by status (CONFIRMED, CANCELLED)
- `limit` - Number of results (default: 50)
- `offset` - Pagination offset

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "userId": "uuid",
      "deskId": "uuid",
      "date": "2025-01-30",
      "startTime": "09:00",
      "endTime": "17:00",
      "status": "CONFIRMED",
      "createdAt": "2025-01-30T09:00:00Z",
      "user": {
        "name": "John Doe",
        "email": "john@example.com"
      },
      "desk": {
        "name": "Desk A1",
        "location": {
          "name": "Office 1"
        }
      }
    }
  ],
  "metadata": {
    "total": 100,
    "limit": 50,
    "offset": 0
  }
}
```

#### GET /api/bookings/[id]
Get a specific booking by ID.

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "userId": "uuid",
    "deskId": "uuid",
    "date": "2025-01-30",
    "startTime": "09:00",
    "endTime": "17:00",
    "status": "CONFIRMED",
    "equipment": ["monitor", "keyboard"],
    "notes": "Window seat preferred"
  }
}
```

#### POST /api/bookings
Create a new booking.

**Request:**
```json
{
  "deskId": "uuid",
  "date": "2025-01-30",
  "startTime": "09:00",
  "endTime": "17:00",
  "equipment": ["monitor", "keyboard"],
  "notes": "Window seat preferred"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "status": "CONFIRMED",
    "confirmationCode": "BK-2025-001"
  }
}
```

#### PUT /api/bookings/[id]
Update an existing booking.

**Request:**
```json
{
  "startTime": "10:00",
  "endTime": "18:00",
  "notes": "Updated notes"
}
```

#### DELETE /api/bookings/[id]
Cancel a booking.

**Response:**
```json
{
  "success": true,
  "message": "Booking cancelled successfully"
}
```

#### GET /api/bookings/conflicts
Check for booking conflicts.

**Query Parameters:**
- `deskId` - Desk to check
- `date` - Date to check
- `startTime` - Start time
- `endTime` - End time

**Response:**
```json
{
  "success": true,
  "hasConflict": false,
  "conflicts": []
}
```

### Desks

#### GET /api/desks
List all desks with availability.

**Query Parameters:**
- `locationId` - Filter by location
- `available` - Filter by availability (true/false)
- `date` - Check availability for specific date
- `equipment` - Filter by equipment (comma-separated)

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "name": "Desk A1",
      "locationId": "uuid",
      "floor": 1,
      "section": "A",
      "equipment": ["monitor", "standing-desk"],
      "isAvailable": true,
      "location": {
        "name": "Main Office",
        "address": "123 Main St"
      }
    }
  ]
}
```

#### GET /api/desks/[id]
Get specific desk details.

#### POST /api/desks
Create a new desk (Admin only).

**Request:**
```json
{
  "name": "Desk B2",
  "locationId": "uuid",
  "floor": 2,
  "section": "B",
  "equipment": ["monitor", "webcam"],
  "capacity": 1
}
```

#### PUT /api/desks/[id]
Update desk information (Admin only).

#### DELETE /api/desks/[id]
Remove a desk (Admin only).

#### GET /api/desks/[id]/availability
Check desk availability for a date range.

**Query Parameters:**
- `startDate` - Start date (ISO 8601)
- `endDate` - End date (ISO 8601)

**Response:**
```json
{
  "success": true,
  "data": {
    "deskId": "uuid",
    "availability": [
      {
        "date": "2025-01-30",
        "slots": [
          {
            "start": "09:00",
            "end": "12:00",
            "available": true
          },
          {
            "start": "12:00",
            "end": "17:00",
            "available": false
          }
        ]
      }
    ]
  }
}
```

### Locations

#### GET /api/locations
List all office locations.

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "name": "Main Office",
      "address": "123 Main St",
      "city": "San Francisco",
      "country": "USA",
      "timezone": "America/Los_Angeles",
      "capacity": 100,
      "amenities": ["parking", "cafeteria", "gym"],
      "operatingHours": {
        "monday": { "open": "08:00", "close": "18:00" },
        "tuesday": { "open": "08:00", "close": "18:00" }
      }
    }
  ]
}
```

#### GET /api/locations/[id]
Get specific location details.

#### POST /api/locations
Create a new location (Admin only).

#### PUT /api/locations/[id]
Update location information (Admin only).

#### DELETE /api/locations/[id]
Remove a location (Admin only).

#### GET /api/locations/[id]/occupancy
Get real-time occupancy for a location.

**Response:**
```json
{
  "success": true,
  "data": {
    "locationId": "uuid",
    "totalDesks": 50,
    "occupiedDesks": 30,
    "availableDesks": 20,
    "occupancyRate": 0.6,
    "peakHours": ["09:00-11:00", "14:00-16:00"]
  }
}
```

### Analytics

#### GET /api/analytics/dashboard
Get dashboard metrics.

**Query Parameters:**
- `startDate` - Start date for metrics
- `endDate` - End date for metrics
- `locationId` - Filter by location

**Response:**
```json
{
  "success": true,
  "data": {
    "summary": {
      "totalBookings": 1250,
      "activeUsers": 150,
      "averageOccupancy": 0.75,
      "peakDay": "Wednesday"
    },
    "trends": {
      "daily": [...],
      "weekly": [...],
      "monthly": [...]
    },
    "topDesks": [...],
    "topUsers": [...]
  }
}
```

#### GET /api/analytics/reports/occupancy
Generate occupancy report.

#### GET /api/analytics/reports/utilization
Generate utilization report.

#### GET /api/analytics/trends
Get booking trends analysis.

**Response:**
```json
{
  "success": true,
  "data": {
    "period": "monthly",
    "trends": [
      {
        "month": "2025-01",
        "bookings": 450,
        "uniqueUsers": 89,
        "avgDuration": 6.5,
        "growth": 0.12
      }
    ],
    "predictions": {
      "nextMonth": {
        "expectedBookings": 500,
        "confidence": 0.85
      }
    }
  }
}
```

### Check-ins

#### POST /api/checkins
Check in to a desk.

**Request:**
```json
{
  "bookingId": "uuid",
  "location": {
    "latitude": 37.7749,
    "longitude": -122.4194
  }
}
```

#### POST /api/checkins/[id]/checkout
Check out from a desk.

#### GET /api/checkins/active
Get active check-ins.

### Real-time Events (SSE)

#### GET /api/events
Subscribe to real-time updates via Server-Sent Events.

**Event Types:**
- `booking-created` - New booking created
- `booking-updated` - Booking modified
- `booking-cancelled` - Booking cancelled
- `desk-status` - Desk availability changed
- `occupancy-update` - Location occupancy changed
- `system-notification` - System-wide notifications

**Event Format:**
```
event: booking-created
data: {"bookingId":"uuid","deskId":"uuid","userId":"uuid"}

event: desk-status
data: {"deskId":"uuid","available":false}

event: heartbeat
data: {"timestamp":"2025-01-30T12:00:00Z"}
```

**Connection Example:**
```javascript
const eventSource = new EventSource('/api/events');

eventSource.addEventListener('booking-created', (event) => {
  const data = JSON.parse(event.data);
  console.log('New booking:', data);
});

eventSource.addEventListener('error', (error) => {
  console.error('SSE error:', error);
});
```

### Admin Endpoints

All admin endpoints require ADMIN role.

#### GET /api/admin/users
List all users with details.

#### PUT /api/admin/users/[id]
Update user information and roles.

#### DELETE /api/admin/users/[id]
Delete a user account.

#### GET /api/admin/system/stats
Get system statistics.

**Response:**
```json
{
  "success": true,
  "data": {
    "users": {
      "total": 500,
      "active": 450,
      "admins": 5
    },
    "bookings": {
      "total": 15000,
      "thisMonth": 1200,
      "cancelled": 150
    },
    "desks": {
      "total": 200,
      "active": 195,
      "maintenance": 5
    },
    "system": {
      "uptime": 2592000,
      "version": "1.0.0",
      "database": "healthy",
      "cache": "connected"
    }
  }
}
```

#### POST /api/admin/maintenance
Toggle maintenance mode.

#### GET /api/admin/audit-log
Get system audit log.

### Health & Status

#### GET /api/health
Check API health status.

**Response:**
```json
{
  "status": "healthy",
  "timestamp": "2025-01-30T12:00:00Z",
  "services": {
    "database": "connected",
    "cache": "connected",
    "auth": "operational"
  },
  "version": "1.0.0"
}
```

## Error Responses

All error responses follow this format:

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {
      "field": "Additional context"
    }
  }
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|------------|-------------|
| `UNAUTHORIZED` | 401 | Authentication required |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `NOT_FOUND` | 404 | Resource not found |
| `VALIDATION_ERROR` | 400 | Invalid request data |
| `CONFLICT` | 409 | Resource conflict (e.g., double booking) |
| `RATE_LIMITED` | 429 | Too many requests |
| `SERVER_ERROR` | 500 | Internal server error |

## Rate Limiting

API endpoints are rate-limited to prevent abuse:

- **Standard endpoints**: 100 requests per minute
- **Analytics endpoints**: 20 requests per minute
- **Admin endpoints**: 50 requests per minute
- **SSE connections**: 5 concurrent connections per user

Rate limit headers:
```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1706620800
```

## Pagination

List endpoints support pagination:

```
GET /api/bookings?limit=20&offset=40
```

Response includes metadata:
```json
{
  "metadata": {
    "total": 200,
    "limit": 20,
    "offset": 40,
    "hasMore": true
  }
}
```

## Webhooks

Configure webhooks for event notifications:

```json
{
  "url": "https://your-webhook.com/endpoint",
  "events": ["booking.created", "booking.cancelled"],
  "secret": "webhook-secret"
}
```

## SDK Examples

### JavaScript/TypeScript
```typescript
import { OfficeTrackerClient } from '@office-tracker/sdk';

const client = new OfficeTrackerClient({
  apiKey: 'your-api-key',
  baseUrl: 'https://api.office-tracker.com'
});

// Create booking
const booking = await client.bookings.create({
  deskId: 'desk-123',
  date: '2025-01-30',
  startTime: '09:00',
  endTime: '17:00'
});

// Get analytics
const analytics = await client.analytics.getDashboard({
  startDate: '2025-01-01',
  endDate: '2025-01-31'
});
```

### cURL Examples

```bash
# Get available desks
curl -X GET "https://api.office-tracker.com/api/desks?available=true&date=2025-01-30" \
  -H "Authorization: Bearer YOUR_TOKEN"

# Create booking
curl -X POST "https://api.office-tracker.com/api/bookings" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "deskId": "desk-123",
    "date": "2025-01-30",
    "startTime": "09:00",
    "endTime": "17:00"
  }'

# Subscribe to SSE events
curl -N -H "Authorization: Bearer YOUR_TOKEN" \
  "https://api.office-tracker.com/api/events"
```

## API Versioning

The API uses URL versioning for major versions:

```
/api/v1/bookings  (current)
/api/v2/bookings  (future)
```

Version information is included in responses:
```json
{
  "metadata": {
    "apiVersion": "1.0.0",
    "deprecated": false
  }
}
```

---
*Part of the Office Tracker Development Documentation*