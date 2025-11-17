# Clean Architecture with Elysia

**Repository**: [lukas-andre/bun-elysia-clean-architecture-example](https://github.com/lukas-andre/bun-elysia-clean-architecture-example)

**Stack**: Elysia + Bun + Postgres.js + Zod

## 아키텍처 개요

> "Elysia doesn't provide a scalable structure out of the box"

이 프로젝트는 의도적인 폴더 구조화로 Clean Architecture를 구현합니다.

## 3-Layer 아키텍처

### Layer 1: Domain (도메인 계층)

**역할**: 핵심 비즈니스 엔티티와 타입

```typescript
// src/domain/user/user.entity.ts
export interface User {
  id: string
  email: string
  name: string
}

export interface UserRepository {
  findById(id: string): Promise<User | null>
  create(user: Omit<User, 'id'>): Promise<User>
}
```

**특징**:
- 프레임워크 독립적
- 외부 의존성 없음
- 순수한 비즈니스 로직

### Layer 2: Application (애플리케이션 계층)

**역할**: Use Cases와 비즈니스 로직 오케스트레이션

```typescript
// src/application/user/create-user.usecase.ts
export class CreateUserUseCase {
  constructor(private userRepo: UserRepository) {}

  async execute(input: CreateUserInput): Promise<User> {
    // 비즈니스 규칙 검증
    if (await this.userRepo.findByEmail(input.email)) {
      throw new Error('Email already exists')
    }

    // 도메인 로직 실행
    return this.userRepo.create(input)
  }
}
```

**특징**:
- 도메인 계층만 의존
- 인프라 구현체 몰라도 됨
- 테스트 용이 (Mock 주입 가능)

### Layer 3: Infrastructure (인프라 계층)

**역할**: 외부 인터페이스 (Controllers, Repositories)

```typescript
// src/infrastructure/db/user.repository.ts
import { sql } from 'postgres'

export class PostgresUserRepository implements UserRepository {
  constructor(private db: typeof sql) {}

  async findById(id: string): Promise<User | null> {
    const [user] = await this.db`
      SELECT * FROM users WHERE id = ${id}
    `
    return user || null
  }

  async create(user: Omit<User, 'id'>): Promise<User> {
    const [created] = await this.db`
      INSERT INTO users ${this.db(user)}
      RETURNING *
    `
    return created
  }
}
```

**특징**:
- 실제 DB, HTTP 등 구체적 구현
- 도메인 인터페이스 구현
- 교체 가능 (Postgres → SQLite)

## 모듈 구조

```
src/
├── domain/
│   ├── auth/
│   │   ├── auth.types.ts
│   │   └── auth.entity.ts
│   ├── notes/
│   │   └── note.entity.ts
│   ├── users/
│   │   └── user.entity.ts
│   └── shared/
│       └── result.ts
│
├── application/
│   ├── auth/
│   │   ├── login.usecase.ts
│   │   └── register.usecase.ts
│   ├── notes/
│   │   ├── create-note.usecase.ts
│   │   └── list-notes.usecase.ts
│   └── users/
│       └── get-user.usecase.ts
│
└── infrastructure/
    ├── db/
    │   ├── postgres.connection.ts
    │   ├── user.repository.ts
    │   └── note.repository.ts
    ├── http/
    │   ├── controllers/
    │   │   ├── auth.controller.ts
    │   │   ├── notes.controller.ts
    │   │   └── users.controller.ts
    │   └── middlewares/
    │       └── auth.middleware.ts
    └── config/
        └── env.ts
```

**수직 슬라이싱 (Vertical Slicing)**:
- 각 기능(auth, notes, users)이 3개 레이어 모두 포함
- 기능별 응집도 향상
- 독립적 개발 가능

## Elysia Plugin System 활용

### Controller를 Plugin으로 구현

```typescript
// src/infrastructure/http/controllers/notes.controller.ts
import { Elysia, t } from 'elysia'

export const notesController = (
  createNoteUseCase: CreateNoteUseCase,
  listNotesUseCase: ListNotesUseCase
) =>
  new Elysia({ prefix: '/notes' })
    .post('/', async ({ body, user }) => {
      return createNoteUseCase.execute({ ...body, userId: user.id })
    }, {
      body: t.Object({
        title: t.String(),
        content: t.String()
      })
    })
    .get('/', async ({ user }) => {
      return listNotesUseCase.execute({ userId: user.id })
    })
```

### 메인 앱에서 조립

```typescript
// src/index.ts
import { Elysia } from 'elysia'

// 인프라 초기화
const db = createDbConnection()
const userRepo = new PostgresUserRepository(db)
const noteRepo = new PostgresNoteRepository(db)

// Use Cases 생성
const createNote = new CreateNoteUseCase(noteRepo)
const listNotes = new ListNotesUseCase(noteRepo)

// 앱 구성
const app = new Elysia()
  .use(authController(/* ... */))
  .use(notesController(createNote, listNotes))
  .use(usersController(/* ... */))
  .listen(3000)
```

## 의존성 관리

### Zod로 환경 변수 검증

```typescript
// src/infrastructure/config/env.ts
import { z } from 'zod'

const envSchema = z.object({
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  PORT: z.coerce.number().default(3000)
})

export const env = envSchema.parse(process.env)
```

**장점**:
- 런타임 검증
- 타입 안전성
- 명확한 필수 변수 정의

### 수동 의존성 주입

```typescript
// 명시적 의존성 전달
const useCase = new CreateNoteUseCase(
  noteRepository,  // 구체적 구현 주입
  eventBus         // 다른 의존성
)
```

**vs Container-based DI**:
- ❌ 자동 주입 없음
- ✅ 명시적이고 추적 가능
- ✅ 복잡한 DI 컨테이너 불필요

## 테스트 전략

### Use Case 테스트 (Unit)

```typescript
// tests/application/create-note.test.ts
import { test, expect } from 'bun:test'

class MockNoteRepository implements NoteRepository {
  private notes: Note[] = []

  async create(note: CreateNoteInput) {
    const created = { ...note, id: '1' }
    this.notes.push(created)
    return created
  }
}

test('CreateNoteUseCase - should create note', async () => {
  const repo = new MockNoteRepository()
  const useCase = new CreateNoteUseCase(repo)

  const result = await useCase.execute({
    title: 'Test',
    content: 'Content',
    userId: 'user1'
  })

  expect(result.title).toBe('Test')
})
```

**장점**:
- 빠른 실행 (DB 없음)
- 격리된 테스트
- 비즈니스 로직 집중

### Integration 테스트

```typescript
// tests/infrastructure/notes.e2e.test.ts
import { test, expect } from 'bun:test'

test('POST /notes - should create note', async () => {
  const response = await app.handle(
    new Request('http://localhost/notes', {
      method: 'POST',
      headers: { 'Authorization': 'Bearer token' },
      body: JSON.stringify({ title: 'Test', content: 'Content' })
    })
  )

  expect(response.status).toBe(201)
})
```

## 핵심 원칙

### 의존성 역전 (Dependency Inversion)

```
Infrastructure (구현)
       ↓ implements
    Domain (인터페이스)
       ↑ depends on
  Application (Use Cases)
```

**Application은 구체적 구현을 모름** → 테스트와 유지보수 용이

### 관심사 분리 (Separation of Concerns)

- **Domain**: WHAT (무엇을)
- **Application**: WHY (왜)
- **Infrastructure**: HOW (어떻게)

## 권장 사용 사례

- **대규모 프로젝트**: 명확한 레이어 분리로 확장성 확보
- **팀 협업**: 도메인, 앱, 인프라 팀 분리 가능
- **높은 테스트 커버리지**: Use Case 단위 테스트 용이
- **장기 유지보수**: 변경 영향 범위 제한

## 장점

✅ 명확한 책임 분리
✅ 테스트 용이성
✅ 프레임워크 독립성 (Elysia → Fastify 교체 가능)
✅ 비즈니스 로직 재사용성

## 단점

⚠️ 초기 설정 복잡도
⚠️ 작은 프로젝트엔 과도한 구조
⚠️ 보일러플레이트 코드 증가

## 핵심 배운 점

1. **레이어 의존성 방향**: 항상 안쪽(Domain) 방향으로만 의존
2. **인터페이스 우선**: 구현보다 계약(interface) 먼저 정의
3. **Use Case 중심**: 비즈니스 로직을 Use Case로 캡슐화
4. **Plugin = Controller**: Elysia 플러그인을 컨트롤러로 활용
