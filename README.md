# Smart Campus API

A RESTful API built with JAX-RS (Jersey) for managing Rooms and Sensors
across a university Smart Campus system. Built for the 5COSC022W Client-Server
Architectures module at the University of Westminster.

---

## API Overview

This API provides endpoints to:
- Manage campus **Rooms** (create, retrieve, delete)
- Manage **Sensors** deployed in rooms (create, retrieve, filter by type)
- Record and retrieve **Sensor Readings** with historical logging
- Handle errors gracefully with custom exception mappers
- Log all requests and responses via JAX-RS filters

**Base URL:** `http://localhost:8080/smart-campus-api/api/v1`

**Technology Stack:**
- JAX-RS with Jersey 2.41
- Apache Tomcat 9
- In-memory storage using HashMap and ArrayList (no database)
- Jackson for JSON serialization

---

## How to Build and Run

### Prerequisites
- Java 25
- Apache NetBeans IDE
- Apache Tomcat 9 (configured inside NetBeans)
- Apache Maven (built into NetBeans)

### Steps

1. Clone the repository:
```bash
git clone https://github.com/ranuthi-12/smart-campus-api.git
```

2. Open NetBeans IDE

3. Click **File** → **Open Project**

4. Navigate to the cloned `smart-campus-api` folder and click **Open Project**

5. Wait for NetBeans to load all Maven dependencies automatically
   (you will see a progress bar at the bottom)

6. Right-click the project name `smart-campus-api` in the Projects panel

7. Click **Clean and Build**
   - Wait for `BUILD SUCCESS` in the Output panel

8. Right-click the project name again

9. Click **Run**
   - NetBeans will automatically deploy to Tomcat and start the server

10. Once you see `BUILD SUCCESS` and `Deployment done` in the Output panel,
    open your browser and go to:
http://localhost:8080/smart-campus-api/api/v1

You should see the discovery endpoint response:
```json

{
  "contact": "admin@smartcampus.ac.uk",
  "resources": {
    "rooms": "/api/v1/rooms",
    "sensors": "/api/v1/sensors"
  },
  "api": "Smart Campus API",
  "version": "1.0"
}
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/v1 | Discovery endpoint |
| GET | /api/v1/rooms | Get all rooms |
| POST | /api/v1/rooms | Create a new room |
| GET | /api/v1/rooms/{roomId} | Get room by ID |
| DELETE | /api/v1/rooms/{roomId} | Delete a room |
| GET | /api/v1/sensors | Get all sensors (optional ?type= filter) |
| POST | /api/v1/sensors | Create a new sensor |
| GET | /api/v1/sensors/{sensorId} | Get sensor by ID |
| GET | /api/v1/sensors/{sensorId}/readings | Get all readings for a sensor |
| POST | /api/v1/sensors/{sensorId}/readings | Add a new reading |

---

## Sample Curl Commands

### 1. Discovery Endpoint
```bash
curl -X GET http://localhost:8080/smart-campus-api/api/v1
```

### 2. Get all Rooms
```bash
curl -X GET http://localhost:8080/smart-campus-api/api/v1/rooms
```

### 3. Create a new Room
```bash
curl -X POST http://localhost:8080/smart-campus-api/api/v1/rooms \
  -H "Content-Type: application/json" \
  -d '{"id":"HALL-101","name":"Main Hall","capacity":100}'
```

### 4. Get all Sensors filtered by type
```bash
curl -X GET "http://localhost:8080/smart-campus-api/api/v1/sensors?type=CO2"
```

### 5. Post a new Sensor Reading
```bash
curl -X POST http://localhost:8080/smart-campus-api/api/v1/sensors/TEMP-001/readings \
  -H "Content-Type: application/json" \
  -d '{"value":25.5}'
```

### 6. Try deleting a Room that has Sensors (409 Conflict)
```bash
curl -X DELETE http://localhost:8080/smart-campus-api/api/v1/rooms/LIB-301
```

### 7. Try creating a Sensor with invalid roomId (422 Unprocessable Entity)
```bash
curl -X POST http://localhost:8080/smart-campus-api/api/v1/sensors \
  -H "Content-Type: application/json" \
  -d '{"id":"TEMP-999","type":"Temperature","status":"ACTIVE","currentValue":0.0,"roomId":"FAKE-ROOM"}'
```

---


## Report: Answers to Conceptual Questions

Part 1 — Setup & Discovery
Q1.1: Explain the default lifecycle of a JAX-RS Resource class. Is a new instance created per request or is it a singleton? How does this impact in-memory data management?

By default, JAX-RS follows a per-request lifecycle, meaning the runtime instantiates a brand new resource class object for every single incoming HTTP request, and discards it immediately after the response is sent. This is the opposite of a singleton, no state is preserved inside the resource class between calls.
This architectural decision has a critical implication for in memory data management. If shared data such as our rooms or sensors HashMap were declared as instance fields inside the resource class, every new request would create a fresh empty map, making all previously stored data permanently invisible to subsequent requests. This would make the API completely stateless and broken for any real use case.
To solve this, we use the Singleton pattern in our DataStore class. The DataStore is instantiated exactly once via a static getInstance() method, and lives for the entire lifetime of the application. Every resource class calls DataStore.getInstance() to access the same shared data. Since multiple requests can arrive concurrently each handled by a separate thread there is also a risk of race conditions when two requests try to modify the HashMap simultaneously. To prevent this in a production system, ConcurrentHashMap should be used instead of HashMap or synchronized blocks should wrap critical write operations. This ensures thread safe access without data corruption or loss.

Q1.2: Why is HATEOAS considered a hallmark of advanced RESTful design? How does it benefit client developers compared to static documentation?

HATEOAS - Hypermedia as the Engine of Application State is the principle that API responses should contain not just data, but also links and actions that tell the client what it can do next. For example, a response for a room might include a link to view its sensors, a link to delete it and a link back to the full rooms collection. The client never needs to construct a URL manually  it simply follows the links provided.
This is considered the highest maturity level of REST design (Level 3 in the Richardson Maturity Model) because it makes the API truly self describing at runtime. Compared to static documentation, HATEOAS offers several concrete advantages for client developers. First, it eliminates hardcoded URL patterns ,if the server changes a route, clients following links continue to work without any code changes. Second, it reduces the cognitive burden on developers, since they can discover available actions by inspecting responses rather than reading separate docs that may be outdated. Third, it enables dynamic client behaviour. A client can show or hide UI buttons based on which links are present in the response, making the interface driven by server side business rules rather than assumptions baked into the client code.

Part 2 — Room Management
Q2.1: What are the implications of returning only IDs versus returning full room objects in a list?

Returning only IDs is bandwidth-efficient and fast for the initial request, but it forces the client to make a separate HTTP request for each room to get its details, a pattern known as the N+1 problem. For a campus with 500 rooms, this could mean 501 HTTP requests just to render a list, dramatically increasing latency and server load.
Returning full room objects in the list costs more bandwidth per response but eliminates all follow-up requests. The client receives everything it needs in a single round trip. For our Smart Campus API, this is clearly the better design , a facilities manager viewing a room dashboard needs room names, capacities, and sensor counts immediately, not just opaque ID strings. The additional payload size is negligible compared to the latency cost of hundreds of extra requests. In advanced implementations, a middle ground using sparse fieldsets (allowing clients to specify which fields they need via query parameters) provides the best of both approaches.

Q2.2: Is the DELETE operation idempotent in your implementation? Justify with what happens across multiple identical DELETE requests.

Yes, our DELETE implementation is idempotent, which correctly aligns with the HTTP specification. Idempotency means that making the same request multiple times produces the same server state as making it once , regardless of whether the response codes differ.
In our implementation, the first DELETE /rooms/{roomId} for a valid, empty room removes it from the DataStore and returns 200 OK. If the same DELETE request is sent a second time, the room no longer exists in the map, so the server returns 404 Not Found. Critically, the server state has not changed between the first and second call , the room was already gone. This satisfies the idempotency contract. The 404 response on repeat calls is expected and correct behaviour idempotency does not require identical response codes, only identical end state. Our additional business constraint  blocking deletion of rooms that still contain sensors. Also upholds idempotency, since blocked deletions leave the server state unchanged across any number of repeat attempts.

Part 3 — Sensor Operations
Q3.1: What are the technical consequences if a client sends data in a format other than JSON to a @Consumes(APPLICATION_JSON) endpoint?
The @Consumes(MediaType.APPLICATION_JSON) annotation instructs the JAX-RS runtime to only accept requests where the Content-Type header is exactly application/json. If a client sends data with a different content type , such as text/plain, application/xml or even no Content-Type header at all ,the JAX-RS framework intercepts the request before it reaches our method and automatically returns an HTTP 415 Unsupported Media Type response.
This is a key feature of the JAX-RS content negotiation system. The framework acts as a gatekeeper, meaning our business logic is never executed with malformed or unexpected input. This is important for security and robustness ,our Jackson deserializer will not attempt to parse XML or plain text as a Room or Sensor object, preventing unexpected exceptions. If no @Consumes annotation were present, the framework would attempt to process any content type, potentially throwing unhandled deserialization exceptions that would bubble up as 500 errors rather than the semantically correct 415.

Q3.2: Why is the @QueryParam approach preferred over path-based filtering such as /sensors/type/CO2?

The distinction between query parameters and path parameters comes down to semantic meaning in REST. Path segments identify a specific, unique resource - /sensors/TEMP-001 unambiguously refers to one sensor. If we used /sensors/type/CO2, we are implying that type and CO2 are resource identifiers, which is semantically incorrect , we are not navigating to a resource called "CO2", we are filtering a collection based on an attribute.
Query parameters, by contrast, are designed exactly for optional, supplementary instructions to an endpoint filtering, sorting, pagination and searching. GET /sensors?type=CO2 correctly signals to both humans and machines that /sensors is the resource collection, and ?type=CO2 is a filter applied to it. The base endpoint /sensors remains meaningful and functional without the parameter.
Additionally, query parameters scale gracefully combining multiple filters like ?type=CO2&status=ACTIVE is natural and readable, whereas path-based filtering compounds awkwardly: /sensors/type/CO2/status/ACTIVE becomes confusing and breaks standard routing conventions. This is why REST best practices and RFC 3986 strongly favour query strings for search and filter operations on collections.

Part 4 — Sub-Resources
Q4.1: Discuss the architectural benefits of the Sub-Resource Locator pattern. How does it manage complexity in large APIs?

The Sub-Resource Locator pattern is an architectural technique in JAX-RS where a method on a parent resource class does not handle a request directly, but instead delegates it to a separate, dedicated resource class by returning an instance of that class. In our implementation, SensorResource contains a locator method for the path /{sensorId}/readings that instantiates and returns a SensorReadingResource object, which then handles all GET and POST operations for readings.
This pattern provides several significant benefits. First, it enforces the Single Responsibility Principle each class is responsible for exactly one resource type. SensorResource manages sensors; SensorReadingResource manages readings. Neither class grows into an unmanageable monolith. Second, it makes the codebase far more maintainable and testable changes to reading logic only affect SensorReadingResource, with no risk of breaking sensor logic. Each class can be unit tested in isolation.
In a real world Smart Campus system with dozens of sensor types, multiple reading formats and complex historical queries, cramming all logic into a single controller class would create a file thousands of lines long. Sub resource locators allow teams to divide ownership one developer works on room management, another on sensor readings without merge conflicts or tight coupling. The pattern scales linearly with API complexity rather than collapsing under it.

Part 5 — Error Handling & Logging
Q5.1 (422): Why is HTTP 422 Unprocessable Entity more semantically accurate than 404 when a referenced roomId doesn't exist in the payload?

HTTP status codes carry precise semantic meaning, and choosing the right one is critical for API clarity. A 404 Not Found means the requested URL or endpoint does not exist on the server. In our case, the endpoint POST /api/v1/sensors absolutely exists and was correctly found by the server, so 404 is factually wrong.
The real problem is that the content of the request body references a roomId that does not exist in our data store. The JSON was syntactically valid, the request was well-formed, the server understood it completely ,but the data inside it was logically invalid because it contained a dangling foreign key reference. HTTP 422 Unprocessable Entity was introduced precisely for this scenario: the server comprehends the request but cannot process it due to semantic errors in the payload.
Using 422 gives the client developer an immediately actionable signal the problem is in the data they sent, not in the URL they called. A 404 would mislead the client into thinking the endpoint is missing, causing unnecessary debugging. Correct status codes are not just convention ,they are the primary communication channel between server and client in a REST API.

Q5.2 (500): From a cybersecurity standpoint, explain the risks of exposing internal Java stack traces to external API consumers.

Exposing raw Java stack traces to external clients is a serious security vulnerability that violates the principle of information hiding. An attacker who receives a stack trace gains multiple layers of intelligence about the target system.
First, stack traces reveal internal class names and package structure (e.g., com.smartcampus.store.DataStore.getRoom(DataStore.java:42)), which tells an attacker exactly how the codebase is organised and which classes handle which operations invaluable for crafting targeted exploits. Second, they expose precise library names and version numbers through dependency class paths, allowing attackers to look up known CVEs for those exact versions in public vulnerability databases. Third, they reveal file paths and line numbers, pinpointing vulnerable code with surgical precision. Fourth, exception messages often contain sensitive runtime data - SQL queries, configuration values, internal IDs or user data that should never leave the server.
Our GlobalExceptionMapper<Throwable> acts as a security boundary. It catches every unhandled exception, logs the full stack trace internally for developer review and returns only a generic 500 Internal Server Error JSON response with no internal details to the client. This ensures attackers learn nothing useful from error responses, while developers retain full diagnostic capability through server side logs.

Q5.3 (Logging Filter): Why use JAX-RS filters for cross-cutting concerns like logging instead of inserting Logger statements in every resource method?

Manually inserting Logger.info() calls into every resource method is a violation of the DRY principle (Don't Repeat Yourself) and creates serious maintainability problems. Every time a new endpoint is added, the developer must remember to add logging. Every time logging format changes, every method must be updated. Human error is inevitable some endpoints will be inconsistently logged or missed entirely.
JAX-RS filters solve this through aspect-oriented design. Our LoggingFilter implements both ContainerRequestFilter and ContainerResponseFilter, meaning it is automatically invoked by the JAX-RS runtime for every single request and response without any intervention in individual resource classes. The resource classes remain focused purely on business logic they have no knowledge of logging at all.
This approach provides guaranteed consistency, no endpoint can ever accidentally bypass logging. It also makes logging behaviour globally configurable from a single class switching from java.util.logging to SLF4J or adding request IDs requires changing exactly one file. Furthermore, the @Provider annotation ensures automatic registration by the JAX-RS runtime, requiring no manual wiring. This is the industry-standard pattern for cross-cutting concerns such as logging, authentication, CORS headers and compression in enterprise REST APIs.

