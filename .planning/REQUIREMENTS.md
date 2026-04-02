# Requirements - Fullstack Study Plan

## MUST HAVE (v1)

### REQ-001: JavaScript Core Fundamentals
- Hieu sau: Closures, Hoisting, Scope chain, Execution context
- Event Loop: Call stack, Task queue, Microtask queue
- Prototype & Inheritance
- `this` keyword, bind/call/apply
- ES6+: Destructuring, Spread, Rest, Optional chaining
- Async patterns: Callbacks, Promises, async/await, Promise.all/race/allSettled
- Error handling patterns
- **Code examples**: Tu 3 du an

### REQ-002: TypeScript Advanced
- Basic types, Interfaces vs Types
- Generics (function, class, constraints)
- Utility types: Partial, Required, Pick, Omit, Record
- Type Guards va Narrowing
- Discriminated Unions
- Mapped Types, Conditional Types
- Declaration files (.d.ts)
- **Code examples**: Tu 3 du an

### REQ-003: React Deep Dive
- Component lifecycle (class vs function)
- Hooks: useState, useEffect, useCallback, useMemo, useRef, useReducer
- Custom hooks patterns
- Re-rendering: Khi nao React re-render, cach optimize
- React.memo, useMemo, useCallback khi nao dung
- State management: Zustand, Context API
- TanStack Query: useQuery, useMutation, cache invalidation
- Forms: controlled vs uncontrolled
- Error boundaries
- **Code examples**: Zustand stores, custom hooks tu Path Learn va PMS

### REQ-004: Next.js Patterns
- App Router vs Pages Router
- Server Components vs Client Components
- Server Actions
- Middleware
- Route groups, Dynamic routes, Parallel routes
- Data fetching patterns (SSR, SSG, ISR)
- Image optimization, Font optimization
- **Code examples**: Tu SileTravel (Next.js 15)

### REQ-005: NestJS & Backend Architecture
- Module system, Dependency Injection
- Controllers, Services, Providers
- Decorators (custom decorators)
- Guards, Pipes, Interceptors, Filters
- Middleware
- DTOs + class-validator
- Exception handling
- **Code examples**: Tu Path Learn va PMS

### REQ-006: REST API Design
- HTTP methods, status codes
- RESTful conventions
- Request/Response patterns
- Pagination, Filtering, Sorting
- API versioning
- Rate limiting
- **Code examples**: Tu 3 du an

### REQ-007: Database Fundamentals
- SQL basics: SELECT, JOIN, GROUP BY, subqueries
- PostgreSQL specific: JSONB, arrays, indexes
- Data modeling: 1-1, 1-N, N-N relationships
- Prisma ORM: schema design, migrations, queries, relations
- MongoDB vs PostgreSQL: khi nao dung gi
- Query optimization, indexing strategies
- Transactions
- **Code examples**: Prisma schemas tu 3 du an

### REQ-008: Authentication & Security
- JWT: structure, signing, refresh tokens, token rotation
- OAuth 2.0 flow (Google, GitHub)
- Session vs Token based auth
- Password hashing (bcrypt)
- CORS, Helmet, CSRF
- Role-based access control (RBAC)
- **Code examples**: Auth modules tu Path Learn va PMS, NextAuth tu SileTravel

### REQ-009: DevOps Essentials
- Docker: Dockerfile, docker-compose, volumes, networks
- Nginx: reverse proxy, SSL, load balancing
- CI/CD: GitHub Actions basics
- Environment variables management
- PM2 process manager
- Basic deployment to VPS (DigitalOcean/Cloudflare)
- **Code examples**: Docker configs tu Path Learn

## SHOULD HAVE (v1.1)

### REQ-010: Socket.io & Realtime
- WebSocket vs HTTP polling
- Socket.io: events, rooms, namespaces
- NestJS Gateway for WebSocket
- Real-time notification patterns
- **Code examples**: notifications.gateway.ts tu PMS

### REQ-011: Payment Integration
- MoMo payment flow
- VNPay payment flow
- Webhook handling
- Payment status management
- **Code examples**: momo.service.ts, vnpay.service.ts tu Path Learn

### REQ-012: File Upload & Cloud Services
- Cloudinary integration
- Multer file upload
- Image optimization
- **Code examples**: Tu SileTravel va PMS

## NICE TO HAVE (v2)

### REQ-013: Interview Prep
- Common Fullstack interview questions
- System design basics
- Behavioral questions
- Code challenges patterns
