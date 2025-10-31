# TRD (기술 요구사항 정의서): Project Pathfinder

## 1. 시스템 개요

### 1.1. 목표
본 문서는 'Project Pathfinder'의 기술 스택, 아키텍처, 개발 표준 등을 정의하여 성공적인 제품 개발을 위한 기술적 방향을 제시하는 것을 목표로 한다.

### 1.2. 핵심 기술 원칙
- **모듈성 및 재사용성:** 코드의 재사용성을 극대화하여 개발 효율성을 높인다.
- **유지보수성:** 명확한 아키텍처와 코드 스타일을 통해 유지보수가 용이한 시스템을 구축한다.
- **확장성:** 향후 기능 추가 및 사용자 증가에 유연하게 대응할 수 있는 구조를 설계한다.
- **품질:** 모든 기능은 단위 테스트를 통해 안정성을 확보한다.

## 2. 시스템 아키텍처

### 2.1. 전체 아키텍처
- **Client (Frontend):** Next.js 기반의 싱글 페이지 애플리케이션(SPA)
- **Server (Backend):** Spring Boot 기반의 RESTful API 서버
- **Database:** Supabase (PostgreSQL)
- **Authentication:** Supabase Auth를 통한 JWT 기반 인증
- **AI Service:** Spring Boot 내 별도 모듈 또는 외부 LLM API(e.g., Gemini) 호출을 통해 AI 기능 수행


### 2.2. 백엔드 아키텍처: Layered Architecture
- **Controller Layer:**
  - HTTP 요청을 수신하고 응답을 반환.
  - Request DTO 유효성 검사.
  - Service Layer 호출.
  - **Swagger(Springdoc OpenAPI)**를 사용하여 API 문서를 자동 생성 및 제공.
- **Service Layer:**
  - 핵심 비즈니스 로직을 처리.
  - 트랜잭션 관리.
  - Repository Layer를 호출하여 데이터 작업을 수행.
- **Repository Layer:**
  - 데이터베이스 접근을 담당.
  - **Exposed** 라이브러리를 사용하여 Kotlin-native 방식으로 쿼리 작성 및 실행.
- **Domain Layer:**
  - 데이터베이스 테이블과 매핑되는 핵심 데이터 클래스(Entity) 정의.

### 2.3. 프론트엔드 아키텍처: Modular Architecture
- **`pages/`:** Next.js의 파일 기반 라우팅을 위한 페이지 컴포넌트.
- **`components/`:**
  - **`ui/`:** 원자적(Atomic) UI 컴포넌트 (Button, Input, Modal 등).
  - **`common/`:** 여러 페이지에서 공통으로 사용되는 복합 컴포넌트 (Header, Footer 등).
- **`features/`:** 특정 도메인/기능별로 관련된 컴포넌트, hook, 상태 관리 로직을 그룹화 (e.g., `features/roadmap`, `features/survey`).
- **`lib/`:** API 클라이언트, 유틸리티 함수 등 전역적으로 사용되는 모듈.
- **`hooks/`:** 공통으로 사용되는 Custom Hook.

## 3. 기술 스택

| 구분 | 기술 | 버전/사양 | 비고 |
|---|---|---|---|
| **Backend** | Kotlin | 1.9.x | JVM 17 |
| | Spring Boot | 3.2.x | |
| | Exposed | 0.45.x | ORM/SQL Builder |
| | Spring Security | | 인증/인가 |
| **Frontend** | Next.js | 14.x | |
| | React | 18.x | |
| | TypeScript | 5.x | |
| | Zustand | | 상태 관리 |
| **Database** | Supabase | | PostgreSQL 기반 BaaS |
| **API Docs** | Swagger (Springdoc) | 2.x | |
| **Testing** | JUnit 5, Mockito | | 백엔드 단위 테스트 |
| | Jest, RTL | | 프론트엔드 단위/통합 테스트 |
| **Design** | Figma Make | | UI/UX 프로토타이핑 |

## 4. 데이터베이스 스키마 (초안)

- **`users`**: 사용자 정보 (Supabase Auth와 연동)
- **`profiles`**: 사용자의 직무, 연차, 목표 등 프로필 정보
- **`skills`**: 시스템에 정의된 전체 기술 스택
- **`user_skills`**: 사용자가 보유한 기술 및 숙련도
- **`roadmaps`**: AI에 의해 생성된 로드맵 정보
- **`roadmap_nodes`**: 로드맵을 구성하는 개별 학습/프로젝트 노드
- **`node_dependencies`**: 노드 간의 선후관계 정의

## 6. 품질 및 보안 요구사항

### 6.1. 보안
- **SQL 인젝션 (SQL Injection):** Exposed 라이브러리는 기본적으로 파라미터화된 쿼리를 사용하여 SQL 인젝션을 방지합니다. 직접적인 Raw SQL 사용을 지양하고, 불가피할 경우 모든 사용자 입력을 이스케이프 처리해야 합니다.
- **XSS (Cross-Site Scripting):** Next.js/React는 기본적으로 JSX에 삽입되는 내용을 문자열로 처리하여 XSS를 방지합니다. `dangerouslySetInnerHTML`의 사용을 엄격히 금지합니다.
- **인증/인가 체크:** Spring Security를 사용하여 모든 API 엔드포인트에 대해 적절한 인증(Authentication) 및 인가(Authorization) 검증을 구현합니다. 특정 리소스에 대한 접근은 반드시 소유권을 확인하는 로직을 포함해야 합니다.

### 6.2. 안정성 및 성능
- **에러 처리 (예외 처리):** `@RestControllerAdvice`를 활용한 Global Exception Handler를 구현하여 예외를 중앙에서 관리합니다. 사용자에게는 일반적인 에러 메시지(e.g., 500 Internal Server Error)를, 서버에는 상세한 로그를 남겨야 합니다.
- **성능 분석:**
  - **시간 복잡도:** 복잡한 알고리즘(e.g., 로드맵 생성)에 대해서는 시간 복잡도를 고려하여 구현합니다.
  - **메모리 사용량:** 대용량 데이터 처리 시 메모리 사용량을 모니터링하고 최적화합니다.
  - **데이터베이스 쿼리 효율성:** Exposed 쿼리 실행 계획을 분석하고, 필요한 경우 인덱스를 추가하여 쿼리 성능을 최적화합니다. N+1 문제가 발생하지 않도록 주의합니다.
- **로깅 (Logging):**
  - SLF4J와 Logback을 사용하여 주요 이벤트 및 에러 로그를 기록합니다.
  - 요청/응답, 예외 발생, 주요 비즈니스 로직 실행 시점에 로그를 남겨 디버깅 및 모니터링에 활용합니다.

## 7. 개발 표준 및 규칙

- **코드 컨벤션:**
  - Backend: [Kotlin 공식 코딩 컨벤션](https://kotlinlang.org/docs/coding-conventions.html) 준수.
  - Frontend: Prettier를 통한 코드 포맷팅 강제.
- **Git 브랜치 전략:** `Git-flow` 또는 `Github-flow`를 기반으로 한 브랜치 전략 사용.
- **Commit 메시지:** [Conventional Commits](https://www.conventionalcommits.org/) 형식 준수.
- **테스트:** 백엔드의 모든 Service 로직에 대해 **단위 테스트 코드 작성**을 의무화한다.
- **코드 라인 수 제한:** 모든 소스코드 파일은 **500줄 이하**로 유지한다. 복잡한 로직은 함수 및 클래스 분리를 통해 해결한다.
- **API 문서화:** 모든 API Endpoinnt는 Swagger를 통해 명세가 명확히 드러나도록 작성한다.
