# Tasks: AI-Based Career Roadmap Platform (MVP)

**Input**: Design documents from `/specs/001-ai-career-roadmap-mvp/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: Tests are OPTIONAL and NOT included in this task list as they were not explicitly requested in the feature specification.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3, US4)
- Include exact file paths in descriptions

## Path Conventions

- **Web app structure**: `backend/src/`, `frontend/src/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create backend project structure with Gradle build files
- [ ] T002 Create frontend project structure with Next.js 14 App Router
- [ ] T003 [P] Initialize backend dependencies in backend/build.gradle.kts (Spring Boot, Exposed, JWT, Gemini SDK)
- [ ] T004 [P] Initialize frontend dependencies in frontend/package.json (Next.js, React, Zustand, React Query, React Flow)
- [ ] T005 [P] Configure Prettier and ESLint for frontend in frontend/.prettierrc and frontend/.eslintrc.json
- [ ] T006 [P] Configure ktlint for backend Kotlin code style enforcement

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

### Database & Configuration

- [ ] T007 Execute database schema initialization script in Supabase (from data-model.md)
- [ ] T008 Create backend environment configuration in backend/src/main/resources/application.yml
- [ ] T009 Create backend dev configuration in backend/src/main/resources/application-dev.yml
- [ ] T010 [P] Create frontend environment configuration template in frontend/.env.example
- [ ] T011 [P] Configure CORS settings in backend/src/main/kotlin/com/pathfinder/config/CorsConfig.kt

### Authentication & Security Infrastructure

- [ ] T012 Implement Supabase client configuration in backend/src/main/kotlin/com/pathfinder/config/SupabaseConfig.kt
- [ ] T013 Implement JWT utility for token parsing in backend/src/main/kotlin/com/pathfinder/util/JwtUtil.kt
- [ ] T014 Implement JWT authentication filter in backend/src/main/kotlin/com/pathfinder/config/JwtAuthenticationFilter.kt
- [ ] T015 Configure Spring Security with JWT validation in backend/src/main/kotlin/com/pathfinder/config/SecurityConfig.kt
- [ ] T016 [P] Create Supabase client for frontend in frontend/src/lib/supabase.ts
- [ ] T017 [P] Create Next.js middleware for session refresh in frontend/src/middleware.ts

### Database ORM Setup

- [ ] T018 Configure Exposed database connection in backend/src/main/kotlin/com/pathfinder/config/ExposedConfig.kt
- [ ] T019 [P] Define Users table object in backend/src/main/kotlin/com/pathfinder/domain/User.kt
- [ ] T020 [P] Define Profiles table object in backend/src/main/kotlin/com/pathfinder/domain/Profile.kt
- [ ] T021 [P] Define Skills table object in backend/src/main/kotlin/com/pathfinder/domain/Skill.kt
- [ ] T022 [P] Define UserSkills table object in backend/src/main/kotlin/com/pathfinder/domain/UserSkill.kt
- [ ] T023 [P] Define Roadmaps table object in backend/src/main/kotlin/com/pathfinder/domain/Roadmap.kt
- [ ] T024 [P] Define RoadmapNodes table object in backend/src/main/kotlin/com/pathfinder/domain/RoadmapNode.kt
- [ ] T025 [P] Define NodeDependencies table object in backend/src/main/kotlin/com/pathfinder/domain/NodeDependency.kt
- [ ] T026 [P] Define LearningResources table object in backend/src/main/kotlin/com/pathfinder/domain/LearningResource.kt

### Global Error Handling & Utilities

- [ ] T027 Create custom exception classes in backend/src/main/kotlin/com/pathfinder/exception/ (ResourceNotFoundException, ValidationException, UnauthorizedException)
- [ ] T028 Implement global exception handler in backend/src/main/kotlin/com/pathfinder/exception/GlobalExceptionHandler.kt
- [ ] T029 [P] Create validation utility in backend/src/main/kotlin/com/pathfinder/util/ValidationUtil.kt
- [ ] T030 [P] Configure Swagger/OpenAPI in backend/src/main/kotlin/com/pathfinder/config/SwaggerConfig.kt

### Frontend Core Infrastructure

- [ ] T031 Create API client with interceptors in frontend/src/lib/api/client.ts
- [ ] T032 [P] Create shared TypeScript types in frontend/src/types/auth.ts, profile.ts, roadmap.ts, api.ts
- [ ] T033 [P] Create authentication store in frontend/src/store/authStore.ts
- [ ] T034 [P] Create shared UI components: Button, Input, Card, Modal, Spinner in frontend/src/components/ui/
- [ ] T035 [P] Create layout components: Header, Footer, Layout in frontend/src/components/common/
- [ ] T036 Create root layout with auth provider in frontend/src/app/layout.tsx

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Quick Social Login and Profile Creation (Priority: P1) 🎯 MVP

**Goal**: Enable users to authenticate via Google OAuth and create their basic profile session

**Independent Test**: Complete Google OAuth flow, verify JWT token is issued, and user session is established in the application

### Implementation for User Story 1

#### Backend - Authentication

- [ ] T037 [P] [US1] Create AuthResponse DTO in backend/src/main/kotlin/com/pathfinder/dto/response/AuthResponse.kt
- [ ] T038 [P] [US1] Create User entity DAO in backend/src/main/kotlin/com/pathfinder/domain/User.kt
- [ ] T039 [US1] Implement UserRepository in backend/src/main/kotlin/com/pathfinder/repository/UserRepository.kt
- [ ] T040 [US1] Implement AuthService with OAuth callback validation in backend/src/main/kotlin/com/pathfinder/service/AuthService.kt
- [ ] T041 [US1] Implement AuthController with /auth/callback, /auth/me, /auth/logout endpoints in backend/src/main/kotlin/com/pathfinder/controller/AuthController.kt

#### Frontend - Authentication UI & Flow

- [ ] T042 [P] [US1] Create auth API client in frontend/src/lib/api/auth.ts
- [ ] T043 [P] [US1] Create useAuth hook in frontend/src/features/auth/useAuth.ts
- [ ] T044 [US1] Create LoginButton component in frontend/src/features/auth/LoginButton.tsx
- [ ] T045 [US1] Create AuthGuard component for route protection in frontend/src/features/auth/AuthGuard.tsx
- [ ] T046 [US1] Create landing page with Google login in frontend/src/app/page.tsx
- [ ] T047 [US1] Create OAuth callback handler page in frontend/src/app/auth/callback/page.tsx
- [ ] T048 [US1] Create dashboard placeholder page in frontend/src/app/dashboard/page.tsx

**Checkpoint**: At this point, User Story 1 should be fully functional - users can log in with Google and access the dashboard

---

## Phase 4: User Story 2 - AI-Powered Career Assessment (Priority: P2)

**Goal**: Enable users to complete an AI-driven career assessment survey that adapts questions based on previous answers

**Independent Test**: Complete the survey flow with dynamic AI questions, verify all responses are saved to the database, and profile status changes to 'complete'

### Implementation for User Story 2

#### Backend - Profile Management

- [ ] T049 [P] [US2] Create ProfileResponse DTO in backend/src/main/kotlin/com/pathfinder/dto/response/ProfileResponse.kt
- [ ] T050 [P] [US2] Create ProfileUpdateRequest DTO in backend/src/main/kotlin/com/pathfinder/dto/request/ProfileUpdateRequest.kt
- [ ] T051 [US2] Implement ProfileRepository in backend/src/main/kotlin/com/pathfinder/repository/ProfileRepository.kt
- [ ] T052 [US2] Implement SkillRepository in backend/src/main/kotlin/com/pathfinder/repository/SkillRepository.kt
- [ ] T053 [US2] Implement ProfileService (CRUD operations) in backend/src/main/kotlin/com/pathfinder/service/ProfileService.kt
- [ ] T054 [US2] Implement ProfileController with GET /profile, PUT /profile, GET /profile/skills, POST /profile/skills, GET /skills endpoints in backend/src/main/kotlin/com/pathfinder/controller/ProfileController.kt

#### Backend - AI Survey System

- [ ] T055 [P] [US2] Create QuestionResponse DTO in backend/src/main/kotlin/com/pathfinder/dto/response/QuestionResponse.kt
- [ ] T056 [P] [US2] Create SurveyAnswerRequest DTO in backend/src/main/kotlin/com/pathfinder/dto/request/SurveyAnswerRequest.kt
- [ ] T057 [US2] Implement Gemini AI client configuration in backend/src/main/kotlin/com/pathfinder/config/GeminiConfig.kt
- [ ] T058 [US2] Implement AIService with structured output schema for question generation in backend/src/main/kotlin/com/pathfinder/service/AIService.kt
- [ ] T059 [US2] Implement SurveyService with conversation history management in backend/src/main/kotlin/com/pathfinder/service/SurveyService.kt
- [ ] T060 [US2] Implement SurveyController with POST /survey/question, POST /survey/answer, POST /survey/complete endpoints in backend/src/main/kotlin/com/pathfinder/controller/SurveyController.kt

#### Frontend - Profile & Survey UI

- [ ] T061 [P] [US2] Create profile API client in frontend/src/lib/api/profile.ts
- [ ] T062 [P] [US2] Create survey API client in frontend/src/lib/api/survey.ts
- [ ] T063 [P] [US2] Create survey store in frontend/src/store/surveyStore.ts
- [ ] T064 [P] [US2] Create useProfile hook in frontend/src/features/profile/useProfile.ts
- [ ] T065 [P] [US2] Create useSurvey hook in frontend/src/features/survey/useSurvey.ts
- [ ] T066 [US2] Create QuestionCard component in frontend/src/features/survey/QuestionCard.tsx
- [ ] T067 [US2] Create ProgressIndicator component in frontend/src/features/survey/ProgressIndicator.tsx
- [ ] T068 [US2] Create survey page with AI question flow in frontend/src/app/survey/page.tsx
- [ ] T069 [US2] Create ProfileForm component in frontend/src/features/profile/ProfileForm.tsx
- [ ] T070 [US2] Create SkillsList component in frontend/src/features/profile/SkillsList.tsx
- [ ] T071 [US2] Create profile page in frontend/src/app/profile/page.tsx

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently - users can complete assessment and view/edit profiles

---

## Phase 5: User Story 3 - Personalized Career Roadmap Generation and Visualization (Priority: P3)

**Goal**: Generate AI-powered career roadmaps with visual tree structure showing core and expansion learning paths

**Independent Test**: Generate a roadmap from a complete profile, verify nodes with dependencies are created, and visualize the roadmap tree with React Flow

### Implementation for User Story 3

#### Backend - Roadmap Generation

- [ ] T072 [P] [US3] Create RoadmapResponse DTO in backend/src/main/kotlin/com/pathfinder/dto/response/RoadmapResponse.kt
- [ ] T073 [P] [US3] Create RoadmapGenerateRequest DTO in backend/src/main/kotlin/com/pathfinder/dto/request/RoadmapGenerateRequest.kt
- [ ] T074 [US3] Implement RoadmapRepository with eager loading for nodes in backend/src/main/kotlin/com/pathfinder/repository/RoadmapRepository.kt
- [ ] T075 [US3] Extend AIService with roadmap generation using structured schema in backend/src/main/kotlin/com/pathfinder/service/AIService.kt
- [ ] T076 [US3] Implement RoadmapService with node dependency creation in backend/src/main/kotlin/com/pathfinder/service/RoadmapService.kt
- [ ] T077 [US3] Implement RoadmapController with POST /roadmap/generate, GET /roadmap, GET /roadmap/{id}, GET /roadmap/{id}/nodes, PATCH /roadmap/{id}, GET /roadmap/node/{id}, PATCH /roadmap/node/{id} endpoints in backend/src/main/kotlin/com/pathfinder/controller/RoadmapController.kt

#### Frontend - Roadmap Visualization

- [ ] T078 [P] [US3] Create roadmap API client in frontend/src/lib/api/roadmap.ts
- [ ] T079 [P] [US3] Create roadmap store in frontend/src/store/roadmapStore.ts
- [ ] T080 [P] [US3] Create useRoadmap hook with React Query in frontend/src/features/roadmap/useRoadmap.ts
- [ ] T081 [P] [US3] Create useRoadmapLayout hook with Dagre algorithm in frontend/src/features/roadmap/hooks/useRoadmapLayout.ts
- [ ] T082 [US3] Create custom node components (CoreNode, ExpansionNode) in frontend/src/features/roadmap/NodeCard.tsx
- [ ] T083 [US3] Create RoadmapTree component with React Flow in frontend/src/features/roadmap/RoadmapTree.tsx
- [ ] T084 [US3] Create NodeDetail modal component in frontend/src/features/roadmap/NodeDetail.tsx
- [ ] T085 [US3] Create roadmap page with visualization in frontend/src/app/roadmap/page.tsx

**Checkpoint**: All core user stories (1, 2, 3) should now be independently functional - complete authentication, survey, and roadmap flow

---

## Phase 6: User Story 4 - External Learning Resource Recommendations (Priority: P4)

**Goal**: Display curated external learning resources (courses, books) for each roadmap node with affiliate tracking

**Independent Test**: View any roadmap node, verify at least 2-3 learning resources are displayed with affiliate URLs

### Implementation for User Story 4

#### Backend - Learning Resources

- [ ] T086 [P] [US4] Implement ResourceRepository in backend/src/main/kotlin/com/pathfinder/repository/ResourceRepository.kt
- [ ] T087 [US4] Implement ResourceService with resource recommendation logic in backend/src/main/kotlin/com/pathfinder/service/ResourceService.kt
- [ ] T088 [US4] Implement ResourceController with GET /roadmap/node/{id}/resources endpoint in backend/src/main/kotlin/com/pathfinder/controller/ResourceController.kt

#### Frontend - Resource Display

- [ ] T089 [P] [US4] Create ResourceCard component in frontend/src/features/roadmap/ResourceCard.tsx
- [ ] T090 [US4] Integrate resource display into NodeDetail modal component in frontend/src/features/roadmap/NodeDetail.tsx

**Checkpoint**: All user stories should now be independently functional - complete end-to-end MVP experience

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories and production readiness

- [ ] T091 [P] Seed skills table with common technologies using data script
- [ ] T092 [P] Add comprehensive logging to all service methods using SLF4J
- [ ] T093 [P] Implement API response time monitoring
- [ ] T094 [P] Add database query performance indexes verification
- [ ] T095 [P] Configure production environment files (.env.production template)
- [ ] T096 Run through quickstart.md setup guide and validate all steps
- [ ] T097 Verify all API endpoints in Swagger UI match OpenAPI spec
- [ ] T098 [P] Add input sanitization to prevent XSS attacks
- [ ] T099 [P] Verify Row Level Security policies are active in Supabase
- [ ] T100 Code cleanup: ensure all files are under 500 lines

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3-6)**: All depend on Foundational phase completion
  - User stories can proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3 → P4)
- **Polish (Phase 7)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - Depends on User Story 1 for authenticated session context
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) - Depends on User Story 2 for complete profile data
- **User Story 4 (P4)**: Can start after Foundational (Phase 2) - Depends on User Story 3 for roadmap nodes to attach resources to

### Within Each User Story

- DTOs before Services
- Repositories before Services
- Services before Controllers
- Backend endpoints before Frontend API clients
- API clients before UI components
- Core components before page integration

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel (T003, T004, T005, T006)
- Within Foundational phase:
  - T010, T011 (frontend config) in parallel
  - T016, T017 (frontend auth setup) in parallel
  - T019-T026 (all table definitions) in parallel
  - T029, T030 (utilities) in parallel
  - T032, T033, T034, T035 (frontend core) in parallel
- Within each user story, all [P] tasks can run in parallel
- Different user stories can be worked on in parallel by different developers (respecting dependencies)

---

## Parallel Example: Foundational Phase

```bash
# Launch all table definitions together:
Task: "Define Users table object in backend/src/main/kotlin/com/pathfinder/domain/User.kt"
Task: "Define Profiles table object in backend/src/main/kotlin/com/pathfinder/domain/Profile.kt"
Task: "Define Skills table object in backend/src/main/kotlin/com/pathfinder/domain/Skill.kt"
Task: "Define UserSkills table object in backend/src/main/kotlin/com/pathfinder/domain/UserSkill.kt"
Task: "Define Roadmaps table object in backend/src/main/kotlin/com/pathfinder/domain/Roadmap.kt"
Task: "Define RoadmapNodes table object in backend/src/main/kotlin/com/pathfinder/domain/RoadmapNode.kt"
Task: "Define NodeDependencies table object in backend/src/main/kotlin/com/pathfinder/domain/NodeDependency.kt"
Task: "Define LearningResources table object in backend/src/main/kotlin/com/pathfinder/domain/LearningResource.kt"
```

## Parallel Example: User Story 2

```bash
# Launch all DTOs for User Story 2 together:
Task: "Create ProfileResponse DTO in backend/src/main/kotlin/com/pathfinder/dto/response/ProfileResponse.kt"
Task: "Create ProfileUpdateRequest DTO in backend/src/main/kotlin/com/pathfinder/dto/request/ProfileUpdateRequest.kt"
Task: "Create QuestionResponse DTO in backend/src/main/kotlin/com/pathfinder/dto/response/QuestionResponse.kt"
Task: "Create SurveyAnswerRequest DTO in backend/src/main/kotlin/com/pathfinder/dto/request/SurveyAnswerRequest.kt"

# Launch all frontend API clients and hooks together:
Task: "Create profile API client in frontend/src/lib/api/profile.ts"
Task: "Create survey API client in frontend/src/lib/api/survey.ts"
Task: "Create survey store in frontend/src/store/surveyStore.ts"
Task: "Create useProfile hook in frontend/src/features/profile/useProfile.ts"
Task: "Create useSurvey hook in frontend/src/features/survey/useSurvey.ts"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test Google OAuth login flow end-to-end
5. Deploy/demo authentication working

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP - Authentication!)
3. Add User Story 2 → Test independently → Deploy/Demo (Assessment feature added!)
4. Add User Story 3 → Test independently → Deploy/Demo (Core value - Roadmap generation!)
5. Add User Story 4 → Test independently → Deploy/Demo (Revenue feature - Affiliate resources!)
6. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1 (Authentication)
   - Developer B: Can prepare User Story 2 DTOs and models (blocked on US1 for auth context)
3. After User Story 1 completes:
   - Developer A: User Story 3
   - Developer B: User Story 2
4. After User Story 2 completes:
   - Developer C: User Story 4
5. Stories integrate and test together

---

## Notes

- [P] tasks = different files, no dependencies, can run in parallel
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Follow Kotlin coding conventions and 500-line file limit
- All service methods require proper transaction management
- Use proper error handling with custom exceptions
- Verify Swagger documentation is accurate after implementation
