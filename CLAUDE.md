# PathFinder Development Guidelines

Auto-generated from all feature plans. Last updated: 2025-10-31

## Active Technologies

### Backend (001-ai-career-roadmap-mvp)
- **Language**: Kotlin 1.9.x on JVM 17
- **Framework**: Spring Boot 3.2.x
- **ORM**: Exposed 0.45.x (DAO API)
- **Testing**: JUnit 5, Mockito
- **API Docs**: Springdoc OpenAPI 2.x (Swagger)
- **Security**: Spring Security with JWT validation

### Frontend (001-ai-career-roadmap-mvp)
- **Language**: TypeScript 5.x
- **Framework**: Next.js 14.x (App Router)
- **UI Library**: React 18.x
- **State Management**: Zustand 4.5.x (client state) + React Query 5.x (server state)
- **Styling**: Tailwind CSS
- **Visualization**: React Flow + Dagre layout
- **Testing**: Jest, React Testing Library

### Infrastructure (001-ai-career-roadmap-mvp)
- **Database**: Supabase (PostgreSQL) with Row Level Security
- **Authentication**: Supabase Auth (Google OAuth2)
- **AI Service**: Google Gemini 2.0 Flash API
- **Build Tools**: Gradle (backend), npm (frontend)

## Project Structure

```text
PathFinder/
├── backend/
│   ├── src/main/kotlin/com/pathfinder/
│   │   ├── config/          # Spring Security, Supabase, Exposed, Swagger
│   │   ├── controller/      # REST API endpoints
│   │   ├── service/         # Business logic (all methods require tests)
│   │   ├── repository/      # Exposed DAO repositories
│   │   ├── domain/          # Entity models
│   │   ├── dto/             # Request/response DTOs
│   │   ├── exception/       # Global exception handler
│   │   └── util/            # Utility functions
│   ├── src/test/kotlin/     # JUnit 5 unit tests
│   ├── build.gradle.kts
│   └── settings.gradle.kts
│
├── frontend/
│   ├── src/
│   │   ├── app/             # Next.js App Router pages
│   │   ├── components/
│   │   │   ├── ui/          # Atomic UI components
│   │   │   └── common/      # Shared components
│   │   ├── features/        # Feature-specific modules
│   │   │   ├── auth/
│   │   │   ├── survey/
│   │   │   ├── roadmap/
│   │   │   └── profile/
│   │   ├── lib/             # API clients, utilities
│   │   ├── hooks/           # Custom React hooks
│   │   ├── store/           # Zustand stores
│   │   └── types/           # TypeScript type definitions
│   ├── tests/               # Jest + RTL tests
│   └── package.json
│
└── specs/001-ai-career-roadmap-mvp/
    ├── spec.md              # Feature specification
    ├── plan.md              # Implementation plan
    ├── research.md          # Technology research
    ├── data-model.md        # Database schema
    ├── quickstart.md        # Setup guide
    └── contracts/
        └── api-spec.yaml    # OpenAPI 3.0 specification
```

## Commands

### Backend (Spring Boot)
```bash
cd backend
./gradlew clean build          # Build project
./gradlew bootRun              # Run development server (port 8080)
./gradlew test                 # Run all tests
./gradlew test --tests ClassName  # Run specific test class
```

### Frontend (Next.js)
```bash
cd frontend
npm install                    # Install dependencies
npm run dev                    # Run development server (port 3000)
npm run build                  # Production build
npm test                       # Run Jest tests
npm run lint                   # Run ESLint
npm run format                 # Run Prettier
```

## Code Style

### Backend (Kotlin)
- **Convention**: Follow [Kotlin Official Coding Conventions](https://kotlinlang.org/docs/coding-conventions.html)
- **File Limit**: Maximum 500 lines per file (enforced)
- **Testing**: All Service layer methods MUST have unit tests (JUnit 5 + Mockito)
- **Transactions**: Wrap all database operations in `transaction {}` blocks
- **Logging**: Use SLF4J (`private val logger = LoggerFactory.getLogger(ClassName::class.java)`)

### Frontend (TypeScript)
- **Convention**: Prettier enforced, ESLint configured
- **File Limit**: Maximum 500 lines per file (enforced)
- **Testing**: Component tests with Jest + React Testing Library
- **State**: Zustand for UI state, React Query for server state (strict separation)
- **Styling**: Tailwind CSS utility classes (no custom CSS unless necessary)

### API Contracts
- **Standard**: OpenAPI 3.0 specification
- **Location**: `specs/001-ai-career-roadmap-mvp/contracts/api-spec.yaml`
- **Documentation**: Swagger UI auto-generated at `/api/swagger-ui.html`

### Git Commits
- **Format**: Follow [Conventional Commits](https://www.conventionalcommits.org/)
- **Examples**:
  - `feat(auth): add Google OAuth integration`
  - `fix(roadmap): correct node dependency calculation`
  - `test(profile): add ProfileService unit tests`
  - `docs(api): update OpenAPI spec for roadmap endpoints`

## Recent Changes

- 001-ai-career-roadmap-mvp: Added (2025-10-31)
  - Initialized backend (Spring Boot + Kotlin + Exposed)
  - Initialized frontend (Next.js + TypeScript + Zustand)
  - Integrated Supabase Auth and PostgreSQL
  - Integrated Gemini AI for roadmap generation
  - Defined database schema (8 tables)
  - Created API contract (OpenAPI 3.0)

<!-- MANUAL ADDITIONS START -->
<!-- MANUAL ADDITIONS END -->
