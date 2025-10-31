# Data Model: AI-Based Career Roadmap Platform (MVP)

**Date**: 2025-10-31
**Phase**: 1 - Design & Contracts
**Database**: PostgreSQL via Supabase

This document defines the database schema for PathFinder MVP, aligned with the Key Entities specified in spec.md and TRD Section 4 (Database Schema).

---

## Entity Relationship Diagram

```
┌──────────────┐
│    users     │
└──────┬───────┘
       │ 1
       │
       │ 1
┌──────▼───────┐        ┌──────────────────┐
│   profiles   │────────│   user_skills    │
└──────┬───────┘ 1    * └────────┬─────────┘
       │                         │
       │                         │ *
       │                    ┌────▼──────┐
       │                    │  skills   │
       │                    └───────────┘
       │ 1
       │
       │ *
┌──────▼───────┐
│  roadmaps    │
└──────┬───────┘
       │ 1
       │
       │ *
┌──────▼──────────┐        ┌────────────────────┐
│  roadmap_nodes  │────────│ node_dependencies  │
└──────┬──────────┘ *    * └────────────────────┘
       │ 1
       │
       │ *
┌──────▼──────────────┐
│ learning_resources  │
└─────────────────────┘
```

---

## Table Definitions

### 1. users

**Purpose**: Stores user authentication information managed by Supabase Auth.

**Note**: This table is auto-managed by Supabase Auth. We only reference it via foreign keys.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PRIMARY KEY | Supabase Auth user ID |
| email | varchar(255) | UNIQUE, NOT NULL | User email from OAuth |
| created_at | timestamp | NOT NULL, DEFAULT NOW() | Account creation timestamp |
| last_sign_in_at | timestamp | | Last successful login |

**Indexes**:
- PRIMARY KEY on `id`
- UNIQUE INDEX on `email`

**Managed By**: Supabase Auth (auto-created)

---

### 2. profiles

**Purpose**: Stores user career information collected during assessment.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | serial | PRIMARY KEY | Auto-increment profile ID |
| user_id | uuid | FOREIGN KEY → users(id), UNIQUE, NOT NULL | Links to Supabase Auth user |
| job_title | varchar(100) | | Current job title |
| years_experience | integer | CHECK (years_experience >= 0) | Total years of work experience |
| industry | varchar(100) | | Current industry sector |
| target_role | varchar(100) | | Desired job role/position |
| target_companies | text[] | | Array of target company names |
| completion_status | varchar(20) | NOT NULL, DEFAULT 'incomplete' | 'incomplete' \| 'complete' |
| created_at | timestamp | NOT NULL, DEFAULT NOW() | Profile creation time |
| updated_at | timestamp | NOT NULL, DEFAULT NOW() | Last update time |

**Indexes**:
- PRIMARY KEY on `id`
- UNIQUE INDEX on `user_id`
- INDEX on `completion_status` (filter incomplete profiles)

**Constraints**:
- `completion_status` IN ('incomplete', 'complete')
- `years_experience` >= 0

**Row Level Security (RLS)**:
```sql
-- Users can only access their own profile
CREATE POLICY "Users can view own profile"
  ON profiles FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY "Users can update own profile"
  ON profiles FOR UPDATE
  USING (auth.uid() = user_id);
```

---

### 3. skills

**Purpose**: Master list of all skills/technologies in the system.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | serial | PRIMARY KEY | Auto-increment skill ID |
| name | varchar(100) | UNIQUE, NOT NULL | Skill name (e.g., "React", "Python") |
| category | varchar(50) | NOT NULL | Skill category (see enum below) |
| market_demand | integer | CHECK (market_demand BETWEEN 0 AND 100) | Current demand score (0-100) |
| created_at | timestamp | NOT NULL, DEFAULT NOW() | Skill added to system |

**Enums**:
```sql
CREATE TYPE skill_category AS ENUM (
  'frontend',
  'backend',
  'database',
  'devops',
  'mobile',
  'design',
  'soft_skills',
  'other'
);
```

**Indexes**:
- PRIMARY KEY on `id`
- UNIQUE INDEX on `name`
- INDEX on `category` (filter skills by category)

**Constraints**:
- `market_demand` BETWEEN 0 AND 100

---

### 4. user_skills

**Purpose**: Links users to skills with proficiency levels.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | serial | PRIMARY KEY | Auto-increment ID |
| profile_id | integer | FOREIGN KEY → profiles(id) ON DELETE CASCADE, NOT NULL | User's profile |
| skill_id | integer | FOREIGN KEY → skills(id) ON DELETE CASCADE, NOT NULL | Skill reference |
| proficiency_level | varchar(20) | NOT NULL | Proficiency level (see enum below) |
| created_at | timestamp | NOT NULL, DEFAULT NOW() | Skill added |
| updated_at | timestamp | NOT NULL, DEFAULT NOW() | Proficiency updated |

**Enums**:
```sql
CREATE TYPE proficiency_level AS ENUM (
  'beginner',
  'intermediate',
  'advanced',
  'expert'
);
```

**Indexes**:
- PRIMARY KEY on `id`
- UNIQUE INDEX on `(profile_id, skill_id)` (prevent duplicate skills per user)
- INDEX on `profile_id` (query user's skills)

**Constraints**:
- UNIQUE (profile_id, skill_id) - one skill entry per user

**Row Level Security (RLS)**:
```sql
CREATE POLICY "Users can view own skills"
  ON user_skills FOR SELECT
  USING (profile_id IN (
    SELECT id FROM profiles WHERE user_id = auth.uid()
  ));
```

---

### 5. roadmaps

**Purpose**: Stores generated career roadmaps for users.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | serial | PRIMARY KEY | Auto-increment roadmap ID |
| user_id | uuid | FOREIGN KEY → users(id) ON DELETE CASCADE, NOT NULL | Roadmap owner |
| target_role | varchar(100) | NOT NULL | Goal job role |
| estimated_completion_months | integer | CHECK (estimated_completion_months > 0) | Estimated time to complete |
| status | varchar(20) | NOT NULL, DEFAULT 'active' | Roadmap status (see enum below) |
| generated_at | timestamp | NOT NULL, DEFAULT NOW() | AI generation timestamp |
| last_accessed_at | timestamp | | Last time user viewed roadmap |

**Enums**:
```sql
CREATE TYPE roadmap_status AS ENUM (
  'active',
  'archived',
  'completed'
);
```

**Indexes**:
- PRIMARY KEY on `id`
- INDEX on `user_id` (query user's roadmaps)
- INDEX on `status` (filter active roadmaps)

**Constraints**:
- `estimated_completion_months` > 0

**Row Level Security (RLS)**:
```sql
CREATE POLICY "Users can view own roadmaps"
  ON roadmaps FOR SELECT
  USING (user_id = auth.uid());
```

---

### 6. roadmap_nodes

**Purpose**: Individual learning objectives or projects within a roadmap.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | serial | PRIMARY KEY | Auto-increment node ID |
| roadmap_id | integer | FOREIGN KEY → roadmaps(id) ON DELETE CASCADE, NOT NULL | Parent roadmap |
| title | varchar(200) | NOT NULL | Learning objective title |
| description | text | | Detailed description |
| node_type | varchar(20) | NOT NULL | 'core' or 'expansion' path |
| estimated_hours | integer | CHECK (estimated_hours > 0) | Time investment estimate |
| difficulty_level | varchar(20) | NOT NULL | Difficulty (see enum below) |
| sequence_order | integer | NOT NULL | Order within roadmap |
| completion_status | boolean | NOT NULL, DEFAULT FALSE | User completed this node |
| created_at | timestamp | NOT NULL, DEFAULT NOW() | Node created |

**Enums**:
```sql
CREATE TYPE node_type AS ENUM ('core', 'expansion');
CREATE TYPE difficulty_level AS ENUM ('beginner', 'intermediate', 'advanced', 'expert');
```

**Indexes**:
- PRIMARY KEY on `id`
- INDEX on `roadmap_id` (query nodes for a roadmap)
- INDEX on `(roadmap_id, sequence_order)` (ordered node retrieval)

**Constraints**:
- `estimated_hours` > 0
- `node_type` IN ('core', 'expansion')

**Row Level Security (RLS)**:
```sql
CREATE POLICY "Users can view own roadmap nodes"
  ON roadmap_nodes FOR SELECT
  USING (roadmap_id IN (
    SELECT id FROM roadmaps WHERE user_id = auth.uid()
  ));
```

---

### 7. node_dependencies

**Purpose**: Defines prerequisite relationships between roadmap nodes.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| dependent_node_id | integer | FOREIGN KEY → roadmap_nodes(id) ON DELETE CASCADE, NOT NULL | Node that requires prerequisite |
| prerequisite_node_id | integer | FOREIGN KEY → roadmap_nodes(id) ON DELETE CASCADE, NOT NULL | Node that must be completed first |
| dependency_type | varchar(20) | NOT NULL, DEFAULT 'required' | 'required' or 'recommended' |

**Composite Primary Key**:
- PRIMARY KEY (dependent_node_id, prerequisite_node_id)

**Indexes**:
- PRIMARY KEY on `(dependent_node_id, prerequisite_node_id)`
- INDEX on `prerequisite_node_id` (reverse lookup)

**Constraints**:
- `dependency_type` IN ('required', 'recommended')
- `dependent_node_id` != `prerequisite_node_id` (prevent self-reference)

**Check Constraints**:
```sql
ALTER TABLE node_dependencies
ADD CONSTRAINT no_self_dependency
CHECK (dependent_node_id != prerequisite_node_id);
```

---

### 8. learning_resources

**Purpose**: External educational content recommendations for roadmap nodes.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | serial | PRIMARY KEY | Auto-increment resource ID |
| node_id | integer | FOREIGN KEY → roadmap_nodes(id) ON DELETE CASCADE, NOT NULL | Associated roadmap node |
| title | varchar(200) | NOT NULL | Resource title |
| provider | varchar(100) | NOT NULL | Platform (e.g., "Udemy", "Coursera") |
| url | text | NOT NULL | Resource URL with affiliate tracking |
| description | text | | Brief description |
| content_type | varchar(20) | NOT NULL | Type of content (see enum below) |
| estimated_cost_usd | decimal(10,2) | CHECK (estimated_cost_usd >= 0) | Price in USD (0 = free) |
| quality_rating | decimal(3,2) | CHECK (quality_rating BETWEEN 0 AND 5) | Rating out of 5 |
| created_at | timestamp | NOT NULL, DEFAULT NOW() | Resource added |

**Enums**:
```sql
CREATE TYPE content_type AS ENUM (
  'course',
  'book',
  'video',
  'article',
  'tutorial',
  'certification'
);
```

**Indexes**:
- PRIMARY KEY on `id`
- INDEX on `node_id` (query resources for a node)
- INDEX on `quality_rating DESC` (sort by quality)

**Constraints**:
- `estimated_cost_usd` >= 0
- `quality_rating` BETWEEN 0.0 AND 5.0

---

## Database Initialization Script

```sql
-- Enable UUID extension for Supabase Auth
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Create ENUMs
CREATE TYPE skill_category AS ENUM (
  'frontend', 'backend', 'database', 'devops', 'mobile', 'design', 'soft_skills', 'other'
);

CREATE TYPE proficiency_level AS ENUM ('beginner', 'intermediate', 'advanced', 'expert');
CREATE TYPE roadmap_status AS ENUM ('active', 'archived', 'completed');
CREATE TYPE node_type AS ENUM ('core', 'expansion');
CREATE TYPE difficulty_level AS ENUM ('beginner', 'intermediate', 'advanced', 'expert');
CREATE TYPE content_type AS ENUM ('course', 'book', 'video', 'article', 'tutorial', 'certification');

-- Create tables (users table managed by Supabase Auth)

CREATE TABLE profiles (
  id SERIAL PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE UNIQUE NOT NULL,
  job_title VARCHAR(100),
  years_experience INTEGER CHECK (years_experience >= 0),
  industry VARCHAR(100),
  target_role VARCHAR(100),
  target_companies TEXT[],
  completion_status VARCHAR(20) NOT NULL DEFAULT 'incomplete',
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE skills (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) UNIQUE NOT NULL,
  category skill_category NOT NULL,
  market_demand INTEGER CHECK (market_demand BETWEEN 0 AND 100),
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE user_skills (
  id SERIAL PRIMARY KEY,
  profile_id INTEGER REFERENCES profiles(id) ON DELETE CASCADE NOT NULL,
  skill_id INTEGER REFERENCES skills(id) ON DELETE CASCADE NOT NULL,
  proficiency_level proficiency_level NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
  UNIQUE (profile_id, skill_id)
);

CREATE TABLE roadmaps (
  id SERIAL PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE NOT NULL,
  target_role VARCHAR(100) NOT NULL,
  estimated_completion_months INTEGER CHECK (estimated_completion_months > 0),
  status roadmap_status NOT NULL DEFAULT 'active',
  generated_at TIMESTAMP NOT NULL DEFAULT NOW(),
  last_accessed_at TIMESTAMP
);

CREATE TABLE roadmap_nodes (
  id SERIAL PRIMARY KEY,
  roadmap_id INTEGER REFERENCES roadmaps(id) ON DELETE CASCADE NOT NULL,
  title VARCHAR(200) NOT NULL,
  description TEXT,
  node_type node_type NOT NULL,
  estimated_hours INTEGER CHECK (estimated_hours > 0),
  difficulty_level difficulty_level NOT NULL,
  sequence_order INTEGER NOT NULL,
  completion_status BOOLEAN NOT NULL DEFAULT FALSE,
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE node_dependencies (
  dependent_node_id INTEGER REFERENCES roadmap_nodes(id) ON DELETE CASCADE NOT NULL,
  prerequisite_node_id INTEGER REFERENCES roadmap_nodes(id) ON DELETE CASCADE NOT NULL,
  dependency_type VARCHAR(20) NOT NULL DEFAULT 'required',
  PRIMARY KEY (dependent_node_id, prerequisite_node_id),
  CHECK (dependent_node_id != prerequisite_node_id)
);

CREATE TABLE learning_resources (
  id SERIAL PRIMARY KEY,
  node_id INTEGER REFERENCES roadmap_nodes(id) ON DELETE CASCADE NOT NULL,
  title VARCHAR(200) NOT NULL,
  provider VARCHAR(100) NOT NULL,
  url TEXT NOT NULL,
  description TEXT,
  content_type content_type NOT NULL,
  estimated_cost_usd DECIMAL(10,2) CHECK (estimated_cost_usd >= 0),
  quality_rating DECIMAL(3,2) CHECK (quality_rating BETWEEN 0 AND 5),
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Create indexes
CREATE INDEX idx_profiles_user_id ON profiles(user_id);
CREATE INDEX idx_profiles_completion_status ON profiles(completion_status);
CREATE INDEX idx_skills_category ON skills(category);
CREATE INDEX idx_user_skills_profile_id ON user_skills(profile_id);
CREATE INDEX idx_roadmaps_user_id ON roadmaps(user_id);
CREATE INDEX idx_roadmaps_status ON roadmaps(status);
CREATE INDEX idx_roadmap_nodes_roadmap_id ON roadmap_nodes(roadmap_id);
CREATE INDEX idx_roadmap_nodes_order ON roadmap_nodes(roadmap_id, sequence_order);
CREATE INDEX idx_node_dependencies_prerequisite ON node_dependencies(prerequisite_node_id);
CREATE INDEX idx_learning_resources_node_id ON learning_resources(node_id);
CREATE INDEX idx_learning_resources_rating ON learning_resources(quality_rating DESC);

-- Enable Row Level Security
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE user_skills ENABLE ROW LEVEL SECURITY;
ALTER TABLE roadmaps ENABLE ROW LEVEL SECURITY;
ALTER TABLE roadmap_nodes ENABLE ROW LEVEL SECURITY;

-- Create RLS policies
CREATE POLICY "Users can view own profile"
  ON profiles FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY "Users can update own profile"
  ON profiles FOR UPDATE
  USING (auth.uid() = user_id);

CREATE POLICY "Users can view own skills"
  ON user_skills FOR SELECT
  USING (profile_id IN (SELECT id FROM profiles WHERE user_id = auth.uid()));

CREATE POLICY "Users can view own roadmaps"
  ON roadmaps FOR SELECT
  USING (user_id = auth.uid());

CREATE POLICY "Users can view own roadmap nodes"
  ON roadmap_nodes FOR SELECT
  USING (roadmap_id IN (SELECT id FROM roadmaps WHERE user_id = auth.uid()));
```

---

## State Machines

### Profile Completion Status

```
┌─────────────┐
│ incomplete  │
└──────┬──────┘
       │ User completes survey
       │
       ▼
┌─────────────┐
│  complete   │
└─────────────┘
```

**Transitions**:
- `incomplete → complete`: User answers all required survey questions
- No reverse transition (profile stays complete once done)

---

### Roadmap Status

```
┌─────────┐
│ active  │──────────────┐
└────┬────┘              │
     │                   │
     │ User archives     │ User marks all nodes complete
     ▼                   ▼
┌──────────┐      ┌─────────────┐
│ archived │      │  completed  │
└──────────┘      └─────────────┘
```

**Transitions**:
- `active → archived`: User manually archives roadmap
- `active → completed`: All core nodes marked as complete
- No reverse transitions (roadmaps don't return to active)

---

## Data Volume Estimates (MVP)

| Table | Initial Rows | Growth Rate | Notes |
|-------|--------------|-------------|-------|
| users | 100 | +50/month | Managed by Supabase Auth |
| profiles | 100 | +50/month | 1:1 with users |
| skills | 500 | +10/month | Pre-populated master list |
| user_skills | 1,500 | +750/month | ~15 skills per user |
| roadmaps | 100 | +50/month | 1 roadmap per user initially |
| roadmap_nodes | 1,500 | +750/month | ~15 nodes per roadmap |
| node_dependencies | 2,250 | +1,125/month | ~1.5 dependencies per node |
| learning_resources | 4,500 | +2,250/month | ~3 resources per node |

**Total Initial Rows**: ~10,550
**Monthly Growth**: ~5,035 rows

---

## Migration Strategy

1. **Phase 1**: Create schema in Supabase dashboard
2. **Phase 2**: Populate `skills` table with common technologies
3. **Phase 3**: Enable RLS policies for all tables
4. **Phase 4**: Test RLS with sample users
5. **Phase 5**: Run performance benchmarks with 10k rows

---

**Next Steps**: Generate API contracts that reference these entities (contracts/api-spec.yaml)
