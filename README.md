# webinarnew

Monorepo Yarn com a aplicação Next.js no workspace **`webinar/`** (webinar SaaS: captura, live, builder, dashboard).

## Requisitos

- Node.js compatível com Next.js 16
- Yarn 4 (Corepack: `corepack enable`)

## Variáveis de ambiente

Crie um ficheiro `.env` na pasta **`webinar/`** (ou na raiz, conforme o seu fluxo; o Prisma carrega via `prisma.config.ts` / `dotenv`):

| Variável | Descrição |
|----------|-----------|
| `DATABASE_URL` | PostgreSQL em produção; em desenvolvimento pode usar SQLite `file:./dev.db` (ver `src/lib/prisma.ts`). |
| `NEXTAUTH_URL` | URL pública da app (ex.: `http://localhost:3000`). |
| `NEXTAUTH_SECRET` | Segredo para JWT NextAuth e tokens de acesso à página de captura protegida por senha. |
| `CRON_SECRET` | Bearer para `GET /api/cron/reminder`. |
| `CAPTURE_ACCESS_SECRET` | Opcional; se definido, usado em alternativa a `NEXTAUTH_SECRET` para assinar tokens de captura. |
| Chaves Resend | Conforme `src/lib/emails.ts` (envio de e-mails). |
| `UPSTASH_REDIS_REST_URL` / `UPSTASH_REDIS_REST_TOKEN` | Opcional; se ambos estiverem definidos, o rate limit público usa Redis (adequado a várias instâncias). Sem eles, usa memória. |
| `S3_BUCKET`, `S3_PUBLIC_BASE_URL`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` | Opcional; uploads vão para object storage compatível com S3 (ex.: R2). `S3_ENDPOINT` e `S3_REGION` para provedores não-AWS. Sem estas variáveis, uploads ficam em `public/uploads` no disco. |
| `SENTRY_DSN` ou `NEXT_PUBLIC_SENTRY_DSN` | Opcional; erros no servidor e cliente (com `NEXT_PUBLIC_*`). `SENTRY_ORG` / `SENTRY_PROJECT` / `SENTRY_AUTH_TOKEN` para upload de source maps em CI. |

## Comandos (raiz do repositório)

```bash
yarn install
yarn dev          # next dev no workspace webinar
yarn build
yarn start
yarn lint
yarn test         # vitest (bibliotecas em src/lib/*.test.ts)
yarn db:seed      # prisma seed
```

Migrações Prisma (a partir de `webinar/`):

```bash
cd webinar && npx prisma migrate dev
```

## Deploy

- Faça build com `yarn build`; o output é a app Next em `webinar/.next`.
- Configure as variáveis de ambiente no host (VPS, Docker, Vercel, etc.).
- Agende o cron de lembretes (`/api/cron/reminder`) com header `Authorization: Bearer <CRON_SECRET>`.

## Testes e CI

Testes unitários com Vitest (`yarn test`). O workflow [`.github/workflows/ci.yml`](.github/workflows/ci.yml) executa `lint`, `test` e `build` em push/PR.

Sem `UPSTASH_*`, o rate limit usa memória (uma instância). Com Upstash, o limite é partilhado entre réplicas.
