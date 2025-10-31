# Technology Research: AI-Based Career Roadmap Platform (MVP)

**Date**: 2025-10-31
**Phase**: 0 - Research & Decisions
**Status**: Completed

This document captures research findings and technical decisions for the PathFinder MVP implementation.

---

## 1. Supabase Auth + Spring Boot Integration

### Decision
Use Supabase's JWT tokens issued at the Next.js frontend and validate them in Spring Boot's Spring Security filter chain. This creates a stateless, scalable authentication layer.

### Rationale
- **Stateless Architecture**: Aligns with TRD Section 6.1 security requirements and scalability goals
- **Industry Standard**: JWT-based authentication is proven at scale (1000+ concurrent users)
- **Simplified Frontend**: Supabase handles OAuth2 complexity, Spring Boot only validates
- **Security**: Tokens are validated server-side on every request, preventing tampering

### Implementation Approach

**Dependencies (build.gradle.kts)**:
```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-security")
    implementation("io.jsonwebtoken:jjwt-api:0.11.5")
    runtimeOnly("io.jsonwebtoken:jjwt-impl:0.11.5")
    runtimeOnly("io.jsonwebtoken:jjwt-jackson:0.11.5")
}
```

**Environment Variables**:
```properties
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_JWT_SECRET=your-jwt-secret-from-dashboard
SUPABASE_ANON_KEY=your-anon-key
```

**Authentication Flow**:
1. Next.js frontend handles OAuth2 with Supabase (PKCE flow)
2. Supabase issues JWT tokens (access + refresh)
3. Next.js stores tokens in httpOnly cookies
4. Each API request includes `Authorization: Bearer {token}` header
5. Spring Boot `JwtAuthenticationFilter` validates token before processing
6. Spring Security context populated with user ID and claims

**Key Components**:
- `JwtService`: Validates tokens using JJWT library and Supabase JWT secret
- `JwtAuthenticationFilter`: Intercepts requests, extracts/validates tokens, populates SecurityContext
- `SecurityConfig`: Configures stateless session management, permits public endpoints

### Alternatives Considered
- **Spring Security OAuth2 Client**: Rejected - adds unnecessary complexity, Supabase already handles OAuth
- **Session-based Auth**: Rejected - violates stateless architecture principle, doesn't scale horizontally
- **Custom Token Format**: Rejected - JWT is industry standard with proven libraries

### Pitfalls to Avoid
1. Never store JWT secret in version control - use environment variables
2. Don't cache JWKS longer than 1 hour - prevents key rotation issues
3. Don't use localStorage for tokens on frontend - vulnerable to XSS
4. Always validate tokens server-side - never trust client-provided claims
5. Configure short-lived access tokens (1 hour maximum)

---

## 2. Exposed ORM Best Practices

### Decision
Use **DAO API** (not DSL) for all database operations, with explicit transaction management and eager loading for relationship queries.

### Rationale
- **Relationship Mapping**: DAO API provides `via()` for many-to-many relationships (NodeDependency)
- **N+1 Prevention**: `.with()` and `.load()` methods only available in DAO API
- **Type Safety**: Exposed provides compile-time safety while avoiding Hibernate complexity
- **TRD Compliance**: Section 2.2 specifies Exposed for Repository Layer

### Implementation Patterns

**Transaction Management**:
```kotlin
// All repository methods wrapped in transaction blocks
fun createRoadmap(roadmap: Roadmap): Roadmap = transaction {
    RoadmapEntity.new {
        userId = roadmap.userId
        targetRole = roadmap.targetRole
        status = "active"
    }.toModel()
}
```

**N+1 Prevention**:
```kotlin
// Load all nodes with their dependencies in single query
fun getRoadmapWithNodes(roadmapId: Int): Roadmap = transaction {
    val roadmap = RoadmapEntity.findById(roadmapId)
        ?.load(RoadmapEntity::nodes) // Prevents N+1
        ?: throw NotFoundException()

    roadmap.nodes.with(RoadmapNodeEntity::dependencies) // Eager load
    roadmap.toModel()
}
```

**Many-to-Many Relationships (NodeDependency)**:
```kotlin
object NodeDependenciesTable : Table("node_dependencies") {
    val dependentNodeId = reference("dependent_node_id", RoadmapNodesTable)
    val prerequisiteNodeId = reference("prerequisite_node_id", RoadmapNodesTable)
    val dependencyType = varchar("dependency_type", 20) // "required" or "recommended"

    override val primaryKey = PrimaryKey(dependentNodeId, prerequisiteNodeId)
}

class RoadmapNodeEntity(id: EntityID<Int>) : IntEntity(id) {
    var roadmap by RoadmapEntity referencedOn RoadmapNodesTable.roadmapId
    var prerequisites by RoadmapNodeEntity via NodeDependenciesTable
    var dependents by RoadmapNodeEntity via NodeDependenciesTable
}
```

### Performance Optimizations
- Enable connection pooling via HikariCP (default in Spring Boot)
- Add indexes on foreign keys and frequently queried columns
- Use `selectBatchSize` for bulk queries
- Avoid raw SQL - leverage Exposed's type-safe DSL for parameterized queries

### Testing Strategy
- Use in-memory H2 database for unit tests
- Wrap tests in transaction blocks with rollback
- Verify eager loading with query count assertions
- Integration tests against real PostgreSQL (Testcontainers)

---

## 3. Gemini AI Integration

### Decision
Use **Gemini 2.0 Flash** with structured JSON output schemas for dynamic question generation and roadmap creation.

### Rationale
- **Cost-Effective**: $0.30 input / $2.50 output per 1M tokens (vs Pro at $1.25/$10)
- **Performance**: Meets 3-second roadmap generation requirement
- **Structured Output**: Native JSON schema support ensures parseable responses
- **Context Window**: 1M tokens supports comprehensive user profile history
- **TRD Compliance**: External LLM API integration per Section 2.1

### API Details

**Pricing (Paid Tier)**:
- Gemini 2.0 Flash: $0.30 input, $2.50 output per 1M tokens
- Rate Limits: Free tier = 5 RPM, Paid tier = significantly higher

**Library**:
```kotlin
dependencies {
    implementation("com.google.genai:google-genai:1.0.0")
}
```

**Structured Output Example**:
```kotlin
val questionSchema = schema {
    properties {
        property("question", STRING) { description = "The question text" }
        property("context_type", STRING) {
            enum = listOf("skill", "experience", "goal", "preference")
        }
        property("required", BOOLEAN)
    }
    required = listOf("question", "context_type")
}

val response = model.generateContent(prompt) {
    responseSchema = questionSchema
}
```

### Implementation Strategy

**Dynamic Question Generation**:
- Maintain conversation history in database
- Send full context with each API call (stateless)
- Use structured schema to enforce consistent question format
- Parse JSON response directly without regex

**Roadmap Generation**:
- Provide user profile as structured JSON in prompt
- Define roadmap schema with nodes, dependencies, difficulty
- Implement timeout handling (fallback to cached templates if > 3 seconds)
- Cache common roadmap patterns to reduce API calls

**Error Handling**:
- **429 (Rate Limited)**: Exponential backoff (1s → 2s → 4s), max 3 retries
- **500/503 (Server Error)**: Same backoff strategy
- **Timeout**: Reduce prompt complexity or use cached fallback
- **Invalid JSON**: Retry with stricter schema constraints

### Context Management
- Store conversation history per user in database
- Enable implicit context caching (90% cost reduction on cache hits)
- Pass relevant context window (last 10 interactions) per request
- Leverage 1M token window for comprehensive profiles

### Alternatives Considered
- **OpenAI GPT-4**: Rejected - higher cost ($10-$30/1M tokens), similar capability
- **Claude**: Rejected - more expensive, no structured output guarantee
- **Local LLM**: Rejected - infrastructure complexity, quality concerns

---

## 4. Next.js 14 + Zustand State Management

### Decision
Use **Next.js 14 App Router** with hybrid Server/Client Components, **Zustand** for client state, and **React Query** for server state.

### Rationale
- **App Router**: Standard for Next.js 14+, built-in auth middleware support
- **Server Components**: Reduce client bundle, improve performance
- **Separation of Concerns**: Zustand (UI state) + React Query (API data) prevents duplication
- **TRD Compliance**: Section 2.3 specifies Next.js 14 with Zustand

### Architecture Patterns

**Server vs Client Components**:
```
Server Components (default):
- Layout authentication checks
- Load user session server-side
- SEO-critical content

Client Components ("use client"):
- Interactive forms
- Real-time UI updates
- Zustand store subscriptions
```

**Zustand Store Organization**:
```typescript
stores/
├── authStore.ts     // User ID, email, isAuthenticated, logout()
├── surveyStore.ts   // Current question, answers, progress
├── roadmapStore.ts  // Selected node, view mode (tree/list)
└── uiStore.ts       // Modals, sidebar, theme
```

**React Query Integration**:
```typescript
// Zustand manages UI state, React Query manages API data
const useRoadmap = () => {
  const selectedNodeId = useRoadmapStore(state => state.selectedNodeId)

  // React Query automatically caches based on selectedNodeId
  const { data, isLoading } = useQuery({
    queryKey: ['roadmap-node', selectedNodeId],
    queryFn: () => api.getRoadmapNode(selectedNodeId)
  })

  return { node: data, isLoading }
}
```

**Auth Flow**:
1. Middleware (`middleware.ts`) refreshes expired tokens
2. Server Component fetches session via Supabase
3. Pass minimal user data to Client Components
4. Zustand stores user ID/email (no sensitive tokens)
5. React Query handles protected API calls with automatic token injection

### Key Libraries
```json
{
  "dependencies": {
    "next": "^14.2.0",
    "react": "^18.3.0",
    "zustand": "^4.5.0",
    "@tanstack/react-query": "^5.0.0",
    "@supabase/supabase-js": "^2.45.0",
    "@supabase/ssr": "^0.5.0"
  }
}
```

### Alternatives Considered
- **Redux Toolkit**: Rejected - overkill for MVP, more boilerplate than Zustand
- **Context API**: Rejected - performance issues with frequent updates
- **Pages Router**: Rejected - deprecated, lacks Server Component support

---

## 5. Roadmap Tree Visualization

### Decision
Use **React Flow** for interactive roadmap visualization with Dagre layout algorithm.

### Rationale
- **React-Native**: Component-based architecture, integrates seamlessly
- **Performance**: Virtual rendering handles 100+ nodes efficiently (MVP needs 20-50)
- **Features**: Built-in zoom, pan, drag, minimap, controls
- **Layout Algorithms**: Dagre plugin for hierarchical tree layout
- **Production-Ready**: Used by Stripe, Zapier, Railway
- **Development Speed**: 2-3 days vs 1-2 weeks for D3.js custom implementation

### Implementation Plan

**Installation**:
```bash
npm install reactflow @dagrejs/dagre
```

**Basic Setup**:
```typescript
import ReactFlow, {
  Controls,
  Background,
  MiniMap,
  useNodesState,
  useEdgesState
} from 'reactflow'
import 'reactflow/dist/style.css'

export function RoadmapView({ roadmap }) {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes)
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges)

  return (
    <ReactFlow
      nodes={nodes}
      edges={edges}
      onNodesChange={onNodesChange}
      onEdgesChange={onEdgesChange}
      onlyRenderVisibleElements={true}
      fitView
    >
      <Background />
      <Controls />
      <MiniMap />
    </ReactFlow>
  )
}
```

**Dagre Layout for Hierarchical Trees**:
```typescript
import dagre from '@dagrejs/dagre'

const getLayoutedElements = (nodes, edges, direction = 'TB') => {
  const dagreGraph = new dagre.graphlib.Graph()
  dagreGraph.setDefaultEdgeLabel(() => ({}))
  dagreGraph.setGraph({ rankdir: direction })

  nodes.forEach(node => dagreGraph.setNode(node.id, { width: 250, height: 100 }))
  edges.forEach(edge => dagreGraph.setEdge(edge.source, edge.target))

  dagre.layout(dagreGraph)

  // Apply positions to nodes
  return nodes.map(node => ({
    ...node,
    position: dagreGraph.node(node.id)
  }))
}
```

### Performance Optimizations
- Enable `onlyRenderVisibleElements={true}` for viewport rendering
- Use `fitView` prop to auto-scale roadmap
- Implement virtual scrolling for 50+ nodes
- Lazy load node details on click

### Custom Node Types
```typescript
const nodeTypes = {
  coreNode: CoreNodeComponent,      // Essential learning path
  expansionNode: ExpansionNodeComponent, // Optional advanced topics
  completedNode: CompletedNodeComponent  // User completed nodes
}
```

### Alternatives Considered
- **D3.js**: Rejected - steeper learning curve, 1-2 weeks implementation time
- **Vis.js**: Rejected - less active maintenance, fewer React-native features
- **Custom SVG**: Rejected - 2-4 weeks development, maintenance burden

### Comparison Summary

| Library | Performance | Dev Time | Complexity | Maintenance |
|---------|-------------|----------|------------|-------------|
| React Flow | Excellent (20-100 nodes) | 2-3 days | Low | Minimal |
| D3.js | Excellent (1000+ nodes) | 1-2 weeks | High | High |
| Vis.js | Good (20-100 nodes) | 3-5 days | Medium | Medium |
| Custom | Variable | 2-4 weeks | Very High | High |

---

## 6. File Organization at 500-Line Limit

### Decision
Enforce strict 500-line limit per file through modular decomposition and single-responsibility principle.

### Rationale
- **TRD Requirement**: Section 7 mandates 500-line maximum
- **Maintainability**: Forces code organization and prevents monolithic files
- **Testability**: Smaller files easier to unit test
- **Code Review**: Reduces cognitive load during reviews

### Decomposition Strategies

**Backend (Kotlin)**:

**Service Layer** - Split by subdomain:
```
service/
├── auth/
│   ├── AuthService.kt              // Core auth operations
│   ├── TokenService.kt             // JWT handling
│   └── SessionService.kt           // Session management
├── roadmap/
│   ├── RoadmapService.kt           // CRUD operations
│   ├── RoadmapGenerationService.kt // AI integration
│   └── NodeDependencyService.kt    // Graph operations
└── survey/
    ├── SurveyService.kt            // Question flow
    └── AIQuestionService.kt        // Gemini integration
```

**Repository Layer** - One repository per entity:
```
repository/
├── UserRepository.kt
├── ProfileRepository.kt
├── RoadmapRepository.kt
├── RoadmapNodeRepository.kt
└── SkillRepository.kt
```

**Frontend (TypeScript)**:

**Feature-Based Modules**:
```
features/roadmap/
├── RoadmapTree.tsx               // Main visualization (< 300 lines)
├── NodeCard.tsx                  // Individual node UI
├── EdgeRenderer.tsx              // Custom edge styles
├── RoadmapControls.tsx           // Zoom/pan controls
└── hooks/
    ├── useRoadmapLayout.ts       // Layout calculations
    ├── useRoadmapData.ts         // Data fetching
    └── useNodeInteractions.ts    // Click/hover handlers
```

**Component Composition**:
```tsx
// Instead of 800-line Survey component:
features/survey/
├── SurveyFlow.tsx                // Orchestrator (< 200 lines)
├── QuestionCard.tsx              // Question display
├── AnswerInput.tsx               // Input handling
├── ProgressBar.tsx               // Progress indicator
└── hooks/
    ├── useSurveyState.ts         // State management
    └── useAIQuestions.ts         // AI integration
```

### Guidelines
- **Extract Helpers**: Move pure functions to `util/` directory
- **Custom Hooks**: Extract stateful logic from components
- **Composition**: Prefer component composition over conditional rendering
- **Split by Concern**: Separate data fetching, state, and presentation
- **Type Definitions**: Move complex types to separate `types/` files

### Monitoring
- Pre-commit hook to count lines (reject commits > 500 lines)
- ESLint/ktlint rules to flag large files
- Code review checklist includes line count verification

---

## Summary of Key Decisions

| Area | Decision | Library/Version |
|------|----------|-----------------|
| Backend Auth | Supabase JWT validation | jjwt 0.11.5 |
| ORM | Exposed DAO API | Exposed 0.45.x |
| AI Service | Gemini 2.0 Flash | google-genai 1.0.0 |
| Frontend Framework | Next.js App Router | Next.js 14.x |
| State Management | Zustand + React Query | Zustand 4.5, RQ 5.0 |
| Visualization | React Flow + Dagre | reactflow, @dagrejs/dagre |
| Code Organization | 500-line limit enforced | Pre-commit hooks |

All decisions align with TRD_Pathfinder.md specifications and MVP requirements from spec.md.

---

**Next Phase**: Proceed to Phase 1 - Design & Contracts (data-model.md, API contracts, quickstart.md)
