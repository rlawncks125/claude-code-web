# RealWorld Implementation with Drizzle

**Repository**: [remuspoienar/bun-elysia-drizzle-sqlite](https://github.com/remuspoienar/bun-elysia-drizzle-sqlite)

**Stack**: Elysia + Bun + DrizzleORM + bun:sqlite

**Spec**: [RealWorld API Spec](https://realworld-docs.netlify.app/docs/specs/backend-specs/endpoints) 준수

## 프로젝트 철학

> "Elysia community styleguides & best practices를 준수하는 실전 예제"

- CRUD 완전 구현
- 인증 (JWT)
- 고급 패턴 (Pagination, Filtering)

## 프로젝트 구조

```
src/
├── db/
│   ├── schema.ts          # Drizzle 스키마 정의
│   ├── migrations/        # 자동 생성 마이그레이션
│   └── index.ts          # DB 연결
│
├── features/
│   ├── articles/
│   │   ├── articles.controller.ts
│   │   ├── articles.service.ts
│   │   └── articles.schema.ts
│   ├── users/
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   └── users.schema.ts
│   └── auth/
│       ├── auth.middleware.ts
│       └── auth.utils.ts
│
├── shared/
│   ├── errors.ts
│   └── types.ts
│
└── index.ts              # 앱 진입점
```

**Feature-based 구조**: 각 기능이 controller + service + schema를 포함

## CRUD 패턴

### 1. Schema Definition (Drizzle)

```typescript
// src/db/schema.ts
import { sqliteTable, text, integer } from 'drizzle-orm/sqlite-core'

export const articles = sqliteTable('articles', {
  id: integer('id').primaryKey({ autoIncrement: true }),
  slug: text('slug').notNull().unique(),
  title: text('title').notNull(),
  description: text('description'),
  body: text('body').notNull(),
  authorId: integer('author_id').notNull()
    .references(() => users.id),
  createdAt: integer('created_at', { mode: 'timestamp' })
    .notNull()
    .default(sql`CURRENT_TIMESTAMP`),
  updatedAt: integer('updated_at', { mode: 'timestamp' })
})

// 타입 자동 추론
export type Article = typeof articles.$inferSelect
export type NewArticle = typeof articles.$inferInsert
```

**타입 추론의 힘**:
- `Article` 타입 자동 생성
- `NewArticle` (id 제외) 자동 생성
- 중복 타입 정의 불필요

### 2. Service Layer

```typescript
// src/features/articles/articles.service.ts
import { db } from '@/db'
import { articles, users } from '@/db/schema'
import { eq, desc } from 'drizzle-orm'

export class ArticlesService {
  async list(params: ListArticlesParams) {
    const query = db
      .select({
        article: articles,
        author: {
          username: users.username,
          bio: users.bio,
          image: users.image
        }
      })
      .from(articles)
      .leftJoin(users, eq(articles.authorId, users.id))
      .orderBy(desc(articles.createdAt))
      .limit(params.limit || 20)
      .offset(params.offset || 0)

    // 필터링 조건부 추가
    if (params.tag) {
      query.where(/* tag 필터 */)
    }

    if (params.author) {
      query.where(/* author 필터 */)
    }

    return query
  }

  async create(data: NewArticle) {
    const [article] = await db
      .insert(articles)
      .values({
        ...data,
        slug: slugify(data.title)
      })
      .returning()

    return article
  }

  async update(slug: string, data: Partial<NewArticle>) {
    const [updated] = await db
      .update(articles)
      .set({ ...data, updatedAt: new Date() })
      .where(eq(articles.slug, slug))
      .returning()

    return updated
  }

  async delete(slug: string) {
    await db
      .delete(articles)
      .where(eq(articles.slug, slug))
  }
}
```

**서비스 계층 책임**:
- DB 쿼리 로직
- 비즈니스 규칙 (slug 생성)
- 재사용 가능한 쿼리

### 3. Controller (Elysia Plugin)

```typescript
// src/features/articles/articles.controller.ts
import { Elysia, t } from 'elysia'
import { ArticlesService } from './articles.service'
import { authMiddleware } from '@/features/auth/auth.middleware'

export const articlesController = new Elysia({ prefix: '/articles' })
  .decorate('articlesService', new ArticlesService())

  // Public route
  .get('/', async ({ query, articlesService }) => {
    const articles = await articlesService.list(query)
    return { articles }
  }, {
    query: t.Object({
      tag: t.Optional(t.String()),
      author: t.Optional(t.String()),
      limit: t.Optional(t.Number()),
      offset: t.Optional(t.Number())
    })
  })

  // Protected routes
  .use(authMiddleware)
  .post('/', async ({ body, user, articlesService }) => {
    const article = await articlesService.create({
      ...body.article,
      authorId: user.id
    })
    return { article }
  }, {
    body: t.Object({
      article: t.Object({
        title: t.String(),
        description: t.String(),
        body: t.String(),
        tagList: t.Optional(t.Array(t.String()))
      })
    })
  })

  .put('/:slug', async ({ params, body, user, articlesService }) => {
    const article = await articlesService.update(params.slug, body.article)
    return { article }
  })

  .delete('/:slug', async ({ params, user, articlesService }) => {
    await articlesService.delete(params.slug)
    return { message: 'Article deleted' }
  })
```

**컨트롤러 책임**:
- HTTP 요청/응답 처리
- 유효성 검증 (Elysia schema)
- 서비스 호출
- 인증 컨텍스트 전달

## 인증 패턴

### JWT 기반 인증

```typescript
// src/features/auth/auth.utils.ts
import { sign, verify } from 'jsonwebtoken'

export const generateToken = (userId: number) => {
  return sign({ userId }, process.env.JWT_SECRET!, {
    expiresIn: '7d'
  })
}

export const verifyToken = (token: string) => {
  try {
    return verify(token, process.env.JWT_SECRET!) as { userId: number }
  } catch {
    return null
  }
}
```

### 인증 미들웨어

```typescript
// src/features/auth/auth.middleware.ts
import { Elysia } from 'elysia'
import { verifyToken } from './auth.utils'
import { db } from '@/db'
import { users } from '@/db/schema'
import { eq } from 'drizzle-orm'

export const authMiddleware = new Elysia()
  .derive(async ({ headers }) => {
    const authHeader = headers.authorization
    if (!authHeader?.startsWith('Bearer ')) {
      throw new Error('Unauthorized')
    }

    const token = authHeader.slice(7)
    const payload = verifyToken(token)
    if (!payload) {
      throw new Error('Invalid token')
    }

    const [user] = await db
      .select()
      .from(users)
      .where(eq(users.id, payload.userId))

    if (!user) {
      throw new Error('User not found')
    }

    return { user }
  })
```

**Derive 패턴의 장점**:
```typescript
// 미들웨어 사용 후
app.use(authMiddleware)
  .get('/profile', ({ user }) => {
    // user는 자동완성됨!
    return { username: user.username }
  })
```

> "Whenever you add something inside a middleware (or plugin) it will be available in autocomplete down the line"

## Drizzle ORM 통합

### Database Setup

```typescript
// src/db/index.ts
import { drizzle } from 'drizzle-orm/bun-sqlite'
import { Database } from 'bun:sqlite'
import * as schema from './schema'

const sqlite = new Database('app.db')
export const db = drizzle(sqlite, { schema })
```

**bun:sqlite 사용**:
- ✅ Bun 네이티브 (빠른 성능)
- ✅ 동기/비동기 지원
- ✅ 제로 의존성

### 마이그레이션 워크플로

```typescript
// drizzle.config.ts
import type { Config } from 'drizzle-kit'

export default {
  schema: './src/db/schema.ts',
  out: './src/db/migrations',
  driver: 'better-sqlite',
  dbCredentials: {
    url: './app.db'
  }
} satisfies Config
```

**마이그레이션 생성**:
```bash
# 1. schema.ts 수정
# 2. 마이그레이션 자동 생성
bun migration:create

# 3. 생성된 SQL 검토
cat src/db/migrations/0001_*.sql

# 4. 적용
bun migration:run
```

**수동 SQL 작성 불필요!**

### 고급 쿼리 패턴

```typescript
// 복잡한 조인 + 집계
const articlesWithStats = await db
  .select({
    article: articles,
    author: users,
    favoritesCount: sql<number>`count(${favorites.userId})`,
    tagList: sql<string[]>`json_group_array(${tags.name})`
  })
  .from(articles)
  .leftJoin(users, eq(articles.authorId, users.id))
  .leftJoin(favorites, eq(favorites.articleId, articles.id))
  .leftJoin(articleTags, eq(articleTags.articleId, articles.id))
  .leftJoin(tags, eq(tags.id, articleTags.tagId))
  .groupBy(articles.id)
```

**타입 안전한 Raw SQL**:
```typescript
sql<number>`...`  // 명시적 타입 지정
```

## Schema Validation

### Elysia의 내장 검증

```typescript
import { Elysia, t } from 'elysia'

app.post('/users', ({ body }) => {
  // body는 이미 검증됨
  return createUser(body)
}, {
  body: t.Object({
    user: t.Object({
      username: t.String({ minLength: 3, maxLength: 20 }),
      email: t.String({ format: 'email' }),
      password: t.String({ minLength: 8 })
    })
  }),
  // 응답 스키마도 검증
  response: t.Object({
    user: t.Object({
      username: t.String(),
      email: t.String(),
      token: t.String()
    })
  })
})
```

**장점**:
- 런타임 검증 + 타입 추론
- OpenAPI 문서 자동 생성
- 응답 검증으로 계약 보장

### 재사용 가능한 스키마

```typescript
// src/features/users/users.schema.ts
import { t } from 'elysia'

export const UserSchema = t.Object({
  username: t.String(),
  email: t.String(),
  bio: t.Optional(t.String()),
  image: t.Optional(t.String())
})

export const UserResponseSchema = t.Object({
  user: t.Intersect([
    UserSchema,
    t.Object({ token: t.String() })
  ])
})

// 다른 곳에서 재사용
app.get('/user', () => currentUser, {
  response: UserResponseSchema
})
```

## 에러 처리

### 전역 에러 핸들러

```typescript
// src/index.ts
const app = new Elysia()
  .onError(({ code, error, set }) => {
    console.error(error)

    if (code === 'VALIDATION') {
      set.status = 422
      return {
        errors: {
          body: ['Validation failed']
        }
      }
    }

    if (code === 'NOT_FOUND') {
      set.status = 404
      return {
        errors: {
          message: ['Resource not found']
        }
      }
    }

    if (error.message === 'Unauthorized') {
      set.status = 401
      return {
        errors: {
          message: ['Unauthorized']
        }
      }
    }

    set.status = 500
    return {
      errors: {
        message: ['Internal server error']
      }
    }
  })
```

### 커스텀 에러

```typescript
// src/shared/errors.ts
export class NotFoundError extends Error {
  constructor(resource: string) {
    super(`${resource} not found`)
    this.name = 'NotFoundError'
  }
}

export class UnauthorizedError extends Error {
  constructor(message = 'Unauthorized') {
    super(message)
    this.name = 'UnauthorizedError'
  }
}

// 서비스에서 사용
async getArticle(slug: string) {
  const article = await db.query.articles.findFirst({
    where: eq(articles.slug, slug)
  })

  if (!article) {
    throw new NotFoundError('Article')
  }

  return article
}
```

## 메인 앱 구성

```typescript
// src/index.ts
import { Elysia } from 'elysia'
import { swagger } from '@elysiajs/swagger'
import { cors } from '@elysiajs/cors'

import { articlesController } from '@/features/articles/articles.controller'
import { usersController } from '@/features/users/users.controller'
import { profilesController } from '@/features/profiles/profiles.controller'
import { tagsController } from '@/features/tags/tags.controller'

const app = new Elysia()
  // 플러그인
  .use(cors())
  .use(swagger({
    documentation: {
      info: {
        title: 'RealWorld API',
        version: '1.0.0'
      }
    }
  }))

  // Feature controllers
  .use(articlesController)
  .use(usersController)
  .use(profilesController)
  .use(tagsController)

  // 에러 처리
  .onError(/* ... */)

  .listen(3000)

console.log(`🦊 Elysia is running at ${app.server?.hostname}:${app.server?.port}`)

export type App = typeof app
```

**플러그인 합성 패턴**:
- 각 기능을 독립 플러그인으로
- `.use()`로 조립
- 타입 자동 병합

## 권장 사용 사례

- **CRUD API 구축**: 완전한 CRUD 패턴 참고
- **SQLite 프로젝트**: bun:sqlite + Drizzle 조합
- **중소규모 앱**: Feature-based 구조로 충분
- **RealWorld Spec 학습**: 업계 표준 API 구현

## 장점

✅ 실전 패턴 (CRUD, Auth, Pagination)
✅ Drizzle ORM 타입 안전성
✅ 마이그레이션 자동 생성
✅ Feature-based 명확한 구조
✅ RealWorld Spec 준수

## 단점

⚠️ Clean Architecture만큼 엄격한 분리는 아님
⚠️ SQLite 한정 (Postgres 변환 필요)

## 핵심 배운 점

1. **서비스 + 컨트롤러 분리**: 재사용성과 테스트 용이성
2. **Drizzle 타입 추론**: `$inferSelect`로 중복 타입 제거
3. **Derive 미들웨어**: 타입 안전한 컨텍스트 확장
4. **Schema 재사용**: Elysia 스키마를 모듈화
5. **플러그인 합성**: 기능별 플러그인을 `.use()`로 조립
