# Ubumwe — Phase 1 Design Spec
**Date:** 2026-06-15  
**Scope:** Foundation, branding, OTP auth, member management  
**Branch:** `feature/phase1-foundation`

---

## Clarifications captured

| Item | Decision |
|------|----------|
| Git author email | `tuyisengeauris@gmail.com` |
| Railway PostgreSQL | Not yet set up — setup guide included in plan |
| Africa's Talking | Not yet set up — signup guide + `DEV_OTP_BYPASS=true` dev mode |
| Vercel | Not yet set up — Vercel connection guide included in plan |
| Execution strategy | Option A: vertical slices in spec order |

---

## Architecture

**Framework:** Next.js 14 App Router, TypeScript strict mode, zero `any`.  
**Database:** PostgreSQL on Railway via Prisma ORM.  
**Auth:** NextAuth v5 Credentials provider — phone OTP only, no email/password.  
**Styling:** Tailwind CSS extended with 5-color brand palette; Plus Jakarta Sans font.  
**i18n:** next-intl, Kinyarwanda default, English toggle.  
**SMS:** Africa's Talking Node.js SDK; dev bypass when `DEV_OTP_BYPASS=true`.

---

## Infrastructure setup order

1. Git: `develop` branch from `main`, then `feature/phase1-foundation` from `develop`
2. Next.js scaffold with all deps
3. Tailwind brand config + global styles + font
4. Copy logo to `public/logo.png`, generate `public/favicon.ico`
5. Railway: create project → add PostgreSQL plugin → copy `DATABASE_URL`
6. Prisma: full schema → `migrate dev --name init` → seed 25 members
7. NextAuth v5 + OTP auth flow (AT sandbox or dev bypass)
8. Navbar, BottomNav, Sidebar layout components
9. Dashboard layout wrapper
10. Member CRUD (list, search, new, detail)
11. next-intl messages (rw.json + en.json)
12. Vercel: connect repo → set env vars → first deploy
13. TypeScript + ESLint clean pass
14. PR: `feature/phase1-foundation` → `develop`

---

## Authentication

- Phone normalized to `+250XXXXXXXXX` on input
- OTP: 6-digit random, saved to `OTPToken`, expires 10 min
- Rate limit: max 3 OTP requests per phone per 15 min (DB count)
- Dev bypass: `DEV_OTP_BYPASS=true` → always accept `123456`, skip AT call
- Production: always calls AT SMS API
- NextAuth session payload: `userId`, `cooperativeId`, `role`, `fullName`
- Every API route: `const session = await auth(); if (!session) return 401`
- All DB queries scoped to `session.user.cooperativeId`

---

## Member management

- `memberCode` generated server-side: first 3 chars of cooperative name (uppercase) + 4-digit sequence (e.g. `UMU0001`)
- No hard deletes — `isActive: false` only
- Search: `fullName` and `memberCode`, case-insensitive, max 10 results, DB-side
- Financial amounts: Prisma `Decimal` always, never JS `number`
- Confirmation banner: full-width green, 3-second auto-redirect

---

## UI / Branding

- Server Components by default; `'use client'` only for forms and interactive elements
- Navbar: 56px fixed, `brand-green-500` bg, logo + wordmark left, cooperative/user info right
- BottomNav: mobile-only (`md:hidden`), 5 tabs, active tab `brand-orange-500`
- Sidebar: desktop-only (`hidden md:flex`), `brand-green-50` bg, same 5 nav items
- All strings via `next-intl` — zero hardcoded UI text
- Kinyarwanda is the default locale

---

## Deliverables checklist

- [ ] Logo in navbar and as favicon
- [ ] Brand colors applied — no default Tailwind blues
- [ ] OTP login works (dev bypass or real AT)
- [ ] Member registration, list, search, detail
- [ ] All strings in Kinyarwanda with English toggle
- [ ] Seed: 1 cooperative, 1 secretary, 25 members, 1 active season
- [ ] `npx tsc --noEmit` — zero errors
- [ ] `npx eslint . --ext .ts,.tsx` — zero errors
- [ ] Deployed on Vercel, DB on Railway
- [ ] PR open: `feature/phase1-foundation` → `develop`
