# Roadmap - Fullstack Study Plan

## Milestone: v1.0 - Core Knowledge (1 thang)

---

### TUAN 1: Nen tang JS/TS + React

#### Phase 1: JavaScript Core Fundamentals ⬜
**Goal**: Hieu sau cac khai niem core JS, giai thich duoc cho nguoi khac
**Requirements**: REQ-001
**Duration**: 2-3 ngay

**Topics**:
1. Execution Context, Call Stack, Hoisting
2. Scope chain, Closures (voi vi du thuc te)
3. `this` keyword, bind/call/apply
4. Prototype chain, Inheritance
5. Event Loop: Call stack → Microtask → Macrotask
6. Async patterns: Promise chain, async/await, error handling
7. ES6+ features: Destructuring, Spread, Optional chaining, Nullish coalescing

**Code examples tu du an**:
- SileTravel: async/await trong Server Actions, Promise patterns
- Path Learn: async service methods, error handling patterns
- PMS: async hooks, Promise patterns trong API calls

---

#### Phase 2: TypeScript Advanced ⬜
**Goal**: Su dung TypeScript nang cao, hieu generics va utility types
**Requirements**: REQ-002
**Duration**: 1-2 ngay

**Topics**:
1. Interface vs Type alias
2. Generics: function, class, constraints
3. Utility types: Partial, Required, Pick, Omit, Record, Exclude
4. Type Guards & Type Narrowing
5. Discriminated Unions
6. Mapped Types, Conditional Types
7. Module declaration (.d.ts)

**Code examples tu du an**:
- All 3 projects: DTO types, interface definitions, generic patterns

---

#### Phase 3: React Deep Dive ⬜
**Goal**: Master React hooks, rendering optimization, state management
**Requirements**: REQ-003
**Duration**: 2-3 ngay

**Topics**:
1. useState, useEffect deep dive (dependency array, cleanup)
2. useCallback, useMemo - khi nao can, khi nao khong
3. useRef - DOM manipulation va persist values
4. Custom hooks patterns
5. Re-rendering: Virtual DOM, reconciliation, khi nao re-render
6. React.memo, optimization techniques
7. Zustand: store creation, selectors, middleware
8. TanStack Query: useQuery, useMutation, cache, stale time
9. Error Boundaries

**Code examples tu du an**:
- Path Learn: authStore.ts, themeStore.ts (Zustand), custom hooks (useLesson, useQuiz...)
- PMS: auth.store.ts, workspace.store.ts, useLogin, useCreateWorkspace...
- PMS: KanbanBoard.tsx (complex component patterns)

---

### TUAN 2: Next.js + NestJS + API Design

#### Phase 4: Next.js Patterns ⬜
**Goal**: Hieu App Router, Server/Client Components, Server Actions
**Requirements**: REQ-004
**Duration**: 1-2 ngay

**Topics**:
1. App Router structure: route groups, layouts, loading, error
2. Server Components vs Client Components
3. Server Actions (form handling without API routes)
4. Middleware (auth, redirect)
5. Dynamic routes, catch-all routes
6. Data fetching strategies
7. Caching & Revalidation

**Code examples tu du an**:
- SileTravel: Full Next.js 15 app voi (auth)/login, (app)/dashboard, Server Actions, Middleware

---

#### Phase 5: NestJS & Backend Architecture ⬜
**Goal**: Hieu module system, DI, guards, pipes, interceptors
**Requirements**: REQ-005
**Duration**: 2-3 ngay

**Topics**:
1. Module system & Dependency Injection
2. Controllers: routing, params, body, query
3. Services & Providers
4. Custom Decorators (@CurrentUser, @Roles)
5. Guards (JwtAuthGuard, RolesGuard)
6. Pipes (ValidationPipe, class-validator)
7. Interceptors (TransformInterceptor)
8. Exception Filters (HttpExceptionFilter)
9. Middleware

**Code examples tu du an**:
- Path Learn: auth.module.ts, guards/, decorators/, dto/, interceptors/, filters/
- PMS: guards/, decorators/, controllers

---

#### Phase 6: REST API Design ⬜
**Goal**: Thiet ke API chuan, hieu HTTP methods, status codes, best practices
**Requirements**: REQ-006
**Duration**: 1 ngay

**Topics**:
1. HTTP methods: GET, POST, PUT, PATCH, DELETE
2. Status codes: 200, 201, 400, 401, 403, 404, 500
3. RESTful URL conventions
4. Request/Response patterns, DTOs
5. Pagination patterns
6. Error response format
7. Rate limiting (@nestjs/throttler)

**Code examples tu du an**:
- Path Learn: auth.controller.ts, subscriptions.controller.ts
- PMS: tasks.controller.ts, projects.controller.ts, workspaces.controller.ts

---

### TUAN 3: Database + Auth + Realtime

#### Phase 7: Database Mastery ⬜
**Goal**: Hieu SQL, Prisma ORM, data modeling tu con so 0
**Requirements**: REQ-007
**Duration**: 2-3 ngay

**Topics**:
1. SQL basics: SELECT, WHERE, ORDER BY, LIMIT
2. JOINs: INNER, LEFT, RIGHT, FULL
3. GROUP BY, HAVING, Aggregate functions
4. Subqueries, CTEs
5. Data modeling: 1-1, 1-N, N-N
6. PostgreSQL: JSONB, arrays, enums
7. Indexes: B-tree, GIN, khi nao dung
8. Prisma: schema, models, relations, migrations
9. Prisma Client: findMany, create, update, include, select
10. Transactions voi Prisma

**Code examples tu du an**:
- SileTravel: prisma/schema.prisma
- PMS: apps/api/prisma/schema.prisma
- Path Learn: backend/prisma/schema.prisma

---

#### Phase 8: Authentication & Security ⬜
**Goal**: Hieu JWT flow, OAuth 2.0, RBAC, bao mat API
**Requirements**: REQ-008
**Duration**: 2 ngay

**Topics**:
1. JWT structure: header.payload.signature
2. Access Token vs Refresh Token flow
3. Token storage (httpOnly cookies vs localStorage)
4. OAuth 2.0: Authorization Code flow (Google, GitHub)
5. Password hashing: bcrypt, salt rounds
6. NestJS Passport strategies (jwt, google, github)
7. RBAC: Roles decorator + Guard
8. Security headers: Helmet, CORS config

**Code examples tu du an**:
- Path Learn: auth.service.ts, jwt.strategy.ts, google.strategy.ts, github.strategy.ts, roles.guard.ts
- PMS: auth.service.ts, jwt.strategy.ts, google.strategy.ts
- SileTravel: NextAuth config, middleware.ts

---

#### Phase 9: Socket.io & Payment ⬜
**Goal**: Hieu WebSocket, realtime notifications, payment integration
**Requirements**: REQ-010, REQ-011
**Duration**: 1-2 ngay

**Topics**:
1. WebSocket protocol vs HTTP
2. Socket.io: connect, events, rooms
3. NestJS Gateway (@WebSocketGateway)
4. Real-time notifications pattern
5. MoMo payment flow: create → redirect → callback → webhook
6. VNPay payment flow
7. Webhook handling & verification

**Code examples tu du an**:
- PMS: notifications.gateway.ts
- Path Learn: momo.service.ts, vnpay.service.ts

---

### TUAN 4: DevOps + Review

#### Phase 10: DevOps & Deployment ⬜
**Goal**: Hieu Docker, Nginx, CI/CD, deploy len VPS
**Requirements**: REQ-009
**Duration**: 2-3 ngay

**Topics**:
1. Docker basics: images, containers, volumes
2. Dockerfile: FROM, COPY, RUN, CMD, multi-stage builds
3. docker-compose: services, networks, depends_on
4. Nginx: server blocks, reverse proxy, SSL
5. CI/CD: GitHub Actions workflow
6. Environment variables: .env management
7. PM2: process management, cluster mode
8. Deploy flow: build → push → pull → restart

**Code examples tu du an**:
- Path Learn: Dockerfile (backend + frontend), docker-compose.yml, docker-compose.prod.yml
- SileTravel: docker-compose.yml
- PMS: docker-compose.yml

---

#### Phase 11: File Upload & Cloud Services ⬜
**Goal**: Hieu Cloudinary, file upload patterns
**Requirements**: REQ-012
**Duration**: 0.5 ngay

**Topics**:
1. Multer file upload middleware
2. Cloudinary: upload, transform, delete
3. Image optimization strategies

**Code examples tu du an**:
- SileTravel: src/app/api/uploads/route.ts
- PMS: apps/api/src/modules/files/

---

#### Phase 12: Interview Prep & Tong on ⬜
**Goal**: On tong, review cac cau hoi thuong gap
**Requirements**: REQ-013
**Duration**: 1-2 ngay

**Topics**:
1. Top 20 JavaScript interview questions
2. Top 15 React interview questions
3. Top 10 NestJS/Backend questions
4. Top 10 Database questions
5. System design basics (load balancing, caching, database scaling)
6. Mo ta du an: STAR method
7. Behavioral questions

---

## Summary

| Tuan | Phases | Focus |
|---|---|---|
| 1 | 1-3 | JS/TS Core + React |
| 2 | 4-6 | Next.js + NestJS + API |
| 3 | 7-9 | Database + Auth + Realtime/Payment |
| 4 | 10-12 | DevOps + Cloud + Interview Prep |
