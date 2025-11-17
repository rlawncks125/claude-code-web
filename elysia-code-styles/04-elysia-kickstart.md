# Elysia Kickstart - Full-Stack Boilerplate

**Repository**: [syhner/elysia-kickstart](https://github.com/syhner/elysia-kickstart)

**Stack**: Elysia + HTMX + Tailwind + Auth.js + Drizzle + Docker

**Status**: ⚠️ Archived (참고용)

## 프로젝트 철학

> "Edge-ready full-stack boilerplate with type-safety first"

- 서버 중심 UI (HTMX)
- 타입 안전성 극대화
- 어디든 배포 가능 (Railway, Vercel, Self-hosted)

## 프로젝트 구조

```
├── src/
│   ├── app/
│   │   ├── api/           # API 라우트
│   │   │   └── auth/      # Auth.js 엔드포인트
│   │   ├── components/    # UI 컴포넌트 (React/HTMX)
│   │   └── pages/         # 페이지 라우트
│   │
│   ├── db/
│   │   ├── schemas/
│   │   │   └── auth.ts    # Auth.js 스키마
│   │   └── migrations/
│   │
│   ├── lib/
│   │   ├── auth.ts        # Auth.js 설정
│   │   ├── db.ts          # DB 클라이언트
│   │   └── utils.ts
│   │
│   ├── hooks/             # React hooks
│   │   └── isAuthenticated.ts
│   │
│   └── styles/            # Tailwind CSS
│
├── api/                   # Vercel Edge Functions
├── docker/                # Docker 설정
│   ├── dev/
│   └── prod/
│
├── scripts/
│   └── transform-paths.ts # 빌드 최적화
│
├── public/
│   └── htmx@1.9.5.min.js
│
└── types/
    └── htmx.d.ts          # HTMX 타입 정의
```

## Auth.js + Drizzle 통합

### Auth.js 스키마

```typescript
// src/db/schemas/auth.ts
import { sqliteTable, text, integer } from 'drizzle-orm/sqlite-core'

export const users = sqliteTable('users', {
  id: text('id').primaryKey(),
  name: text('name'),
  email: text('email').notNull().unique(),
  emailVerified: integer('emailVerified', { mode: 'timestamp' }),
  image: text('image')
})

export const accounts = sqliteTable('accounts', {
  userId: text('userId').notNull()
    .references(() => users.id, { onDelete: 'cascade' }),
  type: text('type').notNull(),
  provider: text('provider').notNull(),
  providerAccountId: text('providerAccountId').notNull(),
  refresh_token: text('refresh_token'),
  access_token: text('access_token'),
  expires_at: integer('expires_at'),
  token_type: text('token_type'),
  scope: text('scope'),
  id_token: text('id_token'),
  session_state: text('session_state')
})

export const sessions = sqliteTable('sessions', {
  sessionToken: text('sessionToken').primaryKey(),
  userId: text('userId').notNull()
    .references(() => users.id, { onDelete: 'cascade' }),
  expires: integer('expires', { mode: 'timestamp' }).notNull()
})

export const verificationTokens = sqliteTable('verificationTokens', {
  identifier: text('identifier').notNull(),
  token: text('token').notNull().unique(),
  expires: integer('expires', { mode: 'timestamp' }).notNull()
})
```

**Auth.js 표준 스키마 준수**:
- OAuth provider 지원
- 세션 기반 인증
- 이메일 검증 토큰

### Auth.js 설정

```typescript
// src/lib/auth.ts
import { DrizzleAdapter } from '@auth/drizzle-adapter'
import GithubProvider from '@auth/core/providers/github'
import { db } from './db'

export const authConfig = {
  adapter: DrizzleAdapter(db),
  providers: [
    GithubProvider({
      clientId: process.env.GITHUB_CLIENT_ID,
      clientSecret: process.env.GITHUB_CLIENT_SECRET
    })
  ],
  callbacks: {
    session: async ({ session, user }) => {
      if (session?.user) {
        session.user.id = user.id
      }
      return session
    }
  }
}
```

**Drizzle Adapter 사용**:
- DB에 인증 데이터 저장
- 세션 영속성
- 타입 안전한 쿼리

### Auth API 엔드포인트

```typescript
// src/app/api/auth/index.ts
import { Elysia } from 'elysia'
import { Auth } from '@auth/core'
import { authConfig } from '@/lib/auth'

export const authRoutes = new Elysia({ prefix: '/api/auth' })
  .all('/*', async ({ request }) => {
    const response = await Auth(request, authConfig)
    return response
  })
```

**Auth.js 통합**:
- `/api/auth/signin`, `/api/auth/signout` 자동 생성
- Provider callback 처리
- CSRF 보호

## HTMX 패턴

### HTMX 타입 정의

```typescript
// types/htmx.d.ts
declare namespace JSX {
  interface HtmlHTMLAttributes<T> {
    // HTMX 속성
    'hx-get'?: string
    'hx-post'?: string
    'hx-put'?: string
    'hx-delete'?: string
    'hx-patch'?: string

    // 타겟팅
    'hx-target'?: string
    'hx-swap'?: 'innerHTML' | 'outerHTML' | 'beforebegin' | 'afterbegin' | 'beforeend' | 'afterend'

    // 트리거
    'hx-trigger'?: string

    // 기타
    'hx-confirm'?: string
    'hx-indicator'?: string
    'hx-push-url'?: boolean | string
  }
}
```

**TypeScript 자동완성**:
```tsx
<button
  hx-post="/api/like"    // ✅ 자동완성
  hx-target="#likes"     // ✅ 자동완성
  hx-swap="innerHTML"    // ✅ 타입 체크
>
  Like
</button>
```

### Server-Driven UI 패턴

**기존 SPA 방식**:
```typescript
// ❌ 클라이언트에서 fetch + 상태 관리
const handleLike = async () => {
  const response = await fetch('/api/like', { method: 'POST' })
  const data = await response.json()
  setLikes(data.likes)  // React state 업데이트
}
```

**HTMX 방식**:
```tsx
// ✅ 서버가 HTML 조각 반환
<div id="likes">
  <span>{likes} likes</span>
  <button
    hx-post="/api/like"
    hx-target="#likes"
    hx-swap="outerHTML"
  >
    Like
  </button>
</div>
```

```typescript
// 서버
app.post('/api/like', async ({ user }) => {
  const likes = await incrementLike(user.id)

  // HTML 조각 반환
  return `
    <div id="likes">
      <span>${likes} likes</span>
      <button hx-post="/api/like" hx-target="#likes" hx-swap="outerHTML">
        Like
      </button>
    </div>
  `
})
```

**HTMX 장점**:
- 클라이언트 JavaScript 최소화
- 상태 관리 불필요 (서버가 진실의 원천)
- SEO 친화적 (서버 렌더링)

### HTMX + React 하이브리드

```tsx
// src/app/components/auth.tsx
import { useEffect, useState } from 'react'

export function LoginForm() {
  return (
    <form hx-post="/api/auth/signin" hx-target="#auth-container">
      <input type="email" name="email" required />
      <button type="submit">Sign In</button>
    </form>
  )
}

// 복잡한 상호작용은 React
export function Dashboard() {
  const [data, setData] = useState([])

  // 클라이언트 상태 관리
  useEffect(() => {
    // ...
  }, [])

  return <div>{/* React component */}</div>
}
```

**하이브리드 전략**:
- 단순 CRUD → HTMX
- 복잡한 UI (대시보드, 실시간) → React

## Docker 배포 설정

### Development Docker Compose

```yaml
# docker/dev/docker-compose.yml
version: '3.8'

services:
  app:
    build:
      context: ../..
      dockerfile: docker/dev/Dockerfile
    ports:
      - "3000:3000"
    volumes:
      - ../../src:/app/src        # Hot reload
      - ../../public:/app/public
    environment:
      - DATABASE_URL=file:./dev.db
      - NODE_ENV=development
    command: bun --hot src/index.ts
```

**개발 환경 특징**:
- 볼륨 마운트로 핫 리로드
- `bun --hot` 사용
- SQLite 로컬 파일

### Production Dockerfile

```dockerfile
# docker/prod/Dockerfile
FROM oven/bun:1 as base

WORKDIR /app

# 의존성 설치
COPY package.json bun.lockb ./
RUN bun install --frozen-lockfile --production

# 소스 복사
COPY . .

# Path transformation (상대 → 절대 경로)
RUN bun run scripts/transform-paths.ts

# 프로덕션 실행
ENV NODE_ENV=production
CMD ["bun", "run", "src/index.ts"]

EXPOSE 3000
```

**프로덕션 최적화**:
- Multi-stage build (미사용)
- `--frozen-lockfile` (의존성 고정)
- Path transformation

## Path Transformation

### 문제

```typescript
// ❌ 상대 경로는 리팩토링 시 깨짐
import { db } from '../../../lib/db'
import { User } from '../../db/schemas/auth'
```

### 해결: 절대 경로 변환

```typescript
// scripts/transform-paths.ts
import { readdir, readFile, writeFile } from 'fs/promises'
import { join } from 'path'

async function transformPaths(dir: string) {
  const files = await readdir(dir, { recursive: true })

  for (const file of files) {
    if (!file.endsWith('.ts') && !file.endsWith('.tsx')) continue

    const filePath = join(dir, file)
    let content = await readFile(filePath, 'utf-8')

    // 상대 경로를 절대 경로로 변환
    content = content.replace(
      /from ['"](\.\.\/)+(.*)['"]/g,
      'from "@/$2"'
    )

    await writeFile(filePath, content)
  }
}

transformPaths('./src')
```

```typescript
// ✅ 절대 경로로 변환
import { db } from '@/lib/db'
import { User } from '@/db/schemas/auth'
```

**tsconfig.json**:
```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

## 개발 도구 스택

### TypeScript 강화

```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "exactOptionalPropertyTypes": true
  }
}
```

```typescript
// ts-reset 사용 (더 나은 타입 정의)
import '@total-typescript/ts-reset'
```

### Tailwind CSS 설정

```typescript
// tailwind.config.ts
import type { Config } from 'tailwindcss'

export default {
  content: [
    './src/**/*.{ts,tsx,html}',
    './public/**/*.html'
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#f0f9ff',
          // ...
          950: '#0c4a6e'
        }
      }
    }
  },
  plugins: [
    require('@tailwindcss/forms'),
    require('@tailwindcss/typography')
  ]
} satisfies Config
```

### ESLint + Prettier

```json
// .eslintrc.json
{
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "prettier"
  ],
  "rules": {
    "@typescript-eslint/no-unused-vars": [
      "error",
      { "argsIgnorePattern": "^_" }
    ]
  }
}
```

## CI/CD (GitHub Actions)

```yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: oven-sh/setup-bun@v1
      - run: bun install
      - run: bun run typecheck

  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: oven-sh/setup-bun@v1
      - run: bun install
      - run: bun run lint
```

## 배포 옵션

### 1. Railway

```toml
# railway.toml
[build]
builder = "DOCKERFILE"
dockerfilePath = "docker/prod/Dockerfile"

[deploy]
startCommand = "bun run src/index.ts"
```

### 2. Vercel Edge Functions

```typescript
// api/index.ts
import { app } from '../src/index'

export default async function handler(req: Request) {
  return app.handle(req)
}
```

```json
// vercel.json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/api" }
  ]
}
```

### 3. Self-Hosted

```bash
docker build -f docker/prod/Dockerfile -t my-app .
docker run -p 3000:3000 \
  -e DATABASE_URL=postgres://... \
  -e GITHUB_CLIENT_ID=... \
  my-app
```

## 권장 사용 사례

- **서버 중심 앱**: HTMX로 간단한 상호작용
- **빠른 프로토타입**: Auth.js로 인증 즉시 구현
- **타입 안전성 중시**: ts-reset + strict mode
- **다양한 배포 대상**: Railway, Vercel, Docker

## 장점

✅ 완전한 인증 시스템 (Auth.js)
✅ HTMX로 클라이언트 복잡도 감소
✅ Docker로 배포 유연성
✅ Drizzle 타입 안전성
✅ 프로덕션 도구 완비 (ESLint, Prettier, CI)

## 단점

⚠️ Archived (유지보수 중단)
⚠️ HTMX는 복잡한 SPA에 부적합
⚠️ SQLite → Postgres 마이그레이션 필요 (프로덕션)

## 핵심 배운 점

1. **Auth.js + Drizzle**: 타입 안전한 인증 스택
2. **HTMX 활용**: 서버 중심 UI로 복잡도 감소
3. **타입 정의 확장**: HTMX 속성에 TypeScript 지원 추가
4. **Path Transformation**: 빌드 시 상대 경로 → 절대 경로 변환
5. **다중 배포 지원**: Docker + Vercel 동시 지원
