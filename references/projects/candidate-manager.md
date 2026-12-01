# Candidate Manager — Project Reference

**Type:** Full-stack HR platform (Java Spring Boot + React)

## Technology Stack

| Layer | Technology |
|---|---|
| **Backend** | Java 17+, Spring Boot 3.x, Maven |
| **Database** | PostgreSQL |
| **API Docs** | Swagger / OpenAPI |
| **Testing** | JUnit 5, Mockito, @SpringBootTest, MockMvc |
| **Frontend** | React.js, TypeScript |
| **State Management** | Zustand |
| **HTTP Client** | Axios |

## What It Does

HR platform managing **Candidates** and **Skills** in a many-to-many relationship. Supports add/update/delete of candidates, skill assignment/removal, and multi-criteria search (by name and/or skills simultaneously).

## Implicit Skills & Concepts Demonstrated

- **Spring Boot 3.x** — REST controllers, service layer, repository pattern
- **PostgreSQL** — relational data model with many-to-many (candidates ↔ skills)
- **Swagger / OpenAPI** — auto-generated interactive API docs at `/swagger-ui.html`
- **JUnit 5 + Mockito** — unit tests for service layer, mocking repository dependencies
- **@SpringBootTest + MockMvc** — integration tests for REST layer, HTTP response code validation
- **React + TypeScript** — component-based frontend
- **Zustand** — global state for `nameFilter` and `skillsFilter`, persisted across navigation (outlives component lifecycle)
- **Axios** — HTTP communication with backend
- **Multi-criteria filtering** — name filter (client-side) + skills filter (server-side) combined as intersection, not overwrite; state lives in global store
- **Persistent filter state** — filters survive navigation (lifted from local component state to Zustand store); `fetchCandidates` reads existing filter values on init
- **REST API design** — search by name (`GET /candidates/search?name=`), search by skills (`GET /candidates/search?skills=`), skill assignment/removal via PUT/DELETE sub-resources
- **Many-to-many relationship** — candidates and skills are independent entities, reusable across candidates
- **Maven** — build tool, dependency management

## Architecture Notes

- Skill-based search hits server; name filter applied client-side immediately after results return
- Both filters always produce an intersection (never overwrite each other)
- Lifting state to Zustand store made filtering logic reusable and components simpler
- Service-layer tests (Mockito) + REST-layer tests (@SpringBootTest + MockMvc) — two test levels
