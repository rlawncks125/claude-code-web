# Elysia Demo App - Production Example

**Repository**: [jellydn/elysia-demo-app](https://github.com/jellydn/elysia-demo-app)

**Stack**: Elysia + Bun + Svelte + Docker + Fly.io

## 프로젝트 구조

```
├── server/          # Backend - Elysia API
├── web/             # Frontend - Svelte
├── public/          # 정적 파일
├── .github/         # CI/CD workflows
└── 설정 파일들
```

**언어 분포**: TypeScript (51.7%), CSS (17.0%), Svelte (16.6%)

## 핵심 패턴

### 1. Method Chaining으로 타입 추론

```typescript
const app = new Elysia()
  .state("build", 1)
  .get("/", ({ store: { build } }) => build)
  .listen(3000);
```

**Why?** 각 메서드가 새로운 타입 참조를 반환하여 동적 타입 시스템 유지

### 2. Eden Plugin - End-to-End Type Safety

**서버 타입 정의**:
```typescript
// server/index.ts
const app = new Elysia()
  .get('/user/:id', ({ params: { id } }) => ({
    id,
    name: 'User'
  }))

export type App = typeof app
```

**클라이언트 타입 안전 사용**:
```typescript
// web/src/client.ts
import type { App } from '../../server'
import { edenTreaty } from '@elysiajs/eden'

const client = edenTreaty<App>('http://localhost:8080')

// 타입 안전한 API 호출
const { data } = await client.user({ id: '123' }).get()
// data는 자동으로 { id: string, name: string } 타입
```

**장점**:
- 타입 불일치를 개발 단계에서 조기 발견
- 런타임 에러 감소
- IDE 자동완성 지원
- 리팩토링 안전성

### 3. Swagger 자동 문서화

```typescript
const app = new Elysia()
  .use(swagger())
  .get('/users', () => [...])
  .post('/users', ({ body }) => body)

// 자동으로 /swagger 엔드포인트 생성
```

**접근**: `elysia-demo-app.fly.dev/swagger`

### 4. State Management

```typescript
const app = new Elysia()
  .state('version', '1.0.0')
  .state('db', createDbConnection())
  .get('/info', ({ store }) => ({
    version: store.version
  }))
```

**Use Cases**:
- 전역 설정
- DB 연결 공유
- 캐시 관리

## 타입 안정성 전략

### 컴파일 타임 검증

```typescript
// ❌ 컴파일 에러 - 타입 불일치
const result = await client.user({ id: 123 }).get()  // id는 string이어야 함

// ✅ 올바른 사용
const result = await client.user({ id: '123' }).get()
```

### 자동 타입 동기화

- 서버 스키마 변경 → 클라이언트 타입 자동 업데이트
- 수동 타입 정의 불필요
- 프론트엔드-백엔드 타입 일관성 보장

## 배포 전략

### Docker + Fly.io

- 컨테이너화된 배포
- 자동 스케일링
- 글로벌 엣지 배포

### CI/CD

```yaml
# .github/workflows/deploy.yml
- name: Type Check
  run: bun run typecheck

- name: Build
  run: bun run build

- name: Deploy
  run: flyctl deploy
```

## 권장 사용 사례

- **Full-stack TypeScript 프로젝트**: Eden으로 완벽한 타입 동기화
- **빠른 프로토타입**: Bun의 빠른 빌드 + HMR
- **타입 안정성 중시**: 컴파일 타임 검증으로 버그 감소
- **글로벌 서비스**: Fly.io 엣지 배포

## 장점

✅ End-to-end 타입 안정성
✅ 빠른 개발 속도 (Bun)
✅ 자동 API 문서화
✅ 프로덕션 배포 설정 포함

## 단점

⚠️ Eden은 Elysia 전용 (다른 클라이언트 지원 제한)
⚠️ Svelte 특정 (React 사용자는 수정 필요)

## 핵심 배운 점

1. **타입 체인 유지**: 메서드 체이닝으로 타입 컨텍스트 보존
2. **타입 추론 활용**: 명시적 타입 대신 추론 최대 활용
3. **클라이언트-서버 일체화**: Eden으로 타입 동기화 자동화
4. **문서화 자동화**: Swagger 플러그인으로 수동 작업 제거
