# FasonTakip — Production tracking for textile workshops

> Mobile app + web admin that replaces WhatsApp messages and paper sheets between **cutting houses** and **sewing houses**. In production.

**Status:** live · **Role:** sole developer (design, mobile, web, backend, CI/CD) · **Stack:** Flutter · Next.js · Supabase (Postgres, RLS, Edge Functions) · Firebase · GitHub Actions

*This is a case study. The source code is private; no customer data or screenshots are shown here.*

## At a glance

| | |
|---|---|
| Users | 35 |
| Platforms | iOS, Android, web admin |

## The problem

A cutting house cuts a garment model and sends it to a sewing house. For every colour of every model, someone has to know whether it is in sewing, handwork, ironing, ready or shipped. In practice that information lived in phone calls, WhatsApp messages and paper "kartela" sheets, so it got lost, arrived late or was misread.

## The solution

One shared database and two clients:

- **Mobile app (Flutter).** Cutting houses create models, define colours and sizes and set urgency. Sewing houses update production status per colour. Staff accounts work under their owner's permissions. Push notifications announce status changes.
- **Kartela AI parse.** Photograph a paper kartela (the production sheet) and the app pre-fills model name, code, sizes and quantities, using Gemini 3.8 Flash behind an Edge Function.
- **Web admin (Next.js).** User and role management, partnerships between cutting and sewing houses, finance and subscription views, audit logs.

## Architecture

```mermaid
flowchart LR
  subgraph Clients
    M["Flutter app<br/>iOS · Android"]
    A["Next.js admin<br/>web"]
  end
  subgraph Supabase
    AU[Auth / JWT]
    DB[("PostgreSQL<br/>+ RLS policies")]
    ST[Storage]
    EF["Edge Functions<br/>parse-kartela · invites<br/>account deletion · notifications"]
  end
  M -->|anon key + user JWT| AU
  M --> DB
  M --> ST
  M --> EF
  A -->|"anon key + service role<br/>(server only)"| DB
  EF -->|vision model| AI[(LLM API)]
  EF -->|FCM| F[Firebase Cloud Messaging]
  F --> M
  GH["GitHub Actions<br/>lint · migrate · deploy"] --> Supabase
```

The two clients never call each other. Both talk to the same Supabase project, so the schema is the contract.

## Technical decisions

**Supabase instead of a custom backend.** Auth, Postgres and storage come ready-made, which let one developer ship mobile, web and backend. Business rules live in SQL (RLS, RPCs) and a handful of Edge Functions rather than in a server I would have to operate.

**Authorization in the database, not just the app.** Eight roles (admin, owner, manager and staff on each side of the partnership) are enforced with Row Level Security. The app mirrors the rules for UX, but RLS is the actual guarantee. When list queries slowed down I rewrote the SELECT policies and added indexes (see the migration history), keeping the same access rules.

**Atomic writes through RPCs.** Creating a model touches several tables (colours, sizes, entries). It goes through a Postgres function so it either fully succeeds or fully fails.

**Service role isolated to the server.** The admin panel uses the service-role key only in Next.js route handlers, behind an admin check. It never reaches the browser or the mobile app.

**AI behind guardrails.** The kartela parser (Gemini 3.8 Flash) validates the model's output against a schema, has a timeout and retry, and a per-user hourly rate limit, so a bad response or a runaway client cannot break the form or the bill.

**Reliable notifications.** Notification events are queued in Postgres and drained by an Edge Function that sends via FCM. Failed events are retried up to five times, and events that give up are logged once as dead letters instead of failing silently.

**Migrations as code, CI/CD.** ~60 SQL migrations are linted and tested on a local Supabase in CI, and deployed automatically on merge to `main`. The admin panel has lint and build checks plus a deploy pipeline.

## What I'd do next

- **Solo mode:** today every account has a role in the cutting–sewing flow. Solo mode would let a workshop track its own work without a partner, with a few different views of the same data.
- Publish a small, generic Supabase RLS + Flutter starter extracted from the patterns above.

## Contact

[Portfolio](https://talatozdemir.vercel.app) · [LinkedIn](https://www.linkedin.com/in/talat-%C3%B6zdemir/) · [talat.developer00@gmail.com](mailto:talat.developer00@gmail.com)
