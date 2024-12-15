# Data Models

## Overview
This document details the data models used throughout the RunOn! application, including database schemas, API DTOs, and domain models.

## Domain Models

### 1. Event
```kotlin
data class Event(
    val id: String,
    val title: String,
    val description: String,
    val date: LocalDateTime,
    val location: Location,
    val distance: Distance,
    val eventType: EventType,
    val organizer: Organizer,
    val price: Price?,
    val registrationDeadline: LocalDateTime?,
    val participantLimit: Int?,
    val currentParticipants: Int,
    val status: EventStatus,
    val tags: List<String>,
    val imageUrl: String?,
    val websiteUrl: String?,
    val createdAt: Instant,
    val updatedAt: Instant
)

data class Location(
    val name: String,
    val address: String,
    val city: String,
    val state: String,
    val country: String,
    val postalCode: String,
    val coordinates: Coordinates
)

data class Coordinates(
    val latitude: Double,
    val longitude: Double
)

data class Distance(
    val value: Double,
    val unit: DistanceUnit
)

enum class DistanceUnit {
    KILOMETERS,
    MILES
}

enum class EventType {
    RACE,
    FUN_RUN,
    TRAINING,
    CHARITY,
    ULTRA,
    TRAIL,
    TRACK
}

enum class EventStatus {
    UPCOMING,
    ONGOING,
    COMPLETED,
    CANCELLED,
    SOLD_OUT
}
```

### 2. User
```kotlin
data class User(
    val id: String,
    val email: String,
    val profile: UserProfile,
    val preferences: UserPreferences,
    val stats: UserStats,
    val createdAt: Instant,
    val updatedAt: Instant
)

data class UserProfile(
    val displayName: String,
    val firstName: String?,
    val lastName: String?,
    val bio: String?,
    val avatarUrl: String?,
    val location: Location?
)

data class UserPreferences(
    val preferredDistances: List<Distance>,
    val preferredEventTypes: List<EventType>,
    val maxTravelDistance: Distance,
    val preferredLocation: Location?,
    val notificationSettings: NotificationSettings
)

data class UserStats(
    val eventsParticipated: Int,
    val totalDistance: Distance,
    val achievements: List<Achievement>
)
```

## Database Schemas

### 1. DynamoDB Tables

#### Events Table
```json
{
  "TableName": "Events",
  "KeySchema": [
    {
      "AttributeName": "id",
      "KeyType": "HASH"
    }
  ],
  "AttributeDefinitions": [
    {
      "AttributeName": "id",
      "AttributeType": "S"
    },
    {
      "AttributeName": "date",
      "AttributeType": "S"
    },
    {
      "AttributeName": "location",
      "AttributeType": "S"
    }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "DateLocationIndex",
      "KeySchema": [
        {
          "AttributeName": "date",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "location",
          "KeyType": "RANGE"
        }
      ]
    }
  ]
}
```

#### Users Table
```json
{
  "TableName": "Users",
  "KeySchema": [
    {
      "AttributeName": "id",
      "KeyType": "HASH"
    }
  ],
  "AttributeDefinitions": [
    {
      "AttributeName": "id",
      "AttributeType": "S"
    },
    {
      "AttributeName": "email",
      "AttributeType": "S"
    }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "EmailIndex",
      "KeySchema": [
        {
          "AttributeName": "email",
          "KeyType": "HASH"
        }
      ]
    }
  ]
}
```

## API DTOs

### 1. Request DTOs
```kotlin
data class CreateEventRequest(
    val title: String,
    val description: String,
    val date: String,
    val location: LocationDto,
    val distance: DistanceDto,
    val eventType: String,
    val price: PriceDto?,
    val registrationDeadline: String?,
    val participantLimit: Int?
)

data class UpdateEventRequest(
    val id: String,
    val title: String?,
    val description: String?,
    val date: String?,
    val location: LocationDto?,
    val distance: DistanceDto?,
    val eventType: String?,
    val price: PriceDto?,
    val registrationDeadline: String?,
    val participantLimit: Int?
)
```

### 2. Response DTOs
```kotlin
data class EventResponse(
    val id: String,
    val title: String,
    val description: String,
    val date: String,
    val location: LocationDto,
    val distance: DistanceDto,
    val eventType: String,
    val organizer: OrganizerDto,
    val price: PriceDto?,
    val registrationDeadline: String?,
    val participantLimit: Int?,
    val currentParticipants: Int,
    val status: String,
    val tags: List<String>,
    val imageUrl: String?,
    val websiteUrl: String?
)

data class UserProfileResponse(
    val id: String,
    val displayName: String,
    val bio: String?,
    val avatarUrl: String?,
    val stats: UserStatsDto
)
```

## Room Database Entities

### 1. Event Entity
```kotlin
@Entity(tableName = "events")
data class EventEntity(
    @PrimaryKey
    val id: String,
    val title: String,
    val description: String,
    val date: Long,
    val locationJson: String,
    val distanceValue: Double,
    val distanceUnit: String,
    val eventType: String,
    val organizerJson: String,
    val priceJson: String?,
    val registrationDeadline: Long?,
    val participantLimit: Int?,
    val currentParticipants: Int,
    val status: String,
    val tagsJson: String,
    val imageUrl: String?,
    val websiteUrl: String?,
    val createdAt: Long,
    val updatedAt: Long
)
```

### 2. User Entity
```kotlin
@Entity(tableName = "users")
data class UserEntity(
    @PrimaryKey
    val id: String,
    val email: String,
    val profileJson: String,
    val preferencesJson: String,
    val statsJson: String,
    val createdAt: Long,
    val updatedAt: Long
)
```

## Data Mappers

### 1. Event Mappers
```kotlin
fun EventEntity.toDomain(): Event {
    return Event(
        id = id,
        title = title,
        description = description,
        date = LocalDateTime.ofInstant(
            Instant.ofEpochMilli(date),
            ZoneId.systemDefault()
        ),
        location = Json.decodeFromString(locationJson),
        // ... other mappings
    )
}

fun Event.toEntity(): EventEntity {
    return EventEntity(
        id = id,
        title = title,
        description = description,
        date = date.toInstant(ZoneOffset.UTC).toEpochMilli(),
        locationJson = Json.encodeToString(location),
        // ... other mappings
    )
}
```

## Data Validation

### 1. Validation Rules
```kotlin
object ValidationRules {
    const val MIN_TITLE_LENGTH = 3
    const val MAX_TITLE_LENGTH = 100
    const val MAX_DESCRIPTION_LENGTH = 1000
    const val MIN_PRICE = 0.0
    const val MAX_PARTICIPANTS = 50000
}
```

### 2. Validation Extensions
```kotlin
fun CreateEventRequest.validate(): Result<Unit> {
    return runCatching {
        require(title.length in MIN_TITLE_LENGTH..MAX_TITLE_LENGTH) {
            "Title length must be between $MIN_TITLE_LENGTH and $MAX_TITLE_LENGTH"
        }
        // ... other validations
    }
}
```
