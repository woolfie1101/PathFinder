# Quick Start Guide: PathFinder Local Development

**Last Updated**: 2025-10-31
**Estimated Setup Time**: 30-45 minutes

This guide will help you set up the PathFinder development environment on your local machine.

---

## Prerequisites

Ensure you have the following installed:

| Tool | Minimum Version | Check Command | Install Link |
|------|-----------------|---------------|--------------|
| **JDK** | 17+ | `java -version` | [Oracle JDK](https://www.oracle.com/java/technologies/downloads/) or [OpenJDK](https://adoptium.net/) |
| **Kotlin** | 1.9+ | `kotlin -version` | Included with Gradle |
| **Node.js** | 18+ | `node --version` | [nodejs.org](https://nodejs.org/) |
| **npm** | 9+ | `npm --version` | Included with Node.js |
| **Git** | 2.30+ | `git --version` | [git-scm.com](https://git-scm.com/) |

### Optional but Recommended
- **IntelliJ IDEA** (Ultimate or Community): Kotlin/Spring Boot development
- **VS Code**: Frontend development with React/Next.js extensions

---

## Step 1: Clone Repository

```bash
git clone https://github.com/your-org/PathFinder.git
cd PathFinder
```

---

## Step 2: Set Up Supabase Project

### 2.1 Create Supabase Account
1. Go to [supabase.com](https://supabase.com/)
2. Sign up for a free account
3. Create a new project (choose region closest to you)
4. Wait 2-3 minutes for project initialization

### 2.2 Configure Database Schema
1. Open Supabase Dashboard → SQL Editor
2. Copy entire contents of `specs/001-ai-career-roadmap-mvp/data-model.md` (Database Initialization Script section)
3. Paste into SQL Editor and run
4. Verify tables created: Navigate to Table Editor and confirm 8 tables exist

### 2.3 Enable Google OAuth
1. In Supabase Dashboard → Authentication → Providers
2. Enable "Google" provider
3. Add Google OAuth credentials:
   - Go to [Google Cloud Console](https://console.cloud.google.com/)
   - Create new project or select existing
   - Enable "Google+ API"
   - Create OAuth 2.0 credentials (Web application)
   - Add authorized redirect URI: `https://your-project.supabase.co/auth/v1/callback`
   - Copy Client ID and Client Secret to Supabase
4. Save configuration

### 2.4 Get Supabase Credentials
In Supabase Dashboard → Project Settings → API:
- **Project URL**: `https://your-project.supabase.co`
- **anon public key**: `eyJhbG...` (anon/public role key)
- **service_role key**: `eyJhbG...` (DO NOT expose in frontend)
- **JWT Secret**: Found in Settings → API → JWT Settings

---

## Step 3: Get Gemini API Key

1. Go to [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Sign in with Google account
3. Click "Create API Key"
4. Select existing Google Cloud project or create new
5. Copy generated API key (starts with `AIza...`)

---

## Step 4: Backend Setup (Spring Boot)

### 4.1 Navigate to Backend Directory
```bash
cd backend
```

### 4.2 Create Environment Configuration
Create `src/main/resources/application-dev.yml`:

```yaml
spring:
  application:
    name: pathfinder
  profiles:
    active: dev

supabase:
  url: https://your-project.supabase.co
  anon-key: your-anon-key-here
  jwt-secret: your-jwt-secret-here

gemini:
  api-key: your-gemini-api-key-here
  model: gemini-2.0-flash

server:
  port: 8080
  servlet:
    context-path: /api

logging:
  level:
    root: INFO
    com.pathfinder: DEBUG
```

**IMPORTANT**: Add `application-dev.yml` to `.gitignore` to prevent committing secrets.

### 4.3 Build the Project
```bash
./gradlew clean build
```

Expected output: `BUILD SUCCESSFUL`

### 4.4 Run Backend Server
```bash
./gradlew bootRun --args='--spring.profiles.active=dev'
```

Server starts on `http://localhost:8080`

### 4.5 Verify Backend is Running
Open browser: `http://localhost:8080/api/swagger-ui.html`

You should see Swagger UI with all API endpoints documented.

---

## Step 5: Frontend Setup (Next.js)

### 5.1 Navigate to Frontend Directory
```bash
cd ../frontend  # From backend directory
# OR
cd frontend     # From repository root
```

### 5.2 Install Dependencies
```bash
npm install
```

This installs all packages from `package.json` (~2-3 minutes).

### 5.3 Create Environment Variables
Create `.env.local` file in `frontend/` directory:

```bash
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here

# Backend API
NEXT_PUBLIC_API_URL=http://localhost:8080/api

# App Configuration
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

**IMPORTANT**: Add `.env.local` to `.gitignore`.

### 5.4 Run Development Server
```bash
npm run dev
```

Frontend starts on `http://localhost:3000`

### 5.5 Verify Frontend is Running
Open browser: `http://localhost:3000`

You should see the PathFinder landing page with "Sign in with Google" button.

---

## Step 6: Verify End-to-End Flow

### 6.1 Test Authentication
1. Click "Sign in with Google" on `http://localhost:3000`
2. Authorize with Google account
3. Should redirect back to dashboard
4. Check browser DevTools → Network tab:
   - Should see successful API call to `/api/auth/me`
   - Response includes user ID and email

### 6.2 Test Profile Creation
1. Navigate to survey page
2. Answer 2-3 questions
3. Check browser DevTools → Network:
   - POST to `/api/survey/answer` returns 200 OK
   - GET to `/api/survey/question` returns next question

### 6.3 Test Database Connection
```bash
# In Supabase Dashboard → Table Editor → profiles
# Verify your profile row was created with your user_id
```

---

## Running Tests

### Backend Tests
```bash
cd backend
./gradlew test
```

Expected: All tests pass (green checkmarks)

### Frontend Tests
```bash
cd frontend
npm run test
```

---

## Common Troubleshooting

### Problem: "Port 8080 already in use"
**Solution**:
```bash
# Find process using port 8080
lsof -i :8080

# Kill the process
kill -9 <PID>

# OR change port in application-dev.yml
server:
  port: 8081
```

### Problem: "Cannot connect to Supabase"
**Solution**:
1. Verify Supabase URL and keys in `.env.local` and `application-dev.yml`
2. Check Supabase project status in dashboard (should be "Healthy")
3. Verify RLS policies are enabled (see data-model.md)

### Problem: "Gemini API quota exceeded"
**Solution**:
1. Check free tier limits: 5 requests/minute
2. Wait 1 minute between requests
3. Consider upgrading to paid tier in Google Cloud Console

### Problem: "CORS errors in browser"
**Solution**:
Add CORS configuration to Spring Boot:
```kotlin
@Configuration
class CorsConfig {
    @Bean
    fun corsConfigurer() = object : WebMvcConfigurer {
        override fun addCorsMappings(registry: CorsRegistry) {
            registry.addMapping("/api/**")
                .allowedOrigins("http://localhost:3000")
                .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE")
                .allowedHeaders("*")
                .allowCredentials(true)
        }
    }
}
```

### Problem: "JWT token validation fails"
**Solution**:
1. Verify `supabase.jwt-secret` matches Supabase dashboard value exactly
2. Check token expiration (default 1 hour)
3. Try logging out and back in to get fresh token

### Problem: "React Flow visualization not rendering"
**Solution**:
```bash
# Reinstall React Flow dependencies
cd frontend
npm uninstall reactflow
npm install reactflow@latest
npm run dev
```

---

## Development Workflow

### Starting Both Servers
Use two terminal windows:

**Terminal 1 (Backend)**:
```bash
cd backend
./gradlew bootRun --args='--spring.profiles.active=dev'
```

**Terminal 2 (Frontend)**:
```bash
cd frontend
npm run dev
```

### Hot Reloading
- **Backend**: Changes require restart (`Ctrl+C` then `./gradlew bootRun`)
- **Frontend**: Auto-reloads on file save (Fast Refresh)

---

## Accessing Key URLs

| Service | URL | Purpose |
|---------|-----|---------|
| **Frontend** | http://localhost:3000 | Main application |
| **Backend API** | http://localhost:8080/api | REST API |
| **Swagger UI** | http://localhost:8080/api/swagger-ui.html | API documentation |
| **Supabase Dashboard** | https://supabase.com/dashboard | Database admin |
| **Gemini Studio** | https://aistudio.google.com/ | Test AI prompts |

---

## Next Steps

1. **Explore API**: Use Swagger UI to test endpoints manually
2. **Seed Database**: Add sample skills to `skills` table
3. **Customize Prompts**: Edit AI prompts in `AIService.kt`
4. **Run Tests**: Execute backend and frontend test suites
5. **Read Plan**: Review `specs/001-ai-career-roadmap-mvp/plan.md` for architecture details

---

## Getting Help

- **API Issues**: Check Swagger UI responses and `backend/logs/`
- **Frontend Errors**: Open browser DevTools → Console tab
- **Database Issues**: Supabase Dashboard → Logs & Reports
- **Authentication Problems**: Verify Supabase Auth logs in dashboard

---

## Production Deployment (Future)

This guide covers **local development only**. For production deployment:
- Set up environment variables on hosting platform (Vercel, Railway, etc.)
- Configure production database connection strings
- Enable HTTPS and update OAuth redirect URIs
- Set up CI/CD pipelines

See deployment guide (to be created) for production setup.

---

**You're all set!** 🎉

Your PathFinder development environment is ready. Start coding by exploring:
- `backend/src/main/kotlin/com/pathfinder/` - Backend code
- `frontend/src/` - Frontend code
- `specs/001-ai-career-roadmap-mvp/` - Design docs
