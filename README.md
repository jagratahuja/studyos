# StudyOS

StudyOS is a personal study log and analytics dashboard. It tracks time, planned work and self-reported focus so you can review how a study session went.

[Open the hosted dashboard](https://studyos-jagratahuja.vercel.app/)

## What it does

- Start a timed session with pause and resume controls, or enter a completed session manually.
- Record a subject, focus rating, and planned and completed tasks.
- Review time and session totals, subject and focus breakdowns, and filterable session history.
- Manage the subject list and remove logged sessions.

## Architecture

| Layer | Implementation |
| --- | --- |
| App | Next.js App Router, React, TypeScript and Tailwind CSS |
| Analytics | Recharts for charts, with aggregates calculated from stored sessions |
| Data | Supabase browser and server clients backed by PostgreSQL |
| Schema | [SQL setup script](scripts/001_create_tables.sql) for subjects, study sessions and starter subjects |

Server pages read session and subject data. Client screens submit entries or update subjects through Supabase. The study form computes efficiency as the rounded percentage of planned tasks completed, or zero when no tasks are planned. That score is a task-completion measure.

## Run locally

Use Node.js 20.9 or later, pnpm and a Supabase project for development. Run the [schema script](scripts/001_create_tables.sql) in that project's SQL editor. Create `.env.local` in the repository root with your project's URL and browser-safe anon key.

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-public-anon-key
```

```bash
pnpm install --frozen-lockfile
pnpm dev
```

Open `http://localhost:3000`. Use the Study page to log an entry, then review it in History or Analytics. Run `pnpm build` to build the app.

## Status and limitations

StudyOS is a personal-use prototype. The repository schema has no per-user ownership fields or row-level access policies. Use disposable data and your own development project until authenticated ownership and access policies are in place. Focus scores are self-reported. The dashboard derives duration from saved start and end times, which can include pauses.

## Author and license

Jagrat Ahuja. The app uses Supabase, Recharts and third-party UI primitives. [MIT license](LICENSE).
