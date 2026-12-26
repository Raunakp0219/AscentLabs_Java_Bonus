# Campus Events API

Small Spring Boot REST API for creating campus events and registering attendees. Data is held only in memory, so it is cleared whenever the application stops.

## Requirements

- Java 17 or newer
- Maven (or use the included Maven Wrapper)

## Run

```powershell
.\mvnw.cmd spring-boot:run
```

The API runs at `http://localhost:8081`. Port 8081 is configured because port 8080 is already used by another local process.

## Endpoints

| Method | Path | Success | Purpose |
| --- | --- | --- | --- |
| POST | `/api/events` | 201 Created | Create an event |
| GET | `/api/events` | 200 OK | List all events |
| GET | `/api/events/{id}` | 200 OK | Get one event |
| POST | `/api/events/{id}/register` | 200 OK | Register an attendee |

`POST /api/events/{id}/register` returns `404` for an unknown event, `409` if it is full or the email is already registered, and `400` for invalid JSON fields. Event creation also returns `400` for invalid input.

## Example requests

```powershell
# Create an event
curl.exe -i -X POST http://localhost:8081/api/events `
  -H "Content-Type: application/json" `
  -d '{"title":"Robotics Workshop","description":"Build a line-following robot.","location":"Engineering Lab 2","date":"2030-05-15T14:00:00","capacity":2}'

# List events and get event 1
curl.exe http://localhost:8081/api/events
curl.exe http://localhost:8081/api/events/1

# Register an attendee
curl.exe -i -X POST http://localhost:8081/api/events/1/register `
  -H "Content-Type: application/json" `
  -d '{"name":"Asha Patel","email":"asha@example.edu"}'
```

## Project layout

- `CampusEventsApplication.java` starts Spring Boot and component scanning.
- `EventController.java` defines the HTTP routes and validates request bodies with `@Valid`.
- `EventService.java` owns the in-memory map, creates IDs, and applies capacity and duplicate-email rules atomically.
- `Event.java` and `Registration.java` are immutable response data records.
- `EventRequest.java` and `RegistrationRequest.java` are input records with validation annotations.
- `ApiExceptionHandler.java` maps expected errors to JSON responses; `ApiError.java` defines that JSON shape.
- `EventNotFoundException.java` and `RegistrationConflictException.java` represent the two domain failures.
