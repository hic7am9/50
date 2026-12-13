# Project memory

## Product intent & audience

- App is an Arabic-language rental/property management system (Vite + React + Supabase) for managing apartments, bookings, guest archives, staff, and administration.
- Features confirmed in codebase: chat (in-app messaging), calendar with iCal sync/export, reports, worker (staff) page, admin dashboard, voice calls, notifications.
- Audience: property owners/managers and staff; UI is RTL/Arabic-facing.

## Brand personality & voice

- Arabic-language product; responses and UI copy in Arabic per user's usage.

## Visual design & UX direction

- Stack per `.bolt/prompt`: JSX, Tailwind, lucide-react icons (used for logos), `@/` path alias to `src/`.
- Data layer is Supabase (client-side), with Supabase Edge Functions for cloud tasks.

## Decisions, constraints & rationale

- Source of truth imported from GitHub repo `hic7am9/49`; Git unavailable in this environment, so future imports use zip download.
- Supabase migrations are fully applied (all tables exist): profiles, apartments, bookings, guest archive, teams, chat, voice calls, notifications; no re-setup needed.
- Three Supabase Edge Functions deployed: iCal calendar sync/export (×2) and email invitations.
- Type-check and production build pass with no errors; treat these as the verification gate after changes.
- Authentication uses Supabase auth; any credentials/tokens must stay in secure storage/env vars, never in memory or code.

## Open questions & assumptions

- Assumed database schema is final and matches migrations; confirm before any destructive schema changes.
- Deployed edge functions were done in this environment; redeployment may be needed on future sessions if functions are missing.