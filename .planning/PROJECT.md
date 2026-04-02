# Fullstack Study Plan - Leminho

## Vision
On tap va nang cao toan bo kien thuc Fullstack Developer trong CV, chuan bi phong van va lam du an tot hon. Hoc tu co ban den nang cao, ket hop code vi du tu 3 du an thuc te.

## Target
- **Vi tri**: Fullstack Developer (Junior -> Mid level)
- **Timeline**: 1 thang (4 tuan)
- **Muc tieu**: Phong van (VN + nuoc ngoai) + Nang cao ky nang
- **Thoi gian hoc**: Full-time (5-8h/ngay)
- **Toc do giai thich**: Nhanh, tap trung code vi du. Cai da biet thi luot, cai chua biet thi ky

## 3 Du an tham chieu
1. **SileTravel** (`/home/minhnhut_dev/projects/siletravel`) - Next.js 15, Prisma, NextAuth v5, Cloudinary, Server Actions
2. **Progress Management System** (`/home/minhnhut_dev/projects/PROGRESS_MANAGEMENT_SYSTEM`) - NestJS + React monorepo, Socket.io, Zustand, TanStack Query
3. **Path Learn** (`/home/minhnhut_dev/projects/path-learn`) - NestJS + React, JWT/OAuth, MoMo/VNPay, Docker, Prisma

## Teaching Style
- Day nhu Senior chi cho Intern
- Giai thich nhanh, tap trung code cu the
- Dung code tu 3 du an thuc te minh hoa
- Hoc tung phan, bao "tiep" de sang phan ke
- Moi phan co: concept ngan → code vi du → cau hoi phong van → tong ket

## Code Examples Map (file paths tu 3 du an)

### SileTravel (Next.js 15)
- Auth: src/app/api/auth/[...nextauth]/route.ts
- Server Actions: src/app/(app)/review/[id]/actions.ts, src/app/(auth)/login/actions.ts
- Middleware: middleware.ts
- Prisma: prisma/schema.prisma
- Upload: src/app/api/uploads/route.ts
- App Router patterns: src/app/(app)/layout.tsx, src/app/(auth)/layout.tsx
- Components: src/app/(app)/history/_components/*, src/app/(app)/admin/*

### Progress Management System (NestJS + React)
- Auth: apps/api/src/modules/auth/ (service, controller, strategies, guards, DTOs)
- Guards: apps/api/src/common/guards/ (jwt-auth, workspace-role, project-role)
- Decorators: apps/api/src/common/decorators/ (current-user, workspace-roles)
- Socket.io: apps/api/src/modules/notifications/notifications.gateway.ts
- Tasks CRUD: apps/api/src/modules/tasks/ (controller, service, DTOs)
- Prisma: apps/api/prisma/schema.prisma
- Zustand stores: apps/web/src/stores/ (auth, theme, workspace)
- Custom hooks: apps/web/src/hooks/ (useLogin, useCreateWorkspace, useCurrentUser...)
- Kanban: apps/web/src/features/kanban/ (KanbanBoard, KanbanColumn, TaskCard)
- Docker: docker-compose.yml

### Path Learn (NestJS + React)
- Auth full: backend/src/modules/auth/ (guards, strategies, decorators, DTOs)
  - JWT: guards/jwt-auth.guard.ts, strategies/jwt.strategy.ts
  - Google: strategies/google.strategy.ts, guards/google-auth.guard.ts
  - GitHub: strategies/github.strategy.ts, guards/github-auth.guard.ts
  - Roles: guards/roles.guard.ts, decorators/roles.decorator.ts
- Interceptors: backend/src/common/interceptors/transform.interceptor.ts
- Filters: backend/src/common/filters/http-exception.filter.ts
- Custom Decorators: backend/src/common/decorators/current-user.decorator.ts
- Payment: backend/src/modules/subscriptions/payments/ (momo.service.ts, vnpay.service.ts)
- Prisma: backend/prisma/schema.prisma
- Zustand: frontend/src/stores/ (authStore, themeStore)
- Custom hooks: frontend/src/hooks/ (useLesson, useQuiz, useDashboard, useEnroll...)
- TanStack Query: frontend/src/lib/query/ (queryClient, queryKeys)
- Docker: Dockerfile (backend + frontend), docker-compose.yml, docker-compose.prod.yml

---

## Chi Tiet Danh Gia Trinh Do (Assessment Results)

### DANH GIA NGAY 2026-04-02 (11 luot, ~40 cau hoi)

### JavaScript Core
| Topic | Level | Chi tiet |
|---|---|---|
| var/let/const hoisting | ✅ BIET | Tra loi dung: var=undefined, let/const=TDZ |
| Closure | ⚠️ HIEU CONCEPT, CHUA SAU | Biet dinh nghia nhung tra loi sai cau closure giu reference (tra loi 0,0,0 thay vi 0,1,2) |
| Event Loop co ban | ✅ BIET | Biet setTimeout bi day vao task queue |
| Microtask vs Macrotask | ✅ BIET | Biet Promise.then chay truoc setTimeout |
| `this` + arrow function | ✅ BIET | Biet arrow function khong co this rieng |
| Promise.all/race/allSettled | ✅ BIET | Biet Promise.all cho parallel |
| Error handling async/await | ✅ BIET | Biet try/catch |
| Prototype chain | ❓ CHUA HOI | Can test them |
| bind/call/apply | ❓ CHUA HOI | Can test them |
| Destructuring/Spread | ❓ CHUA HOI | Kha nang biet co ban |

### TypeScript
| Topic | Level | Chi tiet |
|---|---|---|
| Interface vs Type | ✅ BIET | Biet su khac biet co ban |
| Generics | ✅ HIEU CONCEPT | Giai thich dung: type parameter, type-safe |
| Utility types | 🟡 BIET MOT PHAN | Biet Pick, Omit. Chua biet Partial, Required, Record, Exclude |
| Type Guard / Narrowing | ⚠️ THAY ROI CHUA HIEU | Can hoc ky |
| Discriminated Unions | ❓ CHUA HOI | Kha nang chua biet |
| Mapped/Conditional types | ❓ CHUA HOI | Kha nang chua biet |

### React
| Topic | Level | Chi tiet |
|---|---|---|
| Re-render triggers | ✅ BIET | state/props/parent re-render |
| React.memo | ✅ BIET | Ngan re-render khi props khong doi |
| useEffect deps | 🟡 BIET CHUA DAY DU | Biet dependency thay doi thi chay lai, chua noi ro [] vs khong [] |
| useCallback | ✅ BIET | Cache function reference |
| useMemo | ❓ CHUA HOI | Kha nang biet co ban |
| Zustand | ⚠️ COPY CHUA HIEU | Copy tu tutorial, chua hieu cach hoat dong va selector |
| TanStack Query | ✅ BIET KHA TOT | Biet useQuery, useMutation, invalidateQueries |
| Custom hooks | 🟡 BIET CONCEPT CHUA VIET | Biet khai niem nhung chua tu viet tu dau |
| Error Boundary | ⚠️ NGHE TEN CHUA DUNG | Can hoc |
| useRef | ❓ CHUA HOI | Can test them |

### Next.js
| Topic | Level | Chi tiet |
|---|---|---|
| Server vs Client Component | ❌ KHONG PHAN BIET DUOC | Can hoc tu dau |
| Server Actions | ❌ CHUA DUNG | Can hoc tu dau |
| App Router | ❓ CHUA HOI KY | Du an SileTravel dung nhung chua ro hieu bao nhieu |
| Middleware | ❓ CHUA HOI | Can test |

### NestJS Backend
| Topic | Level | Chi tiet |
|---|---|---|
| Dependency Injection | ✅ BIET | Tu dong inject qua constructor |
| Guard | ⚠️ DUNG ROI CHUA HIEU | Dung JwtAuthGuard nhung khong hieu co che |
| Pipe | ⚠️ DUNG ROI CHUA HIEU | Dung ValidationPipe nhung khong biet co che |
| Request lifecycle | ❌ KHONG RO | Khong biet thu tu: Middleware→Guard→Interceptor→Pipe→Handler |
| Interceptor | ❓ CHUA HOI | Kha nang chua hieu |
| Filter | ❓ CHUA HOI | Kha nang chua hieu |
| Custom Decorators | ❓ CHUA HOI | Co trong du an nhung chua ro hieu khong |

### REST API Design
| Topic | Level | Chi tiet |
|---|---|---|
| URL naming | ⚠️ COPY CHUA TU THIET KE | Chua tu thiet ke RESTful URL |
| HTTP methods | ❓ CHUA HOI KY | Kha nang biet GET/POST, chua ro PUT vs PATCH |
| Status codes | ❓ CHUA HOI KY | Kha nang chi biet 200, 404, 500 |

### Database
| Topic | Level | Chi tiet |
|---|---|---|
| SQL basics (SELECT, WHERE) | 🟡 HIEU CHUA VIET | Hieu khai niem nhung chua tu viet raw SQL |
| JOIN | ❌ KHONG BIET | Khong biet INNER vs LEFT JOIN |
| Prisma ORM | ⚠️ CHI BIET GENERATE | Chua tu design schema |
| Relations (1-1, 1-N, N-N) | 🟡 HIEU KN LUNG TUNG KHI LAM | Hieu khai niem nhung lung tung khi tao trong Prisma |
| Indexing | ❓ CHUA HOI | Kha nang chua biet |
| Transactions | ❓ CHUA HOI | Kha nang chua biet |

### Authentication & Security
| Topic | Level | Chi tiet |
|---|---|---|
| JWT structure | ✅ BIET | Header.Payload.Signature |
| Refresh token flow | ✅ BIET | Refresh doi access token moi |
| OAuth flow | 🟡 CHI BIET FRONTEND | Biet click Google login, khong ro backend xu ly gi |
| CORS | ❌ KHONG BIET | Chua biet |
| XSS | 🟡 BIET | Biet khai niem |
| CSRF | ❌ KHONG BIET | Chua biet |
| bcrypt / hashing | ❓ CHUA HOI | Kha nang biet co ban |
| RBAC | ❓ CHUA HOI | Co trong du an nhung chua ro hieu khong |

### DevOps
| Topic | Level | Chi tiet |
|---|---|---|
| Docker | ⚠️ COPY PASTE | Copy paste Dockerfile, khong hieu tung dong |
| Nginx | 🟡 BIET TEN CHUA CAU HINH | Biet la web server, chua cau hinh bao gio |
| CI/CD | 🟡 BIET KN CHUA VIET | Biet khai niem, chua viet GitHub Actions |
| Deploy | ✅ TU DEPLOY DUOC | Da tu deploy len VPS |
| PM2 | ❓ CHUA HOI | Can test |

### Socket.io
| Topic | Level | Chi tiet |
|---|---|---|
| WebSocket vs HTTP | 🟡 BIET LA REALTIME | Biet la realtime nhung khong ro khac HTTP cho nao |
| Socket.io events/rooms | ❓ CHUA HOI | Kha nang chua biet |

### Git
| Topic | Level | Chi tiet |
|---|---|---|
| Git workflow | 🟡 CO BAN | Branch + merge co ban. Chua dung rebase, cherry-pick |

---

## Tong Ket Assessment

### MANH (da biet, can on nhanh):
- JS hoisting, event loop, microtask/macrotask, this
- TypeScript interface vs type, generics concept
- React re-render, memo, useCallback, TanStack Query
- JWT structure, refresh token flow
- Deploy len VPS

### CAN HOC KY (biet nhung chua sau):
- Closure (hieu concept, sai cau reference)
- Zustand (copy chua hieu)
- Custom hooks (biet concept chua viet)
- NestJS Guard/Pipe (dung roi chua hieu co che)
- OAuth backend flow
- TypeScript utility types, type guard

### CAN HOC TU DAU (khong biet hoac rat yeu):
- Next.js Server/Client Components, Server Actions
- NestJS request lifecycle
- Database: SQL, JOIN, Prisma schema design
- CORS, CSRF
- Docker (hieu), Nginx, CI/CD
- Socket.io / WebSocket
- REST API design tu dau
