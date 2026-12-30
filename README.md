# recallog

학습 기록, 복습 질문, 퀴즈를 관리하는 서비스입니다. 설계부터 백엔드, 웹, 배포, 운영, 앱까지 혼자 만들어 보면서 그 과정을 이 저장소의 `notes/`에 기록합니다.

## 스택

- 모노레포: pnpm, Turborepo
- 웹: Next.js, Tailwind CSS, shadcn/ui, TanStack Query, Zustand, react-hook-form, zod, Tiptap
- 백엔드: NestJS, PostgreSQL, Drizzle
- 앱: Expo
- 인프라: Docker, GitHub Actions, AWS (ECR, EC2, S3), Sentry, UptimeRobot
- 테스트: Vitest, Playwright

## 로컬 실행

필요한 것: Node 24 이상, pnpm, Docker

```bash
pnpm install
cp .env.example .env
docker compose up -d
```

PostgreSQL은 `localhost:5433`에 뜬다. 5432는 다른 PostgreSQL과 겹치지 않게 비워 둔다.

## 진행 상황

[notes/PROGRESS.md](notes/PROGRESS.md)
