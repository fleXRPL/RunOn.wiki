# Testing Strategy

## Overview
RunOn! implements a comprehensive testing strategy following the Testing Pyramid principle, ensuring high-quality code through multiple testing layers.

## Testing Pyramid
```mermaid
graph TD
    E2E[End-to-End Tests] --> Integration[Integration Tests]
    Integration --> Unit[Unit Tests]
    
    classDef small fill:#ff9999,stroke:#333,stroke-width:2px,color:#000;
    classDef medium fill:#99ff99,stroke:#333,stroke-width:2px,color:#000;
    classDef large fill:#9999ff,stroke:#333,stroke-width:2px,color:#000;
    
    class E2E small;
    class Integration medium;
    class Unit large;
```

## Test Categories

### 1. Unit Tests
```kotlin
@Test
fun `event filtering returns correct results`() {
    // Given
    val repository = FakeEventRepository()
    val useCase = GetEventsUseCase(repository)
    val criteria = EventSearchCriteria(
        location = Location(0.0, 0.0),
        radius = 10.0,
        eventType = EventType.RACE
    )

    // When
    val results = useCase.execute(criteria)

    // Then
    assertThat(results).hasSize(2)
    assertThat(results.all { it.type == EventType.RACE }).isTrue()
}
```

#### Focus Areas
- ViewModels
- Use Cases
- Repository Implementations
- Utility Functions
- Data Transformations

#### Tools & Frameworks
- JUnit 5
- Mockk
- Truth
- Turbine
- Coroutines Test

### 2. Integration Tests
```kotlin
@Test
fun `event registration flow completes successfully`() {
    runTest {
        // Given
        val eventRepository = RealEventRepository(api, db)
        val paymentRepository = RealPaymentRepository(api)
        val registrationUseCase = EventRegistrationUseCase(
            eventRepository,
            paymentRepository
        )

        // When
        val result = registrationUseCase.execute(
            eventId = "event_123",
            userId = "user_456"
        )

        // Then
        assertThat(result).isInstanceOf(Success::class.java)
        verify(exactly = 1) { db.insertRegistration(any()) }
    }
}
```

#### Focus Areas
- Repository Implementations
- Database Operations
- API Integration
- Feature Workflows
- Service Integration

#### Tools & Frameworks
- Hilt Testing
- Room InMemory Database
- MockWebServer
- Espresso
- WorkManager Testing

### 3. UI Tests
```kotlin
@Test
fun `event list displays and filters correctly`() {
    // Given
    launchEventListScreen()

    // When
    onView(withId(R.id.filterChip))
        .perform(click())
    onView(withText("5K"))
        .perform(click())

    // Then
    onView(withId(R.id.eventList))
        .check(hasItemCount(5))
        .check(atPosition(0, hasDescendant(withText("Park Run"))))
}
```

#### Focus Areas
- Screen Navigation
- User Interactions
- State Management
- Error States
- Visual Consistency

#### Tools & Frameworks
- Compose Testing
- Espresso
- Screenshot Testing
- Accessibility Scanner
- UI Automator

### 4. End-to-End Tests
```kotlin
@Test
fun `complete user journey test`() {
    // User registration
    onView(withId(R.id.registerButton)).perform(click())
    fillRegistrationForm()
    
    // Event discovery
    onView(withId(R.id.searchBar)).perform(typeText("marathon"))
    onView(withId(R.id.eventList)).perform(clickItemAtPosition(0))
    
    // Event registration
    onView(withId(R.id.registerForEventButton)).perform(click())
    completePayment()
    
    // Verify registration
    onView(withId(R.id.myEventsTab)).perform(click())
    onView(withId(R.id.registeredEventsList))
        .check(matches(hasDescendant(withText("Marathon 2025"))))
}
```

## Test Coverage Requirements

### Minimum Coverage Targets
```yaml
coverage:
  unit_tests: 80%
  integration_tests: 70%
  ui_tests: 60%
  critical_paths: 90%
```

### Critical Paths
- User Authentication
- Event Registration
- Payment Processing
- Data Synchronization

## Test Automation

### CI/CD Integration
```yaml
test_workflow:
  stages:
    - unit_tests:
        runs_on: push
    - integration_tests:
        runs_on: pull_request
    - ui_tests:
        runs_on: release
```

### Performance Testing
- Launch Time Measurement
- Memory Usage Monitoring
- Network Call Latency
- Frame Rate Testing
- Battery Consumption

## Test Data Management

### Test Data Sources
```kotlin
object TestData {
    val events = listOf(
        Event(
            id = "evt_1",
            title = "Test Marathon",
            date = LocalDateTime.now().plusDays(30)
            // ... other properties
        )
    )
    
    val users = listOf(
        User(
            id = "usr_1",
            email = "test@example.com"
            // ... other properties
        )
    )
}
```

### Data Factories
```kotlin
class EventFactory {
    fun createEvent(
        type: EventType = EventType.RACE,
        distance: Distance = Distance.MARATHON
    ): Event {
        return Event(
            id = UUID.randomUUID().toString(),
            title = "Test Event ${Random.nextInt(1000)}",
            // ... other properties
        )
    }
}
```

## Testing Guidelines

### Best Practices
1. Follow AAA (Arrange-Act-Assert) pattern
2. One assertion per test
3. Meaningful test names
4. Independent test cases
5. Clean test data after execution

### Code Quality
```kotlin
@Test
fun `event registration validates input correctly`() {
    // GIVEN
    val validator = EventRegistrationValidator()
    val invalidInput = EventRegistrationInput(
        participantName = "",
        email = "invalid-email"
    )

    // WHEN
    val result = validator.validate(invalidInput)

    // THEN
    assertThat(result.isValid).isFalse()
    assertThat(result.errors).containsExactly(
        ValidationError.EMPTY_NAME,
        ValidationError.INVALID_EMAIL
    )
}
```

## Reporting

### Test Reports
- JUnit XML Reports
- HTML Test Reports
- Coverage Reports
- Screenshot Comparisons

### Metrics
- Test Success Rate
- Coverage Trends
- Test Execution Time
- Flaky Test Detection

## Maintenance

### Regular Tasks
- Update Test Data
- Review Flaky Tests
- Update Screenshots
- Maintain Mock Responses

### Documentation
- Test Cases
- Setup Instructions
- Troubleshooting Guide
- Best Practices 