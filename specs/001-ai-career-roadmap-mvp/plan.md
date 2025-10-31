# Implementation Plan: AI-Based Career Roadmap Platform (MVP)

**Branch**: `001-ai-career-roadmap-mvp` | **Date**: 2025-10-31 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-ai-career-roadmap-mvp/spec.md`

**Note**: This plan follows the technical requirements defined in TRD_Pathfinder.md

## Summary

Build an AI-powered career development platform that enables professionals to receive personalized learning roadmaps through an intelligent assessment system. The platform will authenticate users via Google OAuth, conduct dynamic AI-driven career assessments, generate branching visual roadmaps with core and expansion learning paths, and recommend external learning resources with affiliate tracking.

**Technical Approach**: Full-stack web application using Spring Boot (Kotlin) backend with Exposed ORM, Next.js (TypeScript) frontend with Zustand state management, Supabase for PostgreSQL database and authentication, and Gemini AI for roadmap generation.

## Technical Context

**Backend**:
- Language/Version: Kotlin 1.9.x on JVM 17
- Framework: Spring Boot 3.2.x
- Primary Dependencies: Spring Security, Exposed 0.45.x (ORM), Springdoc OpenAPI 2.x (Swagger)
- Testing: JUnit 5, Mockito

**Frontend**:
- Language/Version: TypeScript 5.x
- Framework: Next.js 14.x with React 18.x
- Primary Dependencies: Zustand (state management), React Query (data fetching), Tailwind CSS
- Testing: Jest, React Testing Library

**Infrastructure**:
- Database: Supabase (PostgreSQL) with Row Level Security
- Authentication: Supabase Auth (Google OAuth2)
- AI Service: Google Gemini API for roadmap generation and dynamic questioning
- API Documentation: Swagger UI via Springdoc OpenAPI

**Project Type**: Web application (separate frontend/backend)

**Performance Goals**:
- AI roadmap generation: < 3 seconds
- Page load time: < 2 seconds for roadmaps with up to 20 nodes
- API response time: < 500ms for CRUD operations
- Concurrent users: 1000+ without degradation

**Constraints**:
- All source files: ≤ 500 lines of code
- Test coverage: Mandatory for all service layer logic
- Security: JWT-based authentication, SQL injection prevention via parameterized queries, XSS protection via React defaults
- Code conventions: Kotlin official coding conventions, Prettier for frontend

**Scale/Scope**:
- MVP target: 100-500 initial users
- Data volume: ~10-20 roadmap nodes per user
- API endpoints: ~15-20 REST endpoints
- Frontend pages: 5-7 core pages
- Database tables: 8 primary tables

## Constitution Check

*Based on TRD technical principles:*

### Core Principles Compliance

**✓ Modularity & Reusability**
- Backend follows Layered Architecture (Controller → Service → Repository → Domain)
- Frontend uses Modular Architecture (pages, components/ui, features, lib, hooks)
- Shared logic extracted into reusable services and hooks

**✓ Maintainability**
- Clear separation of concerns across layers
- Exposed ORM provides type-safe database access
- All files limited to 500 lines maximum
- Swagger documentation for all APIs

**✓ Extensibility**
- Architecture supports addition of new features (premium tiers, scheduling, etc.)
- AI service abstraction allows switching LLM providers
- Roadmap visualization component designed for customization

**✓ Quality - Testing Mandatory**
- All Service layer methods require unit tests (JUnit 5 + Mockito)
- Frontend component testing with Jest + RTL
- Integration tests for critical flows

**✓ Security Best Practices**
- Spring Security for authentication/authorization
- Supabase Auth handles OAuth2 flow
- Exposed ORM prevents SQL injection via parameterized queries
- React prevents XSS by default (no dangerouslySetInnerHTML)
- Row Level Security in Supabase for data isolation

**✓ Performance & Observability**
- Global exception handler (@RestControllerAdvice)
- SLF4J + Logback for structured logging
- Database query optimization with proper indexing
- N+1 query prevention

**✓ Code Standards**
- Kotlin: Official Kotlin coding conventions
- Frontend: Prettier enforced, ESLint configured
- Git: Conventional Commits format
- Versioning: Git-flow or Github-flow branching strategy

### Gates

- [ ] **GATE 1 (Pre-Research)**: All dependencies (Spring Boot, Next.js, Supabase, Gemini API) are compatible and available
- [ ] **GATE 2 (Pre-Design)**: Database schema design follows normalization principles and supports all functional requirements
- [ ] **GATE 3 (Pre-Implementation)**: API contracts defined in OpenAPI spec and approved
- [ ] **GATE 4 (Post-Implementation)**: All service methods have passing unit tests with >80% coverage

## Project Structure

### Documentation (this feature)

```text
specs/001-ai-career-roadmap-mvp/
├── spec.md              # Feature specification (completed)
├── plan.md              # This file (in progress)
├── research.md          # Phase 0 output - technology research and decisions
├── data-model.md        # Phase 1 output - entity models and relationships
├── quickstart.md        # Phase 1 output - local development setup guide
├── contracts/           # Phase 1 output - OpenAPI specs
│   └── api-spec.yaml    # RESTful API contract
├── checklists/
│   └── requirements.md  # Specification quality checklist (completed)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created yet)
```

### Source Code (repository root)

```text
PathFinder/
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── kotlin/
│   │   │   │   └── com/pathfinder/
│   │   │   │       ├── PathFinderApplication.kt
│   │   │   │       ├── config/
│   │   │   │       │   ├── SecurityConfig.kt
│   │   │   │       │   ├── SupabaseConfig.kt
│   │   │   │       │   ├── ExposedConfig.kt
│   │   │   │       │   └── SwaggerConfig.kt
│   │   │   │       ├── controller/
│   │   │   │       │   ├── AuthController.kt
│   │   │   │       │   ├── ProfileController.kt
│   │   │   │       │   ├── SurveyController.kt
│   │   │   │       │   ├── RoadmapController.kt
│   │   │   │       │   └── ResourceController.kt
│   │   │   │       ├── service/
│   │   │   │       │   ├── AuthService.kt
│   │   │   │       │   ├── ProfileService.kt
│   │   │   │       │   ├── SurveyService.kt
│   │   │   │       │   ├── RoadmapService.kt
│   │   │   │       │   ├── AIService.kt
│   │   │   │       │   └── ResourceService.kt
│   │   │   │       ├── repository/
│   │   │   │       │   ├── UserRepository.kt
│   │   │   │       │   ├── ProfileRepository.kt
│   │   │   │       │   ├── SkillRepository.kt
│   │   │   │       │   ├── RoadmapRepository.kt
│   │   │   │       │   └── ResourceRepository.kt
│   │   │   │       ├── domain/
│   │   │   │       │   ├── User.kt
│   │   │   │       │   ├── Profile.kt
│   │   │   │       │   ├── Skill.kt
│   │   │   │       │   ├── UserSkill.kt
│   │   │   │       │   ├── Roadmap.kt
│   │   │   │       │   ├── RoadmapNode.kt
│   │   │   │       │   ├── NodeDependency.kt
│   │   │   │       │   └── LearningResource.kt
│   │   │   │       ├── dto/
│   │   │   │       │   ├── request/
│   │   │   │       │   │   ├── SurveyAnswerRequest.kt
│   │   │   │       │   │   ├── ProfileUpdateRequest.kt
│   │   │   │       │   │   └── RoadmapGenerateRequest.kt
│   │   │   │       │   └── response/
│   │   │   │       │       ├── ProfileResponse.kt
│   │   │   │       │       ├── RoadmapResponse.kt
│   │   │   │       │       └── QuestionResponse.kt
│   │   │   │       ├── exception/
│   │   │   │       │   ├── GlobalExceptionHandler.kt
│   │   │   │       │   ├── ResourceNotFoundException.kt
│   │   │   │       │   ├── ValidationException.kt
│   │   │   │       │   └── UnauthorizedException.kt
│   │   │   │       └── util/
│   │   │   │           ├── JwtUtil.kt
│   │   │   │           └── ValidationUtil.kt
│   │   │   └── resources/
│   │   │       ├── application.yml
│   │   │       └── application-dev.yml
│   │   └── test/
│   │       └── kotlin/
│   │           └── com/pathfinder/
│   │               ├── service/
│   │               │   ├── AuthServiceTest.kt
│   │               │   ├── ProfileServiceTest.kt
│   │               │   ├── SurveyServiceTest.kt
│   │               │   ├── RoadmapServiceTest.kt
│   │               │   └── AIServiceTest.kt
│   │               ├── repository/
│   │               │   └── RepositoryIntegrationTest.kt
│   │               └── controller/
│   │                   └── ControllerIntegrationTest.kt
│   ├── build.gradle.kts
│   └── settings.gradle.kts
│
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx (landing/login)
│   │   │   ├── auth/
│   │   │   │   └── callback/
│   │   │   │       └── page.tsx
│   │   │   ├── dashboard/
│   │   │   │   └── page.tsx
│   │   │   ├── survey/
│   │   │   │   └── page.tsx
│   │   │   ├── roadmap/
│   │   │   │   └── page.tsx
│   │   │   └── profile/
│   │   │       └── page.tsx
│   │   ├── components/
│   │   │   ├── ui/
│   │   │   │   ├── Button.tsx
│   │   │   │   ├── Input.tsx
│   │   │   │   ├── Card.tsx
│   │   │   │   ├── Modal.tsx
│   │   │   │   └── Spinner.tsx
│   │   │   └── common/
│   │   │       ├── Header.tsx
│   │   │       ├── Footer.tsx
│   │   │       └── Layout.tsx
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   │   ├── LoginButton.tsx
│   │   │   │   ├── AuthGuard.tsx
│   │   │   │   └── useAuth.ts
│   │   │   ├── survey/
│   │   │   │   ├── QuestionCard.tsx
│   │   │   │   ├── ProgressIndicator.tsx
│   │   │   │   └── useSurvey.ts
│   │   │   ├── roadmap/
│   │   │   │   ├── RoadmapTree.tsx
│   │   │   │   ├── NodeDetail.tsx
│   │   │   │   ├── ResourceCard.tsx
│   │   │   │   └── useRoadmap.ts
│   │   │   └── profile/
│   │   │       ├── ProfileForm.tsx
│   │   │       ├── SkillsList.tsx
│   │   │       └── useProfile.ts
│   │   ├── lib/
│   │   │   ├── api/
│   │   │   │   ├── client.ts
│   │   │   │   ├── auth.ts
│   │   │   │   ├── profile.ts
│   │   │   │   ├── survey.ts
│   │   │   │   └── roadmap.ts
│   │   │   ├── supabase.ts
│   │   │   └── utils.ts
│   │   ├── hooks/
│   │   │   ├── useLocalStorage.ts
│   │   │   └── useDebounce.ts
│   │   ├── store/
│   │   │   ├── authStore.ts
│   │   │   ├── surveyStore.ts
│   │   │   └── roadmapStore.ts
│   │   └── types/
│   │       ├── auth.ts
│   │       ├── profile.ts
│   │       ├── roadmap.ts
│   │       └── api.ts
│   ├── tests/
│   │   ├── components/
│   │   ├── features/
│   │   └── lib/
│   ├── public/
│   ├── next.config.js
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   ├── package.json
│   └── .prettierrc
│
├── .gitignore
├── README.md
├── PRD_Pathfinder.md
├── TRD_Pathfinder.md
└── Project_Pathfinder.md
```

**Structure Decision**: Web application architecture (Option 2) selected because the feature explicitly requires:
1. Separate backend API (Spring Boot/Kotlin) for business logic and AI integration
2. Separate frontend SPA (Next.js/TypeScript) for user interface
3. Clear API contract boundary documented via Swagger
4. Independent scaling and deployment of frontend/backend services

This aligns with TRD Section 2.1 (Client-Server Architecture) and enables team specialization.

## Complexity Tracking

No constitution violations identified. The architecture follows all TRD principles:
- Layered architecture for backend (TRD 2.2)
- Modular architecture for frontend (TRD 2.3)
- All specified technologies from TRD Section 3
- Code standards from TRD Section 7
- Security requirements from TRD Section 6.1
- Testing requirements from TRD Section 6.2

---

## Phase 0: Research & Decisions *(To be completed)*

The following will be documented in `research.md`:

### Research Topics

1. **Supabase Auth + Spring Boot Integration**
   - How to validate Supabase JWT tokens in Spring Security
   - Best practices for session management with Supabase
   - Handling OAuth2 callback flow

2. **Exposed ORM Best Practices**
   - Transaction management patterns
   - N+1 query prevention strategies
   - Complex relationship mapping (many-to-many with NodeDependency)

3. **Gemini AI Integration**
   - API rate limits and pricing
   - Prompt engineering for dynamic question generation
   - Structured output parsing for roadmap generation
   - Handling AI failures and timeouts

4. **Next.js 14 + Zustand State Management**
   - App Router vs Pages Router decision
   - Server Components vs Client Components for auth
   - Zustand store organization patterns
   - React Query integration for API caching

5. **Roadmap Tree Visualization**
   - Library selection (React Flow, D3.js, Vis.js, or custom)
   - Performance considerations for 20+ node graphs
   - Interactive node expansion/collapse

6. **File Organization at Scale**
   - How to maintain 500-line file limit with complex features
   - When to split services vs add helper functions
   - Module boundaries for feature-based organization

---

## Phase 1: Design & Contracts *(To be completed)*

The following artifacts will be generated:

### 1. data-model.md
- Entity definitions matching Key Entities from spec.md
- Field types, constraints, indexes
- Relationship cardinalities and foreign keys
- State machines (if applicable, e.g., Roadmap status)

### 2. contracts/api-spec.yaml
- OpenAPI 3.0 specification
- All endpoints derived from functional requirements:
  - POST /api/auth/callback (OAuth callback)
  - GET /api/auth/me (current user)
  - POST /api/auth/logout
  - GET /api/profile (get user profile)
  - PUT /api/profile (update profile)
  - POST /api/survey/question (get next AI question)
  - POST /api/survey/answer (submit answer)
  - POST /api/survey/complete (finalize profile)
  - POST /api/roadmap/generate (create roadmap)
  - GET /api/roadmap/:id (get roadmap)
  - GET /api/roadmap/:id/nodes (get nodes)
  - GET /api/roadmap/node/:id/resources (get learning resources)
- Request/response schemas
- Error response formats
- Authentication requirements per endpoint

### 3. quickstart.md
- Prerequisites (JVM 17, Node 18+, Supabase account, Gemini API key)
- Environment setup (.env configuration)
- Database setup (Supabase project creation, schema migration)
- Backend setup (Gradle build, run Spring Boot)
- Frontend setup (npm install, run Next.js)
- Running tests
- Accessing Swagger UI (http://localhost:8080/swagger-ui.html)
- Common troubleshooting

---

## Phase 2: Task Breakdown *(NOT done by /speckit.plan)*

This will be generated by `/speckit.tasks` command, which creates `tasks.md` with:
- Dependency-ordered implementation tasks
- Testing tasks per service
- Integration testing tasks
- Deployment preparation tasks

**Note**: Implementation begins AFTER `/speckit.tasks` generates the task list.
