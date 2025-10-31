# Feature Specification: AI-Based Career Roadmap Platform (MVP)

**Feature Branch**: `001-ai-career-roadmap-mvp`
**Created**: 2025-10-31
**Status**: Draft
**Input**: User description: "AI-based personalized career roadmap platform with user onboarding, career assessment, and roadmap generation based on PRD, TRD, and Project documents"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Quick Social Login and Profile Creation (Priority: P1)

A career-focused professional wants to quickly access the platform and create their profile using their existing Google account without lengthy registration processes.

**Why this priority**: Foundation for all other features - without user authentication and basic profile, no other functionality can be delivered. This is the entry point to the entire platform.

**Independent Test**: Can be fully tested by completing social login flow (Google) and verifying user session is established, delivering immediate access to the platform.

**Acceptance Scenarios**:

1. **Given** a new user visits the platform, **When** they click "Sign up with Google", **Then** they are redirected to Google OAuth consent screen
2. **Given** user authorizes Google access, **When** OAuth completes successfully, **Then** user is redirected back to the platform with an active authenticated session
3. **Given** an authenticated user, **When** they close and reopen the browser, **Then** their session persists and they remain logged in
4. **Given** a returning user, **When** they click "Sign in with Google", **Then** they are authenticated without creating a duplicate account

---

### User Story 2 - AI-Powered Career Assessment (Priority: P2)

A professional wants to answer personalized questions about their career background, skills, and goals so the system can understand their current position and aspirations.

**Why this priority**: Core value proposition - gathering user data is essential for generating personalized roadmaps. Without this, the AI cannot provide tailored recommendations.

**Independent Test**: Can be tested by completing the AI-driven survey flow and verifying all responses are captured and stored, delivering a complete user profile ready for roadmap generation.

**Acceptance Scenarios**:

1. **Given** a newly registered user, **When** they access the platform for the first time, **Then** they are presented with an initial AI-generated career assessment question
2. **Given** user answers a question about their job role, **When** they submit their response, **Then** the AI generates a contextually relevant follow-up question based on their answer
3. **Given** user provides information about current skills, **When** they indicate their proficiency level, **Then** the system captures both the skill and proficiency rating
4. **Given** user completes all core questions, **When** they submit the final response, **Then** their profile is marked as complete and ready for roadmap generation
5. **Given** user provides vague or unclear answers, **When** the AI detects ambiguity, **Then** the system asks clarifying follow-up questions to gather more specific information

---

### User Story 3 - Personalized Career Roadmap Generation and Visualization (Priority: P3)

A professional wants to see a clear, visual representation of the learning path and projects they need to complete to achieve their career goals, with both essential and optional learning paths.

**Why this priority**: Primary deliverable and value proposition - this is what users came for. However, it depends on P1 (authentication) and P2 (profile data) being complete.

**Independent Test**: Can be tested by providing a complete user profile and verifying a structured, branching roadmap is generated and displayed visually, delivering actionable career guidance.

**Acceptance Scenarios**:

1. **Given** a user with a completed career profile, **When** they request roadmap generation, **Then** the AI analyzes their data and generates a personalized roadmap within 3 seconds
2. **Given** a generated roadmap, **When** user views it, **Then** they see a visual tree structure with clearly distinguished core path and expansion paths
3. **Given** a roadmap node in the core path, **When** user clicks on it, **Then** they see detailed information about the learning objective, expected time investment, and required prerequisites
4. **Given** a roadmap with expansion paths, **When** user explores optional branches, **Then** they can see how additional skills enhance their core competencies
5. **Given** a generated roadmap, **When** user reviews the learning sequence, **Then** nodes are ordered logically with clear dependencies (prerequisites must come before advanced topics)

---

### User Story 4 - External Learning Resource Recommendations (Priority: P4)

A professional wants to discover relevant paid courses, books, and educational content for each learning node in their roadmap to support their skill development.

**Why this priority**: Revenue generation feature and enhanced value - provides monetization through affiliate partnerships while helping users find quality learning resources.

**Independent Test**: Can be tested by viewing any roadmap node and verifying relevant external learning resources are displayed with affiliate links, delivering immediate access to curated learning content.

**Acceptance Scenarios**:

1. **Given** a user viewing a roadmap node, **When** they expand the learning resources section, **Then** they see at least 2-3 relevant external courses or content recommendations
2. **Given** recommended learning resources, **When** user clicks on a resource link, **Then** they are redirected to the external platform with proper affiliate tracking
3. **Given** a learning resource recommendation, **When** user views it, **Then** they see the resource title, provider, brief description, and estimated cost
4. **Given** multiple resource options, **When** user compares them, **Then** resources are ordered by relevance and quality rating

---

### Edge Cases

- What happens when a user provides contradictory information during the AI assessment (e.g., claims 10 years experience but lists only junior-level skills)?
- How does the system handle users who abandon the survey midway and return days later?
- What happens when the AI cannot generate a viable roadmap due to insufficient or unclear profile data?
- How does the system handle users with very niche or uncommon career goals that don't match existing patterns?
- What happens when external learning resource APIs are unavailable or return no results?
- How does the system handle users who change their career goals after a roadmap has been generated?
- What happens when a user's target role or company requires skills outside the system's current knowledge base?

## Requirements *(mandatory)*

### Functional Requirements

#### Authentication & User Management

- **FR-001**: System MUST support user registration and login via Google OAuth2 social authentication
- **FR-002**: System MUST create and maintain persistent user sessions after successful authentication
- **FR-003**: System MUST securely store user authentication tokens and credentials using industry-standard encryption
- **FR-004**: System MUST prevent duplicate account creation when a user authenticates with the same social account multiple times

#### Career Assessment & Profile Management

- **FR-005**: System MUST present users with an initial career assessment questionnaire upon first login
- **FR-006**: AI MUST generate contextually relevant follow-up questions based on user's previous responses during the assessment
- **FR-007**: System MUST capture and store the following profile information: job role, years of experience, current skill set, skill proficiency levels, career goals, and target companies/roles
- **FR-008**: System MUST validate that required profile fields are completed before allowing roadmap generation
- **FR-009**: System MUST allow users to save partial progress during the assessment and resume later
- **FR-010**: System MUST allow users to update their profile information after initial completion

#### Roadmap Generation & Visualization

- **FR-011**: AI MUST analyze user profile data and generate a personalized career development roadmap within 3 seconds
- **FR-012**: Generated roadmap MUST distinguish between core path (essential skills/projects) and expansion paths (optional advanced topics)
- **FR-013**: System MUST visualize the roadmap as a branching tree structure with clear node relationships
- **FR-014**: Each roadmap node MUST include: learning objective title, description, estimated time investment, prerequisite dependencies, and difficulty level
- **FR-015**: System MUST ensure roadmap nodes are sequenced logically based on skill dependencies (prerequisites before advanced topics)
- **FR-016**: System MUST persist generated roadmaps so users can access them across multiple sessions
- **FR-017**: AI SHOULD incorporate current market trends and job posting requirements when generating roadmaps, with market data refreshed weekly during off-peak hours

#### Learning Resource Integration

- **FR-018**: System MUST recommend at least 2-3 external learning resources (courses, books, content) for each roadmap node
- **FR-019**: Learning resource recommendations MUST include: title, provider/platform, description, estimated cost, and quality rating
- **FR-020**: System MUST generate affiliate tracking links for recommended external resources
- **FR-021**: Learning resource links MUST open in a new browser tab/window to preserve user's roadmap session

#### Data & Security

- **FR-022**: System MUST encrypt all personally identifiable information (PII) at rest using industry-standard encryption
- **FR-023**: System MUST sanitize and validate all user inputs to prevent injection attacks
- **FR-024**: System MUST implement proper authorization checks ensuring users can only access their own profile and roadmap data
- **FR-025**: System MUST maintain audit logs of user authentication events and data access

### Key Entities *(include if feature involves data)*

- **User**: Represents a platform user with authentication credentials (OAuth tokens), email, profile completion status, and account creation timestamp. Links to Profile and Roadmap entities.

- **Profile**: Represents user's career information including current job title, years of experience, industry, target role, target companies, and completion status. Has one-to-many relationship with UserSkills.

- **UserSkill**: Represents a specific skill possessed by the user with proficiency level (beginner, intermediate, advanced, expert) and last updated timestamp. Belongs to a Profile.

- **Skill**: Master list of all skills/technologies in the system with standardized names, categories (frontend, backend, DevOps, etc.), and current market demand indicators.

- **Roadmap**: Represents a generated career development plan for a user, including generation timestamp, target role, estimated completion timeframe, and current status (active, archived). Has one-to-many relationship with RoadmapNodes.

- **RoadmapNode**: Individual learning objective or project within a roadmap, containing title, description, node type (core/expansion path), estimated time investment, difficulty level, sequence order, and completion status. Has many-to-many relationship with other RoadmapNodes (dependencies).

- **NodeDependency**: Represents prerequisite relationships between roadmap nodes, linking a prerequisite node to a dependent node with dependency type (required, recommended).

- **LearningResource**: External educational content recommendation with title, provider, URL (with affiliate tracking), description, content type (course, book, video, article), estimated cost, and quality rating. Linked to specific RoadmapNodes.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Users can complete the entire authentication and onboarding flow (signup to profile completion) in under 10 minutes
- **SC-002**: AI generates personalized roadmaps within 3 seconds of receiving complete profile data
- **SC-003**: 85% of users successfully complete the career assessment questionnaire without abandoning midway
- **SC-004**: Generated roadmaps contain an average of 8-15 learning nodes in the core path and 3-8 nodes in expansion paths
- **SC-005**: Each roadmap node displays at least 2 relevant external learning resource recommendations
- **SC-006**: Users can visually navigate and understand the roadmap structure without additional instructions or tutorials
- **SC-007**: System maintains 99.5% uptime for authentication and core roadmap generation features
- **SC-008**: Page load times for roadmap visualization remain under 2 seconds for roadmaps with up to 20 nodes
- **SC-009**: 70% of users who complete profile creation proceed to generate and view their roadmap
- **SC-010**: Zero security incidents related to unauthorized access to user profile or roadmap data

### Assumptions

- Users have access to modern web browsers (Chrome, Firefox, Safari, Edge - latest 2 versions)
- Users have reliable internet connectivity for real-time AI interactions
- Google OAuth service availability is 99.9% or higher
- External learning resource affiliate programs have established APIs or web scraping is legally permissible
- Initial user base is Korean-speaking professionals, with potential for English localization in post-MVP
- AI model (Gemini or equivalent LLM) has sufficient knowledge of current technology trends and career paths
- Users are willing to invest 5-10 minutes completing the career assessment
- Roadmap generation does not require human expert review in MVP phase
- External learning content platforms (Udemy, Coursera, etc.) maintain stable affiliate programs

### Out of Scope (Post-MVP)

The following features are explicitly excluded from this MVP release:

- Goal-based scheduling and calendar integration (automatic weekly/monthly task distribution)
- Premium subscription tiers with advanced analytics and mentoring features
- Career expansion roadmap generation for exploring multiple career paths simultaneously
- Community features, forums, or peer interaction capabilities
- Mentor matching and connection with industry professionals
- Automated resume/portfolio generation based on roadmap progress
- Progress tracking and completion badges/gamification
- Mobile native applications (iOS/Android)
- Kakao social login (only Google OAuth in MVP)
- Real-time AI Q&A chat functionality
- Integration with job boards or applicant tracking systems
- Multi-language support (English localization)
- Detailed market positioning reports and salary benchmarking
