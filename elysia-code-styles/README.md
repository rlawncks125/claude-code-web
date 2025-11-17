# Elysia.js 코드 스타일 컬렉션

GitHub에서 수집한 Elysia.js 프로젝트들의 코드 스타일과 베스트 프랙티스를 정리한 문서입니다.

## 📚 수집된 프로젝트 목록

1. **[elysia-demo-app](./01-elysia-demo-app.md)** - jellydn/elysia-demo-app
   - Real-world production example
   - Bun, Docker, Fly.io 배포
   - Eden 타입 안정성 패턴

2. **[clean-architecture](./02-clean-architecture.md)** - lukas-andre/bun-elysia-clean-architecture-example
   - Clean Architecture 패턴
   - 레이어 분리 (Domain, Application, Infrastructure)
   - Postgres.js 통합

3. **[realworld-drizzle](./03-realworld-drizzle.md)** - remuspoienar/bun-elysia-drizzle-sqlite
   - RealWorld spec 구현
   - CRUD 패턴
   - Drizzle ORM + bun:sqlite
   - 인증 및 미들웨어 패턴

4. **[elysia-kickstart](./04-elysia-kickstart.md)** - syhner/elysia-kickstart
   - Full-featured boilerplate
   - Auth.js + Drizzle 통합
   - HTMX 서버 중심 UI
   - Docker 배포 설정

5. **[routing-controllers](./05-routing-controllers.md)** - OthmanAmoudi/Elysia-routing-controllers
   - NestJS 스타일 routing controllers
   - 데코레이터 패턴
   - 의존성 주입
   - Turso SQLite

## 🎯 주요 패턴 비교

### 프로젝트 구조 접근법

- **Monorepo**: elysia-demo-app (server/ + web/)
- **Clean Architecture**: clean-architecture (domain/application/infrastructure)
- **Feature-based**: realworld-drizzle (features별 모듈화)
- **Controller-based**: routing-controllers (컨트롤러 클래스 패턴)

### 데이터베이스 통합

- **Drizzle ORM**: realworld-drizzle, elysia-kickstart
- **Postgres.js**: clean-architecture
- **bun:sqlite**: realworld-drizzle
- **Turso**: routing-controllers

### 인증 패턴

- **Auth.js**: elysia-kickstart
- **JWT + Middleware**: realworld-drizzle
- **Plugin-based**: 대부분 프로젝트

### 타입 안정성

- **Eden Plugin**: elysia-demo-app (클라이언트-서버 타입 동기화)
- **Zod Validation**: clean-architecture, realworld-drizzle
- **Schema Inference**: Drizzle 사용 프로젝트들

## 🚀 공통 베스트 프랙티스

### 1. Method Chaining
```typescript
const app = new Elysia()
  .state("build", 1)
  .get("/", ({ store: { build } }) => build)
  .listen(3000);
```

### 2. Plugin System
```typescript
// 기능을 플러그인으로 캡슐화
const authPlugin = new Elysia()
  .derive(async ({ headers }) => {
    // auth logic
    return { user }
  })

app.use(authPlugin)
```

### 3. Type-Safe Schemas
```typescript
// Drizzle 스키마에서 타입 추론
import { InferModel } from 'drizzle-orm'
type User = InferModel<typeof users>

// 또는 Zod 스키마
const UserSchema = z.object({
  name: z.string(),
  email: z.string().email()
})
```

### 4. Error Handling
```typescript
app.onError(({ code, error }) => {
  if (code === 'NOT_FOUND')
    return new Response('Not Found', { status: 404 })

  return new Response(error.message, { status: 500 })
})
```

## 📖 학습 순서 추천

1. **초보자**: elysia-demo-app → 기본 구조와 타입 안정성 이해
2. **중급자**: realworld-drizzle → CRUD와 인증 패턴 학습
3. **아키텍처**: clean-architecture → 확장 가능한 구조 설계
4. **풀스택**: elysia-kickstart → 프로덕션 배포 설정
5. **고급 패턴**: routing-controllers → 대안적 아키텍처 탐색

## 🔗 추가 리소스

- [Awesome Elysia](https://github.com/elysiajs/awesome-elysia) - 공식 큐레이션 목록
- [Elysia Documentation](https://elysiajs.com) - 공식 문서
- [Elysia by Example](https://dtinth.github.io/elysia-by-example) - 실전 예제
