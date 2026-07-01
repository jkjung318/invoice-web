# 🤖 Claude Code 개발 지침

**claude-nextjs-starters**는 Next.js 15.5.3 + React 19 기반 모던 웹 애플리케이션 스타터 템플릿입니다.

## 🛠️ 핵심 기술 스택

- **Framework**: Next.js 15.5.3 (App Router + Turbopack)
- **Runtime**: React 19.1.0 + TypeScript 5 (strict mode)
- **Styling**: TailwindCSS v4 + shadcn/ui (new-york style, CSS 변수 기반 테마)
- **Forms**: React Hook Form + Zod + Server Actions
- **UI Components**: Radix UI + Lucide Icons + sonner (토스트)
- **Development**: ESLint 9 + Prettier + Husky + lint-staged

## 📁 프로젝트 구조

```
src/
├── app/                  # Next.js App Router
│   ├── layout.tsx        # 루트 레이아웃 (ThemeProvider, Toaster)
│   ├── page.tsx          # 홈 페이지
│   ├── login/page.tsx
│   └── signup/page.tsx
├── components/
│   ├── ui/               # shadcn/ui 컴포넌트 (자동 생성, 직접 수정 가능)
│   ├── layout/           # header.tsx, footer.tsx, container.tsx
│   ├── navigation/       # main-nav.tsx, mobile-nav.tsx
│   ├── sections/         # hero.tsx, features.tsx, cta.tsx
│   └── providers/        # theme-provider.tsx
└── lib/
    ├── utils.ts          # cn() 유틸리티 함수 (clsx + tailwind-merge)
    └── env.ts            # Zod 기반 환경변수 검증
```

**명명 규칙:** 파일/폴더 `kebab-case`, 컴포넌트 함수명 `PascalCase`
**경로 별칭:** `@/*` → `./src/*`

## 🧩 컴포넌트 설계 원칙

- **기본: Server Component** — 데이터 페칭, 정적 렌더링은 RSC 사용
- **`'use client'` 필요 조건**: `useState`, `useEffect`, 이벤트 핸들러, 브라우저 API, `useTheme`, `usePathname`
- **클래스명 병합**: 항상 `cn()` 함수 사용 (`@/lib/utils` 에서 import)
- **컴포넌트 variants**: `class-variance-authority (CVA)` 패턴 사용

```typescript
import { cn } from '@/lib/utils'

// 올바른 예: cn()으로 조건부 클래스 병합
<div className={cn('base-class', isActive && 'active-class', className)} />
```

## 📐 코드 컨벤션

**Prettier 규칙** (`.prettierrc` 기준):

| 규칙             | 설정                                      |
| ---------------- | ----------------------------------------- |
| 세미콜론         | `false` — 없음                            |
| 따옴표           | `singleQuote: true`                       |
| 화살표 함수 괄호 | `arrowParens: avoid` — 단일 파라미터 생략 |
| 후행 쉼표        | `trailingComma: es5`                      |
| 줄 길이          | `printWidth: 80`                          |
| Tailwind 클래스  | 자동 정렬 (`prettier-plugin-tailwindcss`) |

**TypeScript 패턴:**

```typescript
// Props는 interface로 정의
interface ButtonProps {
  label: string
  onClick?: () => void
  className?: string
}

// 루트 레이아웃 children 타입
export default function Layout({
  children,
}: Readonly<{ children: React.ReactNode }>) {}
```

## 🎨 스타일링 핵심 규칙

- **색상**: CSS 변수 사용 (`bg-background`, `text-foreground`, `text-primary` 등)
- **다크모드**: `next-themes` + CSS 변수로 자동 처리 (직접 `dark:` 클래스 최소화)
- **반응형**: 모바일 우선 (`sm:`, `md:`, `lg:` 순서)
- **shadcn/ui 추가**: `npx shadcn@latest add <component>`

## ⚡ 명령어

```bash
# 개발
npm run dev           # 개발 서버 실행 (Turbopack)
npm run build         # 프로덕션 빌드
npm run start         # 프로덕션 서버 실행

# 코드 품질
npm run lint          # ESLint 검사
npm run lint:fix      # ESLint 자동 수정
npm run format        # Prettier 포맷팅
npm run format:check  # Prettier 검사
npm run typecheck     # TypeScript 타입 검사
npm run check-all     # 타입 + lint + 포맷 통합 검사 (권장)

# UI 컴포넌트
npx shadcn@latest add button    # shadcn/ui 컴포넌트 추가
```

## 📚 개발 가이드

- **📁 프로젝트 구조**: `docs/guides/project-structure.md`
- **🎨 스타일링 가이드**: `docs/guides/styling-guide.md`
- **🧩 컴포넌트 패턴**: `docs/guides/component-patterns.md`
- **⚡ Next.js 15.5.3 전문 가이드**: `docs/guides/nextjs-15.md`
- **📝 폼 처리 완전 가이드**: `docs/guides/forms-react-hook-form.md`

## ✅ 작업 완료 체크리스트

```bash
npm run check-all   # 타입 오류, lint, 포맷 모두 통과
npm run build       # 프로덕션 빌드 성공
```

> 💡 Git commit 시 Husky pre-commit hook이 lint-staged를 자동 실행합니다.
