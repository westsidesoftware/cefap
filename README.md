# CEFAP Ladies Circle

The digital platform of **CEFAP Ladies Circle**, a Cameroonian women's association founded in 2003: a bilingual public website, the API behind it, and the console the team uses to run it.

This repository is the entry point of the project. It holds no code of its own: it gathers the three repositories of the platform as git submodules, each pinned to its current `main`.

| Repository                                                                         | What it is                             | Stack                                                                    | Runs on            |
| ---------------------------------------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------ | ------------------ |
| [`cefap-web`](https://github.com/westsidesoftware/cefap-web)                       | Public website, French and English     | Astro, React islands, Tailwind CSS 4, TypeScript                         | Cloudflare Workers |
| [`cefap-backend`](https://github.com/westsidesoftware/cefap-backend)               | API of the site and of the console     | Fastify 5, TypeScript, Kysely, PostgreSQL 17, Redis 8 with BullMQ, Zod   | Railway (Docker)   |
| [`cefap-administration`](https://github.com/westsidesoftware/cefap-administration) | Administration console, for staff only | React 19, Vite, TypeScript, Tailwind CSS 4, TanStack Router, Query, Form | Cloudflare Pages   |

## How the parts fit together

```
        visitors                          staff
           |                                |
           v                                v
   cefapladiescircle.org        admin.cefapladiescircle.org
       (cefap-web)                (cefap-administration)
           |                                |
           +---------------+----------------+
                           v
              api.cefapladiescircle.org
                   (cefap-backend)
                    |           |
               PostgreSQL     Redis
```

- **cefap-web** is what the public sees: the association, its projects, its articles, donations and contact. It is rendered on demand in a Cloudflare Worker and cached at the edge, French first and English second, in two presentation modes (Clair and Immersion).
- **cefap-backend** owns the data and the rules. It is organised by business area (`content`, `projects`, `donations`, `grants`, `engagement`, `shop`, `notifications`, `iam`), each one layered into domain, application and infrastructure. Its routes are described in an `openapi.json` generated from the route schemas.
- **cefap-administration** is where the team publishes articles, runs projects, updates fundraising, reviews grant applications and answers messages. There is no public sign-up: accounts are created by an administrator. The interface is in French.

## Getting the code

```bash
git clone --recursive https://github.com/westsidesoftware/cefap.git
cd cefap
```

In a clone made without `--recursive`, run `git submodule update --init`.

## Running it locally

Requirements: Node 24, pnpm 10, and Docker for the backend. Each repository has its own README with the full instructions; the short version:

```bash
# Administration console: runs alone, on fake data (no backend needed)
cd cefap-administration && pnpm install && pnpm dev    # http://localhost:5180

# Public website
cd cefap-web && pnpm install && pnpm dev               # http://localhost:4330

# API
cd cefap-backend
cp .env.example .env && pnpm install
make docker.up && make db.migrate && make dev          # http://localhost:4100
```

The console is the quickest way in: the demonstration accounts are listed in its README.

## Quality

Each repository has one command, `pnpm gate`, that runs its checks (typecheck, lint, build, tests), and the same checks run in CI on every pull request.

- **cefap-web**: unit tests with Vitest, end-to-end tests with Playwright on the built Worker (every page in both languages, security headers, accessibility of the navigation).
- **cefap-backend**: unit tests with coverage, integration tests on real PostgreSQL and Redis through Testcontainers, and a check that `openapi.json` matches the routes.
- **cefap-administration**: unit and component tests with Vitest, Storybook with accessibility checks, end-to-end tests with Playwright.

Commits follow the Conventional Commits format in all three.

## Where to look first

- The conventions and architecture of each repository: its `CLAUDE.md` and `README.md`.
- The business rules: `cefap-backend/src/<area>/domain`.
- The API contract: `cefap-backend/openapi.json`.
- The screens of the console: `cefap-administration/src/features`.
- The pages of the site: `cefap-web/src/pages`.

The READMEs mention `../cefap-documentation`: the specifications are kept in a separate repository that is not public.

## License

[MIT](LICENSE), copyright WestSide Software. The license covers the source code. The name, logo, photographs and texts of CEFAP Ladies Circle are not covered by it and stay the property of the association.

Each repository carries the same license file.
