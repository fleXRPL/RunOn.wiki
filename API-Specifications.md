# API Specifications

## Overview
The RunOn! API follows REST principles and uses JSON for request/response payloads. All endpoints are secured using AWS Cognito authentication.

## Base URL
```
https://api.runon.app/v1
```

## Authentication
All requests must include an Authorization header with a valid JWT token:
```http
Authorization: Bearer <token>
```

## Endpoints

### Events

#### 1. List Events
```http
GET /events
```

**Query Parameters:**
```typescript
{
  location?: string;        // City or coordinates
  radius?: number;          // Search radius in km
  date?: string;            // ISO date string
  type?: EventType;         // Race, FunRun, etc.
  distance?: number;        // Distance in km
  page?: number;            // Page number (default: 1)
  limit?: number;          // Items per page (default: 20)
}
```

**Response:**
```json
{
  "data": [
    {
      "id": "evt_123",
      "title": "City Marathon 2025",
      "description": "Annual city marathon",
      "date": "2025-03-15T08:00:00Z",
      "location": {
        "name": "City Center",
        "coordinates": {
          "latitude": 40.7128,
          "longitude": -74.0060
        }
      },
      "distance": {
        "value": 42.2,
        "unit": "KILOMETERS"
      }
    }
  ],
  "pagination": {
    "currentPage": 1,
    "totalPages": 5,
    "totalItems": 100
  }
}
```

#### 2. Get Event Details
```http
GET /events/{eventId}
```

**Response:**
```json
{
  "id": "evt_123",
  "title": "City Marathon 2025",
  "description": "Annual city marathon",
  "date": "2025-03-15T08:00:00Z",
  "location": {
    "name": "City Center",
    "address": "123 Main St",
    "city": "New York",
    "state": "NY",
    "country": "USA",
    "postalCode": "10001",
    "coordinates": {
      "latitude": 40.7128,
      "longitude": -74.0060
    }
  },
  "distance": {
    "value": 42.2,
    "unit": "KILOMETERS"
  },
  "eventType": "RACE",
  "organizer": {
    "id": "org_123",
    "name": "City Sports Association",
    "contact": {
      "email": "info@citysports.org",
      "phone": "+1234567890"
    }
  },
  "price": {
    "amount": 50.00,
    "currency": "USD"
  },
  "registrationDeadline": "2025-03-01T23:59:59Z",
  "participantLimit": 1000,
  "currentParticipants": 750,
  "status": "UPCOMING"
}
```

#### 3. Create Event
```http
POST /events
```

**Request Body:**
```json
{
  "title": "New Marathon Event",
  "description": "Description of the event",
  "date": "2025-04-01T09:00:00Z",
  "location": {
    "name": "Central Park",
    "address": "Central Park West",
    "city": "New York",
    "state": "NY",
    "country": "USA",
    "postalCode": "10024",
    "coordinates": {
      "latitude": 40.7829,
      "longitude": -73.9654
    }
  },
  "distance": {
    "value": 42.2,
    "unit": "KILOMETERS"
  },
  "eventType": "RACE",
  "price": {
    "amount": 45.00,
    "currency": "USD"
  },
  "registrationDeadline": "2025-03-15T23:59:59Z",
  "participantLimit": 500
}
```

### User Management

#### 1. Get User Profile
```http
GET /users/{userId}
```

**Response:**
```json
{
  "id": "usr_123",
  "displayName": "JohnRunner",
  "profile": {
    "firstName": "John",
    "lastName": "Doe",
    "bio": "Marathon enthusiast",
    "avatarUrl": "https://example.com/avatar.jpg",
    "location": {
      "city": "New York",
      "country": "USA"
    }
  },
  "stats": {
    "eventsParticipated": 12,
    "totalDistance": {
      "value": 126.6,
      "unit": "KILOMETERS"
    },
    "achievements": [
      {
        "id": "ach_123",
        "name": "Marathon Finisher",
        "description": "Completed first marathon",
        "dateEarned": "2024-12-01T14:30:00Z"
      }
    ]
  }
}
```

#### 2. Update User Preferences
```http
PATCH /users/{userId}/preferences
```

**Request Body:**
```json
{
  "preferredDistances": [
    {
      "value": 42.2,
      "unit": "KILOMETERS"
    },
    {
      "value": 21.1,
      "unit": "KILOMETERS"
    }
  ],
  "preferredEventTypes": ["RACE", "TRAIL"],
  "maxTravelDistance": {
    "value": 50,
    "unit": "KILOMETERS"
  },
  "notificationSettings": {
    "eventReminders": true,
    "registrationDeadlines": true,
    "friendActivity": true
  }
}
```

### Event Registration

#### 1. Register for Event
```http
POST /events/{eventId}/registrations
```

**Request Body:**
```json
{
  "userId": "usr_123",
  "registrationType": "STANDARD",
  "additionalInfo": {
    "shirtSize": "M",
    "emergencyContact": {
      "name": "Jane Doe",
      "phone": "+1234567890"
    }
  }
}
```

## Error Responses

### Standard Error Format
```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Invalid request parameters",
    "details": [
      {
        "field": "date",
        "message": "Must be a future date"
      }
    ]
  }
}
```

### Common Error Codes
```typescript
enum ErrorCode {
  INVALID_REQUEST = "INVALID_REQUEST",
  UNAUTHORIZED = "UNAUTHORIZED",
  FORBIDDEN = "FORBIDDEN",
  NOT_FOUND = "NOT_FOUND",
  CONFLICT = "CONFLICT",
  INTERNAL_ERROR = "INTERNAL_ERROR"
}
```

## Rate Limiting
- 100 requests per minute per user
- 1000 requests per hour per user
- Headers included in response:
```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640995200
```

## Versioning
API versioning is handled through the URL path:
```
/v1/ - Current stable version
/v2/ - Beta features (if available)
```

## Pagination
All list endpoints support pagination with the following parameters:
```typescript
{
  page: number;      // Page number (1-based)
  limit: number;     // Items per page (default: 20, max: 100)
}
```

## Data Types
```typescript
type UUID = string;
type ISO8601 = string;
type Currency = string; // ISO 4217
type CountryCode = string; // ISO 3166-1 alpha-2
```
