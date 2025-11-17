# Routing Controllers Pattern

**Repository**: [OthmanAmoudi/Elysia-routing-controllers](https://github.com/OthmanAmoudi/Elysia-routing-controllers)

**Stack**: Elysia + Turso SQLite + DrizzleORM + Decorators

**Inspiration**: NestJS routing controllers

## 프로젝트 철학

> "Bring NestJS-style controller decorators to Elysia"

- 클래스 기반 컨트롤러
- 데코레이터로 라우트 정의
- 명시적 의존성 주입

## 컨트롤러 구조

### BaseController

```typescript
// src/core/BaseController.ts
export abstract class BaseController {
  routes: RouteDefinition[] = []
  basePath: string

  constructor(basePath: string) {
    this.basePath = basePath
  }

  start(): Elysia {
    const app = new Elysia({ prefix: this.basePath })

    for (const route of this.routes) {
      const { method, path, handler, config } = route

      app[method](path, handler.bind(this), config)
    }

    return app
  }
}
```

**설계 원칙**:
- 추상 클래스로 공통 로직 제공
- `routes` 배열에 라우트 메타데이터 저장
- `start()`로 Elysia 인스턴스 생성

### 데코레이터 구현

```typescript
// src/core/decorators.ts
export function Get(path: string, config?: RouteConfig) {
  return function (target: any, propertyKey: string, descriptor: PropertyDescriptor) {
    if (!target.routes) {
      target.routes = []
    }

    target.routes.push({
      method: 'get',
      path,
      handler: descriptor.value,
      config
    })
  }
}

export function Post(path: string, config?: RouteConfig) {
  return function (target: any, propertyKey: string, descriptor: PropertyDescriptor) {
    if (!target.routes) {
      target.routes = []
    }

    target.routes.push({
      method: 'post',
      path,
      handler: descriptor.value,
      config
    })
  }
}

// Put, Delete, Patch도 동일한 패턴
```

**데코레이터 동작**:
1. 메서드에 데코레이터 적용
2. 클래스의 `routes` 배열에 메타데이터 추가
3. `start()` 호출 시 Elysia 라우트로 변환

## 실제 컨트롤러 예제

### TasksController

```typescript
// src/controllers/TasksController.ts
import { BaseController } from '@/core/BaseController'
import { Get, Post, Put, Delete } from '@/core/decorators'
import { TasksService } from '@/services/TasksService'
import { t } from 'elysia'

class TasksController extends BaseController {
  // Step 1: routes 배열 선언
  routes = []

  // Step 2: basePath 설정
  constructor(public tasksService: TasksService) {
    super('/tasks')
  }

  // GET /tasks
  @Get('/', {
    query: t.Object({
      limit: t.Optional(t.Number()),
      offset: t.Optional(t.Number())
    }),
    response: t.Object({
      tasks: t.Array(TaskSchema)
    })
  })
  async index({ query }: Context) {
    const tasks = await this.tasksService.list(query)
    return { tasks }
  }

  // GET /tasks/:id
  @Get('/:id', {
    params: t.Object({
      id: t.String()
    }),
    response: TaskSchema
  })
  async show({ params }: Context) {
    return this.tasksService.getById(params.id)
  }

  // POST /tasks
  @Post('/', {
    body: t.Object({
      title: t.String({ minLength: 1 }),
      description: t.Optional(t.String()),
      completed: t.Optional(t.Boolean())
    }),
    response: TaskSchema,
    beforeHandle: [authMiddleware]  // 인증 미들웨어
  })
  async create({ body, user }: Context) {
    return this.tasksService.create({
      ...body,
      userId: user.id
    })
  }

  // PUT /tasks/:id
  @Put('/:id', {
    params: t.Object({ id: t.String() }),
    body: t.Object({
      title: t.Optional(t.String()),
      description: t.Optional(t.String()),
      completed: t.Optional(t.Boolean())
    }),
    response: TaskSchema
  })
  async update({ params, body }: Context) {
    return this.tasksService.update(params.id, body)
  }

  // DELETE /tasks/:id
  @Delete('/:id', {
    params: t.Object({ id: t.String() })
  })
  async destroy({ params }: Context) {
    await this.tasksService.delete(params.id)
    return { message: 'Task deleted successfully' }
  }
}

// Step 3: 인스턴스 생성 및 export
const tasksService = new TasksService()
export default new TasksController(tasksService).start()
```

### 스키마 정의

```typescript
// src/schemas/task.schema.ts
import { t } from 'elysia'

export const TaskSchema = t.Object({
  id: t.String(),
  title: t.String(),
  description: t.Optional(t.String()),
  completed: t.Boolean(),
  userId: t.String(),
  createdAt: t.String(),
  updatedAt: t.String()
})

export const TaskQuery = t.Object({
  limit: t.Optional(t.Number({ minimum: 1, maximum: 100 })),
  offset: t.Optional(t.Number({ minimum: 0 })),
  completed: t.Optional(t.Boolean())
})

export const TaskListResponse = t.Object({
  tasks: t.Array(TaskSchema),
  total: t.Number()
})
```

## 서비스 레이어

```typescript
// src/services/TasksService.ts
import { db } from '@/db'
import { tasks } from '@/db/schema'
import { eq, and, desc } from 'drizzle-orm'

export class TasksService {
  async list(query: { limit?: number; offset?: number; completed?: boolean }) {
    let queryBuilder = db
      .select()
      .from(tasks)
      .orderBy(desc(tasks.createdAt))
      .limit(query.limit || 20)
      .offset(query.offset || 0)

    if (query.completed !== undefined) {
      queryBuilder = queryBuilder.where(eq(tasks.completed, query.completed))
    }

    return queryBuilder
  }

  async getById(id: string) {
    const [task] = await db
      .select()
      .from(tasks)
      .where(eq(tasks.id, id))

    if (!task) {
      throw new Error('Task not found')
    }

    return task
  }

  async create(data: NewTask) {
    const [task] = await db
      .insert(tasks)
      .values({
        ...data,
        id: crypto.randomUUID(),
        completed: data.completed || false,
        createdAt: new Date(),
        updatedAt: new Date()
      })
      .returning()

    return task
  }

  async update(id: string, data: Partial<NewTask>) {
    const [updated] = await db
      .update(tasks)
      .set({
        ...data,
        updatedAt: new Date()
      })
      .where(eq(tasks.id, id))
      .returning()

    if (!updated) {
      throw new Error('Task not found')
    }

    return updated
  }

  async delete(id: string) {
    const [deleted] = await db
      .delete(tasks)
      .where(eq(tasks.id, id))
      .returning()

    if (!deleted) {
      throw new Error('Task not found')
    }
  }
}
```

**서비스 책임**:
- DB 쿼리 로직
- 비즈니스 규칙
- 에러 처리

## 의존성 주입 패턴

### 수동 DI (Manual Dependency Injection)

```typescript
// src/index.ts
import { Elysia } from 'elysia'

// 1. 서비스 인스턴스 생성
const tasksService = new TasksService()
const usersService = new UsersService()
const authService = new AuthService(usersService)

// 2. 컨트롤러에 주입
const tasksController = new TasksController(tasksService).start()
const usersController = new UsersController(usersService).start()
const authController = new AuthController(authService).start()

// 3. 앱에 등록
const app = new Elysia()
  .use(tasksController)
  .use(usersController)
  .use(authController)
  .listen(3000)
```

**장점**:
- 명시적이고 추적 가능
- DI 컨테이너 불필요
- 단순한 의존성 그래프

**단점**:
- 수동 인스턴스 관리
- 순환 의존성 수동 해결

### 대안: Singleton 패턴

```typescript
// src/services/TasksService.ts
export class TasksService {
  private static instance: TasksService

  private constructor() {}

  static getInstance(): TasksService {
    if (!TasksService.instance) {
      TasksService.instance = new TasksService()
    }
    return TasksService.instance
  }

  // ...
}

// 사용
const tasksService = TasksService.getInstance()
```

## Turso SQLite 통합

### Turso 설정

```typescript
// src/db/index.ts
import { drizzle } from 'drizzle-orm/libsql'
import { createClient } from '@libsql/client'
import * as schema from './schema'

const client = createClient({
  url: process.env.TURSO_DATABASE_URL!,
  authToken: process.env.TURSO_AUTH_TOKEN
})

export const db = drizzle(client, { schema })
```

**Turso 장점**:
- SQLite 호환 (로컬 개발 쉬움)
- Edge 배포 지원
- 자동 복제 및 동기화
- 무료 티어 제공

### 스키마 정의

```typescript
// src/db/schema.ts
import { sqliteTable, text, integer } from 'drizzle-orm/sqlite-core'
import { sql } from 'drizzle-orm'

export const tasks = sqliteTable('tasks', {
  id: text('id').primaryKey(),
  title: text('title').notNull(),
  description: text('description'),
  completed: integer('completed', { mode: 'boolean' }).notNull().default(false),
  userId: text('user_id').notNull(),
  createdAt: integer('created_at', { mode: 'timestamp' })
    .notNull()
    .default(sql`CURRENT_TIMESTAMP`),
  updatedAt: integer('updated_at', { mode: 'timestamp' })
    .notNull()
    .default(sql`CURRENT_TIMESTAMP`)
})

export type Task = typeof tasks.$inferSelect
export type NewTask = typeof tasks.$inferInsert
```

## Swagger 자동 생성

```typescript
// src/index.ts
import { swagger } from '@elysiajs/swagger'

const app = new Elysia()
  .use(swagger({
    documentation: {
      info: {
        title: 'Tasks API',
        version: '1.0.0'
      },
      tags: [
        { name: 'tasks', description: 'Task management endpoints' },
        { name: 'users', description: 'User management endpoints' }
      ]
    }
  }))
  .use(tasksController)
  .use(usersController)
```

**자동 문서화**:
- 데코레이터의 스키마 → OpenAPI spec
- `/swagger` 엔드포인트 자동 생성
- 타입 안전성 + 문서 일관성

## 미들웨어 통합

### Auth 미들웨어

```typescript
// src/middlewares/auth.middleware.ts
import { Elysia } from 'elysia'
import { verify } from 'jsonwebtoken'

export const authMiddleware = new Elysia()
  .derive(async ({ headers, error }) => {
    const authHeader = headers.authorization

    if (!authHeader?.startsWith('Bearer ')) {
      return error(401, 'Unauthorized')
    }

    const token = authHeader.slice(7)

    try {
      const payload = verify(token, process.env.JWT_SECRET!) as {
        userId: string
      }

      const user = await db.query.users.findFirst({
        where: eq(users.id, payload.userId)
      })

      if (!user) {
        return error(401, 'User not found')
      }

      return { user }
    } catch {
      return error(401, 'Invalid token')
    }
  })
```

### 컨트롤러에서 사용

```typescript
@Post('/', {
  body: CreateTaskSchema,
  beforeHandle: [authMiddleware]  // ← 여기!
})
async create({ body, user }: Context) {
  // user는 미들웨어에서 주입됨
  return this.tasksService.create({
    ...body,
    userId: user.id
  })
}
```

## NestJS vs Elysia Routing Controllers

### NestJS 방식

```typescript
// NestJS
@Controller('tasks')
export class TasksController {
  constructor(private tasksService: TasksService) {}

  @Get()
  async findAll() {
    return this.tasksService.findAll()
  }
}
```

**특징**:
- IoC 컨테이너 자동 주입
- 모듈 시스템
- 광범위한 데코레이터

### Elysia Routing Controllers

```typescript
// Elysia
class TasksController extends BaseController {
  routes = []

  constructor(public tasksService: TasksService) {
    super('/tasks')
  }

  @Get('/')
  async findAll() {
    return this.tasksService.findAll()
  }
}

export default new TasksController(new TasksService()).start()
```

**특징**:
- 수동 인스턴스 생성
- 플러그인 시스템
- 경량 구현

## 장단점 비교

### 장점

✅ **익숙한 패턴**: NestJS 경험자에게 친숙
✅ **명시적 구조**: 클래스 기반으로 가독성 높음
✅ **IDE 지원**: 데코레이터 자동완성
✅ **확장 가능**: 새 HTTP 메서드 데코레이터 쉽게 추가

### 단점

⚠️ **보일러플레이트**: 함수형 접근보다 코드 많음
⚠️ **런타임 오버헤드**: 리플렉션 + 데코레이터 처리
⚠️ **Elysia 철학 위배**: Elysia는 함수형/체이닝 지향
⚠️ **제한된 에코시스템**: NestJS만큼 성숙하지 않음

## 함수형 vs 클래스형 비교

### 함수형 (Elysia 네이티브)

```typescript
const tasksController = new Elysia({ prefix: '/tasks' })
  .decorate('tasksService', new TasksService())

  .get('/', async ({ tasksService, query }) => {
    return tasksService.list(query)
  }, { query: TaskQuery })

  .post('/', async ({ tasksService, body, user }) => {
    return tasksService.create(body)
  }, { body: CreateTaskSchema, beforeHandle: [authMiddleware] })
```

**특징**:
- 간결한 코드
- 타입 추론 강력
- Elysia 철학 부합

### 클래스형 (Routing Controllers)

```typescript
class TasksController extends BaseController {
  @Get('/', { query: TaskQuery })
  async index({ query }) {
    return this.tasksService.list(query)
  }

  @Post('/', { body: CreateTaskSchema, beforeHandle: [authMiddleware] })
  async create({ body, user }) {
    return this.tasksService.create(body)
  }
}
```

**특징**:
- OOP 패턴
- 명시적 구조
- NestJS 유사

## 권장 사용 사례

- **NestJS 마이그레이션**: 기존 NestJS 팀이 Elysia로 전환 시
- **대규모 팀**: 명시적 구조로 협업 용이
- **OOP 선호**: 클래스 기반 설계 선호 시
- **엔터프라이즈**: 익숙한 패턴으로 리스크 감소

## 사용하지 말아야 할 경우

- **작은 프로젝트**: 오버엔지니어링
- **Elysia 철학 중시**: 함수형 체이닝이 더 적합
- **성능 최우선**: 데코레이터 오버헤드 고려
- **빠른 프로토타입**: 보일러플레이트 부담

## 핵심 배운 점

1. **데코레이터 메타프로그래밍**: TypeScript 데코레이터로 라우트 정의
2. **BaseController 추상화**: 공통 로직을 추상 클래스로 제공
3. **수동 DI**: 컨테이너 없이 명시적 의존성 주입
4. **Elysia 플러그인 변환**: 클래스 → Elysia 인스턴스 변환
5. **패턴 트레이드오프**: 익숙함 vs 성능/간결성

## 결론

Routing Controllers는 **NestJS 경험자를 위한 브릿지 패턴**입니다.

- ✅ 팀이 OOP/NestJS 배경 → 도입 고려
- ❌ Elysia 네이티브 방식 학습 중 → 함수형 권장

**Best of Both Worlds**:
```typescript
// 하이브리드 접근
const app = new Elysia()
  .use(tasksController)           // 클래스형
  .get('/health', () => 'OK')     // 함수형
  .use(authRoutes)                // 플러그인형
```

각 패턴을 적재적소에 활용하는 것이 핵심입니다.
