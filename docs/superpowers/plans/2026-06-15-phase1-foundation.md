# Ubumwe Phase 1 — Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Scaffold a branded Next.js 14 app with phone-OTP auth and full member management, deployed on Vercel with Railway PostgreSQL.

**Architecture:** Vertical slices — each feature is wired end-to-end before moving on. Server Components by default; `'use client'` only for interactive forms. All DB queries scoped to `session.user.cooperativeId`. OTP has a dev bypass (`DEV_OTP_BYPASS=true` → always accept `123456`).

**Tech Stack:** Next.js 14 App Router · TypeScript strict · Prisma + PostgreSQL · NextAuth v5 · Tailwind CSS (brand palette) · next-intl · Africa's Talking Node SDK · shadcn/ui (Button, Input, Select, Dialog, Table, Badge, Toast) · Plus Jakarta Sans

---

## File Map

```
ubumwe/
├── app/
│   ├── layout.tsx                          MODIFY — root layout, font, metadata
│   ├── page.tsx                            CREATE — public landing (placeholder)
│   ├── globals.css                         MODIFY — import font, base styles
│   ├── (auth)/
│   │   ├── login/page.tsx                  CREATE — phone input + send OTP
│   │   └── verify/page.tsx                 CREATE — 6-digit OTP entry
│   ├── (dashboard)/
│   │   ├── layout.tsx                      CREATE — Navbar + Sidebar + BottomNav wrapper
│   │   ├── page.tsx                        CREATE — dashboard home (stats placeholder)
│   │   └── members/
│   │       ├── page.tsx                    CREATE — member list + search
│   │       ├── new/page.tsx                CREATE — member registration form
│   │       └── [id]/page.tsx               CREATE — member detail
│   └── api/
│       ├── auth/
│       │   ├── [...nextauth]/route.ts      CREATE — NextAuth handler
│       │   ├── send-otp/route.ts           CREATE — generate & SMS OTP
│       │   └── verify-otp/route.ts         CREATE — validate OTP, create session
│       └── members/
│           ├── route.ts                    CREATE — POST create, GET list
│           ├── [id]/route.ts               CREATE — GET detail, PATCH update
│           └── search/route.ts             CREATE — GET search
├── components/
│   └── layout/
│       ├── Navbar.tsx                      CREATE
│       ├── BottomNav.tsx                   CREATE
│       └── Sidebar.tsx                     CREATE
├── lib/
│   ├── prisma.ts                           CREATE — singleton client
│   ├── auth.ts                             CREATE — NextAuth config
│   ├── africastalking.ts                   CREATE — AT client + SMS helper
│   ├── validations.ts                      CREATE — Zod schemas
│   └── utils.ts                            CREATE — phone normalize, memberCode gen
├── prisma/
│   ├── schema.prisma                       CREATE — full schema
│   └── seed.ts                             CREATE — cooperative + 25 members
├── messages/
│   ├── rw.json                             CREATE — Kinyarwanda strings
│   └── en.json                             CREATE — English strings
├── types/
│   └── index.ts                            CREATE — shared TS interfaces
├── public/
│   ├── logo.png                            COPY from source
│   └── favicon.ico                         GENERATE from logo
├── __tests__/
│   ├── api/send-otp.test.ts                CREATE
│   ├── api/verify-otp.test.ts              CREATE
│   └── api/members.test.ts                 CREATE
├── tailwind.config.ts                      MODIFY — brand palette + font
├── next.config.ts                          MODIFY — next-intl plugin
├── .env.example                            CREATE
├── .env.local                              CREATE (not committed)
└── vercel.json                             CREATE — cron placeholder
```

---

## Task 1: Git identity and branch setup

**Files:** none (git config only)

- [ ] **Step 1: Configure git identity**

```powershell
cd "C:\Users\user\OneDrive\Documents\Projects\Web\ubumwe"
git config user.name "tuyisengeaurele"
git config user.email "tuyisengeauris@gmail.com"
```

- [ ] **Step 2: Create develop branch and push**

```powershell
git checkout -b develop
git push -u origin develop
```

Expected: `Branch 'develop' set up to track remote branch 'develop' from 'origin'.`

- [ ] **Step 3: Create feature branch**

```powershell
git checkout -b feature/phase1-foundation
```

Expected: `Switched to a new branch 'feature/phase1-foundation'`

---

## Task 2: Scaffold Next.js project

**Files:** `package.json`, `tsconfig.json`, `tailwind.config.ts`, `next.config.ts`, `postcss.config.mjs`

- [ ] **Step 1: Initialize Next.js app**

Run in `C:\Users\user\OneDrive\Documents\Projects\Web\ubumwe`:

```powershell
npx create-next-app@latest . --typescript --tailwind --eslint --app --import-alias="@/*" --no-git
```

When prompted:
- Would you like to use src/ directory? **No**
- (All other prompts: accept defaults)

- [ ] **Step 2: Install all project dependencies**

```powershell
npm install prisma @prisma/client next-auth@beta @auth/prisma-adapter africastalking next-intl zod react-hook-form @hookform/resolvers date-fns
npm install -D @types/node jest @testing-library/react @testing-library/jest-dom jest-environment-jsdom @types/jest ts-jest
npm install sharp
```

- [ ] **Step 3: Verify TypeScript compiles**

```powershell
npx tsc --noEmit
```

Expected: no output (zero errors)

- [ ] **Step 4: Commit scaffold**

```powershell
git add .
git commit -m "chore: scaffold Next.js 14 with TypeScript and Tailwind"
```

---

## Task 3: Tailwind brand palette and global styles

**Files:** `tailwind.config.ts`, `app/globals.css`

- [ ] **Step 1: Replace tailwind.config.ts**

```typescript
// tailwind.config.ts
import type { Config } from 'tailwindcss'

const config: Config = {
  content: [
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    './app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      fontFamily: {
        sans: ['Plus Jakarta Sans', 'sans-serif'],
      },
      colors: {
        brand: {
          green: {
            50:  '#E8F5EE',
            100: '#C3E4CF',
            200: '#9DD3B0',
            300: '#4DAD6E',
            400: '#1A8040',
            500: '#005424',
            600: '#004820',
            700: '#003818',
            800: '#002810',
            900: '#001208',
          },
          orange: {
            50:  '#FFF3E0',
            100: '#FFE0B2',
            200: '#FFCC80',
            300: '#FFB74D',
            400: '#FFA726',
            500: '#FC8400',
            600: '#E07600',
            700: '#C46800',
            800: '#A85A00',
            900: '#8C4C00',
          },
          blue: {
            50:  '#E3F4FC',
            100: '#BAE3F7',
            200: '#8DD0F2',
            300: '#5BBDEC',
            400: '#2AAAE6',
            500: '#0084CC',
            600: '#0076B8',
            700: '#0064A0',
            800: '#005288',
            900: '#003E6E',
          },
          leaf: {
            50:  '#F0F9E8',
            100: '#D4EFBA',
            200: '#B4E38A',
            300: '#8DD458',
            400: '#6CC42A',
            500: '#489C0C',
            600: '#3C8808',
            700: '#2E7006',
            800: '#205804',
            900: '#144002',
          },
          gold: {
            50:  '#FFFDE7',
            100: '#FFF9C4',
            200: '#FFF590',
            300: '#FFEE58',
            400: '#FFE226',
            500: '#FCC000',
            600: '#E0A800',
            700: '#C49000',
            800: '#A87800',
            900: '#8C6000',
          },
        },
      },
    },
  },
  plugins: [],
}

export default config
```

- [ ] **Step 2: Replace app/globals.css**

```css
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap');
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  body {
    color: #1a1a1a;
    background-color: #ffffff;
  }
  h1, h2, h3, h4, h5, h6 {
    color: #005424;
  }
}
```

- [ ] **Step 3: Commit**

```powershell
git add tailwind.config.ts app/globals.css
git commit -m "chore(branding): add brand color palette and Plus Jakarta Sans font"
```

---

## Task 4: Logo and favicon

**Files:** `public/logo.png`, `public/favicon.ico`, `scripts/generate-favicon.mjs`

- [ ] **Step 1: Copy logo to public/**

```powershell
Copy-Item "C:\Users\user\OneDrive\Documents\Projects\Web\ubumwe\ubumwe logo.png" -Destination "C:\Users\user\OneDrive\Documents\Projects\Web\ubumwe\public\logo.png"
```

- [ ] **Step 2: Create favicon generation script**

Create `scripts/generate-favicon.mjs`:

```javascript
// scripts/generate-favicon.mjs
import sharp from 'sharp'
import { readFileSync, writeFileSync } from 'fs'
import { join, dirname } from 'path'
import { fileURLToPath } from 'url'

const __dirname = dirname(fileURLToPath(import.meta.url))
const root = join(__dirname, '..')

const input = join(root, 'public', 'logo.png')
const output = join(root, 'public', 'favicon.ico')

// sharp outputs PNG; browsers read it fine as .ico
await sharp(input)
  .resize(32, 32, { fit: 'contain', background: { r: 0, g: 84, b: 36, alpha: 1 } })
  .png()
  .toFile(output)

console.log('favicon.ico generated at public/favicon.ico')
```

- [ ] **Step 3: Generate favicon**

```powershell
node scripts/generate-favicon.mjs
```

Expected: `favicon.ico generated at public/favicon.ico`

- [ ] **Step 4: Commit logo assets**

```powershell
git add public/logo.png public/favicon.ico scripts/generate-favicon.mjs
git commit -m "chore(branding): add logo and favicon"
```

---

## Task 5: Environment files and .gitignore

**Files:** `.env.example`, `.env.local`, `.gitignore`

- [ ] **Step 1: Verify .gitignore covers secrets**

Open `.gitignore` and confirm these lines exist (add if missing):

```
.env
.env.local
.env*.local
node_modules/
.next/
```

- [ ] **Step 2: Create .env.example**

```bash
# .env.example
DATABASE_URL=postgresql://user:password@host:port/ubumwe
NEXTAUTH_SECRET=generate_with_openssl_rand_base64_32
NEXTAUTH_URL=http://localhost:3000
AT_API_KEY=your_africastalking_api_key
AT_USERNAME=sandbox
AT_SENDER_ID=Ubumwe
CRON_SECRET=generate_random_string_for_cron_protection
DEV_OTP_BYPASS=true
```

- [ ] **Step 3: Create .env.local for development**

```bash
# .env.local  — DO NOT COMMIT
DATABASE_URL=          # fill in after Railway setup (Task 8)
NEXTAUTH_SECRET=dev-secret-change-in-production
NEXTAUTH_URL=http://localhost:3000
AT_API_KEY=            # fill in after AT setup (Task 10)
AT_USERNAME=sandbox
AT_SENDER_ID=Ubumwe
CRON_SECRET=dev-cron-secret
DEV_OTP_BYPASS=true
```

- [ ] **Step 4: Commit .env.example only**

```powershell
git add .env.example .gitignore
git commit -m "chore: add environment variable template and verify gitignore"
```

---

## Task 6: Railway PostgreSQL setup (manual — no code)

**You must complete this before running Prisma migrations.**

- [ ] **Step 1: Create Railway account**

Go to https://railway.app and sign up (free tier works for development).

- [ ] **Step 2: Create new project**

Click **New Project** → **Empty Project**. Name it `ubumwe`.

- [ ] **Step 3: Add PostgreSQL**

Inside the project, click **+ New** → **Database** → **Add PostgreSQL**.

Railway provisions a PostgreSQL instance automatically.

- [ ] **Step 4: Copy DATABASE_URL**

Click the PostgreSQL service → **Variables** tab → copy the `DATABASE_URL` value.

It looks like: `postgresql://postgres:XXXX@monorail.proxy.rlwy.net:XXXXX/railway`

- [ ] **Step 5: Paste into .env.local**

Open `.env.local` and fill in:

```
DATABASE_URL=postgresql://postgres:XXXX@monorail.proxy.rlwy.net:XXXXX/railway
```

---

## Task 7: Prisma schema and types

**Files:** `prisma/schema.prisma`, `types/index.ts`, `lib/prisma.ts`

- [ ] **Step 1: Initialize Prisma**

```powershell
npx prisma init --datasource-provider postgresql
```

- [ ] **Step 2: Replace prisma/schema.prisma with full schema**

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model Cooperative {
  id               String               @id @default(cuid())
  name             String
  district         String
  sector           String
  cell             String
  registrationNo   String?
  partnerNgo       String?
  cropTypes        String[]
  isActive         Boolean              @default(true)
  createdAt        DateTime             @default(now())
  members          Member[]
  seasons          Season[]
  users            User[]
  inputItems       InputItem[]
  ngoOfficers      CooperativeOfficer[]
}

model User {
  id                  String               @id @default(cuid())
  phoneNumber         String               @unique
  fullName            String
  role                UserRole             @default(SECRETARY)
  cooperative         Cooperative?         @relation(fields: [cooperativeId], references: [id])
  cooperativeId       String?
  isActive            Boolean              @default(true)
  createdAt           DateTime             @default(now())
  otpTokens           OTPToken[]
  produceEntries      ProduceEntry[]
  creditDisbursements InputCredit[]
  repayments          Repayment[]
  activityLogs        ActivityLog[]
  managedCoops        CooperativeOfficer[]
  accounts            Account[]
  sessions            Session[]
}

model CooperativeOfficer {
  id            String      @id @default(cuid())
  user          User        @relation(fields: [userId], references: [id])
  userId        String
  cooperative   Cooperative @relation(fields: [cooperativeId], references: [id])
  cooperativeId String
  assignedAt    DateTime    @default(now())
  @@unique([userId, cooperativeId])
}

model OTPToken {
  id        String   @id @default(cuid())
  user      User     @relation(fields: [userId], references: [id])
  userId    String
  token     String
  expiresAt DateTime
  used      Boolean  @default(false)
  createdAt DateTime @default(now())
}

model Member {
  id             String        @id @default(cuid())
  cooperative    Cooperative   @relation(fields: [cooperativeId], references: [id])
  cooperativeId  String
  memberCode     String        @unique
  fullName       String
  nationalId     String
  phoneNumber    String
  village        String
  sharesOwned    Decimal       @default(0)
  joinDate       DateTime      @default(now())
  isActive       Boolean       @default(true)
  lastReminderAt DateTime?
  createdAt      DateTime      @default(now())
  produceEntries ProduceEntry[]
  inputCredits   InputCredit[]
  ussdSessions   USSDSession[]
  @@index([cooperativeId])
  @@index([memberCode])
  @@index([phoneNumber])
}

model Season {
  id             String        @id @default(cuid())
  cooperative    Cooperative   @relation(fields: [cooperativeId], references: [id])
  cooperativeId  String
  name           String
  cropType       String
  pricePerKg     Decimal
  startDate      DateTime
  endDate        DateTime?
  status         SeasonStatus  @default(ACTIVE)
  createdAt      DateTime      @default(now())
  produceEntries ProduceEntry[]
  inputCredits   InputCredit[]
  @@index([cooperativeId, status])
}

model ProduceEntry {
  id           String   @id @default(cuid())
  member       Member   @relation(fields: [memberId], references: [id])
  memberId     String
  season       Season   @relation(fields: [seasonId], references: [id])
  seasonId     String
  weightKg     Decimal
  grade        Grade    @default(UNGRADED)
  notes        String?
  recordedAt   DateTime @default(now())
  recordedBy   User     @relation(fields: [recordedById], references: [id])
  recordedById String
  @@index([memberId])
  @@index([seasonId])
}

model InputItem {
  id            String        @id @default(cuid())
  cooperative   Cooperative   @relation(fields: [cooperativeId], references: [id])
  cooperativeId String
  name          String
  unit          String
  unitValue     Decimal
  isActive      Boolean       @default(true)
  credits       InputCredit[]
}

model InputCredit {
  id            String      @id @default(cuid())
  member        Member      @relation(fields: [memberId], references: [id])
  memberId      String
  season        Season      @relation(fields: [seasonId], references: [id])
  seasonId      String
  inputItem     InputItem   @relation(fields: [inputItemId], references: [id])
  inputItemId   String
  quantity      Decimal
  totalValue    Decimal
  dateDisbursed DateTime    @default(now())
  disbursedBy   User        @relation(fields: [disbursedById], references: [id])
  disbursedById String
  notes         String?
  repayments    Repayment[]
  @@index([memberId])
  @@index([seasonId])
}

model Repayment {
  id            String        @id @default(cuid())
  inputCredit   InputCredit   @relation(fields: [inputCreditId], references: [id])
  inputCreditId String
  amount        Decimal
  datePaid      DateTime      @default(now())
  method        PaymentMethod @default(CASH)
  receivedBy    User          @relation(fields: [receivedById], references: [id])
  receivedById  String
  notes         String?
}

model USSDSession {
  id          String   @id @default(cuid())
  sessionId   String   @unique
  phoneNumber String
  member      Member?  @relation(fields: [memberId], references: [id])
  memberId    String?
  state       String
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}

model ActivityLog {
  id          String       @id @default(cuid())
  user        User         @relation(fields: [userId], references: [id])
  userId      String
  action      ActivityType
  description String
  entityType  String?
  entityId    String?
  createdAt   DateTime     @default(now())
  @@index([userId])
  @@index([createdAt])
}

model Account {
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String? @db.Text
  access_token      String? @db.Text
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String? @db.Text
  session_state     String?
  user              User    @relation(fields: [userId], references: [id], onDelete: Cascade)
  @@unique([provider, providerAccountId])
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model VerificationToken {
  identifier String
  token      String   @unique
  expires    DateTime
  @@unique([identifier, token])
}

enum UserRole      { SECRETARY NGO_OFFICER ADMIN }
enum SeasonStatus  { ACTIVE CLOSED }
enum Grade         { A B C UNGRADED }
enum PaymentMethod { CASH MOMO }
enum ActivityType  {
  MEMBER_REGISTERED
  PRODUCE_RECORDED
  CREDIT_DISBURSED
  REPAYMENT_RECEIVED
  SEASON_OPENED
  SEASON_CLOSED
  SMS_SENT
}
```

- [ ] **Step 3: Create lib/prisma.ts**

```typescript
// lib/prisma.ts
import { PrismaClient } from '@prisma/client'

const globalForPrisma = globalThis as unknown as { prisma: PrismaClient }

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === 'development' ? ['query', 'error', 'warn'] : ['error'],
  })

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma
```

- [ ] **Step 4: Create types/index.ts**

```typescript
// types/index.ts
import type { User, Member, Cooperative, Season, UserRole } from '@prisma/client'

export type SafeUser = Omit<User, 'otpTokens' | 'accounts' | 'sessions'>

export type MemberWithCooperative = Member & {
  cooperative: Cooperative
}

export interface SessionUser {
  id: string
  phoneNumber: string
  fullName: string
  role: UserRole
  cooperativeId: string | null
  cooperativeName?: string
}

export interface OTPRequest {
  phoneNumber: string
}

export interface OTPVerifyRequest {
  phoneNumber: string
  otp: string
}

export interface MemberCreateInput {
  fullName: string
  nationalId: string
  phoneNumber: string
  village: string
  sharesOwned?: number
}

export interface PaginatedResponse<T> {
  data: T[]
  total: number
  page: number
  pageSize: number
  totalPages: number
}
```

- [ ] **Step 5: Generate Prisma client**

```powershell
npx prisma generate
```

Expected: `✔ Generated Prisma Client`

- [ ] **Step 6: Commit schema and types**

```powershell
git add prisma/schema.prisma lib/prisma.ts types/index.ts
git commit -m "chore(db): add full Prisma schema and client singleton"
```

---

## Task 8: Database migration and seed data

**Files:** `prisma/seed.ts`, `package.json` (add seed script)

- [ ] **Step 1: Run initial migration**

```powershell
npx prisma migrate dev --name init
```

Expected: `✔ Your database is now in sync with your schema.`

If this errors with connection refused, double-check `DATABASE_URL` in `.env.local`.

- [ ] **Step 2: Create prisma/seed.ts**

```typescript
// prisma/seed.ts
import { PrismaClient, UserRole } from '@prisma/client'

const prisma = new PrismaClient()

async function main() {
  // Cooperative
  const cooperative = await prisma.cooperative.upsert({
    where: { id: 'coop-nyamagabe-01' },
    update: {},
    create: {
      id: 'coop-nyamagabe-01',
      name: 'Umuryango wa Nyamagabe',
      district: 'Nyamagabe',
      sector: 'Gasaka',
      cell: 'Murambi',
      cropTypes: ['Ibigori', 'Ibiryo', 'Ibirayi'],
    },
  })

  // Secretary user
  const secretary = await prisma.user.upsert({
    where: { phoneNumber: '+250780000000' },
    update: {},
    create: {
      phoneNumber: '+250780000000',
      fullName: 'Uwimana Marie',
      role: UserRole.SECRETARY,
      cooperativeId: cooperative.id,
    },
  })

  // Active season
  await prisma.season.upsert({
    where: { id: 'season-ikindi-2025' },
    update: {},
    create: {
      id: 'season-ikindi-2025',
      cooperativeId: cooperative.id,
      name: 'Ikindi 2025',
      cropType: 'Ibigori',
      pricePerKg: 350,
      startDate: new Date('2025-03-01'),
      status: 'ACTIVE',
    },
  })

  // 25 members
  const memberData = [
    { name: 'Hakizimana Jean', id: '1198780123456789', phone: '+250788100001', village: 'Gasaka' },
    { name: 'Mukamana Alice', id: '1199780234567890', phone: '+250788100002', village: 'Murambi' },
    { name: 'Nzeyimana Pierre', id: '1197780345678901', phone: '+250788100003', village: 'Kibumbwe' },
    { name: 'Uwimana Grace', id: '1198780456789012', phone: '+250788100004', village: 'Gasaka' },
    { name: 'Bizimana Théophile', id: '1199780567890123', phone: '+250788100005', village: 'Murambi' },
    { name: 'Mukamurenzi Josephine', id: '1197780678901234', phone: '+250788100006', village: 'Kibilizi' },
    { name: 'Habyarimana Eric', id: '1198780789012345', phone: '+250788100007', village: 'Gasaka' },
    { name: 'Nyiransabimana Rose', id: '1199780890123456', phone: '+250788100008', village: 'Kibumbwe' },
    { name: 'Tuyishimire Alexis', id: '1197780901234567', phone: '+250788100009', village: 'Murambi' },
    { name: 'Mukasine Chantal', id: '1198780012345678', phone: '+250788100010', village: 'Kibilizi' },
    { name: 'Ndayishimiye Faustin', id: '1199780123456781', phone: '+250788100011', village: 'Gasaka' },
    { name: 'Uwanyirigira Beatrice', id: '1197780234567892', phone: '+250788100012', village: 'Murambi' },
    { name: 'Habimana Innocent', id: '1198780345678903', phone: '+250788100013', village: 'Kibumbwe' },
    { name: 'Mukankusi Marguerite', id: '1199780456789014', phone: '+250788100014', village: 'Kibilizi' },
    { name: 'Niyonkuru Emmanuel', id: '1197780567890125', phone: '+250788100015', village: 'Gasaka' },
    { name: 'Uwamariya Claudine', id: '1198780678901236', phone: '+250788100016', village: 'Murambi' },
    { name: 'Nshimiyimana Théodore', id: '1199780789012347', phone: '+250788100017', village: 'Kibumbwe' },
    { name: 'Mukaruziga Vestine', id: '1197780890123458', phone: '+250788100018', village: 'Kibilizi' },
    { name: 'Gahungu Sylvain', id: '1198780901234569', phone: '+250788100019', village: 'Gasaka' },
    { name: 'Nyirahabimana Odette', id: '1199780012345670', phone: '+250788100020', village: 'Murambi' },
    { name: 'Karangwa Boniface', id: '1197780123456791', phone: '+250788100021', village: 'Kibumbwe' },
    { name: 'Mukabagwiza Liberata', id: '1198780234567802', phone: '+250788100022', village: 'Kibilizi' },
    { name: 'Nsengimana Adalbert', id: '1199780345678913', phone: '+250788100023', village: 'Gasaka' },
    { name: 'Umurerwa Félicité', id: '1197780456789024', phone: '+250788100024', village: 'Murambi' },
    { name: 'Bizumuremyi Pascal', id: '1198780567890135', phone: '+250788100025', village: 'Kibumbwe' },
  ]

  const coopPrefix = 'UMU'
  for (let i = 0; i < memberData.length; i++) {
    const m = memberData[i]
    const memberCode = `${coopPrefix}${String(i + 1).padStart(4, '0')}`
    await prisma.member.upsert({
      where: { memberCode },
      update: {},
      create: {
        cooperativeId: cooperative.id,
        memberCode,
        fullName: m.name,
        nationalId: m.id,
        phoneNumber: m.phone,
        village: m.village,
        sharesOwned: Math.floor(Math.random() * 50 + 5),
      },
    })
  }

  console.log(`✔ Seeded: 1 cooperative, 1 secretary, 25 members, 1 active season`)
  console.log(`Secretary login phone: +250780000000  OTP in dev: 123456`)
}

main()
  .catch((e) => { console.error(e); process.exit(1) })
  .finally(() => prisma.$disconnect())
```

- [ ] **Step 3: Add seed script to package.json**

In `package.json`, add under `"scripts"`:

```json
"db:seed": "ts-node --compiler-options {\"module\":\"CommonJS\"} prisma/seed.ts"
```

Also add this at the top level of `package.json`:

```json
"prisma": {
  "seed": "ts-node --compiler-options {\"module\":\"CommonJS\"} prisma/seed.ts"
}
```

Install ts-node if not already present:

```powershell
npm install -D ts-node
```

- [ ] **Step 4: Run seed**

```powershell
npx prisma db seed
```

Expected: `✔ Seeded: 1 cooperative, 1 secretary, 25 members, 1 active season`

- [ ] **Step 5: Verify in Prisma Studio (optional)**

```powershell
npx prisma studio
```

Open http://localhost:5555, confirm Member table has 25 rows. Ctrl+C to close.

- [ ] **Step 6: Commit**

```powershell
git add prisma/seed.ts package.json
git commit -m "chore(db): add migration and seed data with 25 members"
```

---

## Task 9: Utility functions and validation schemas

**Files:** `lib/utils.ts`, `lib/validations.ts`

- [ ] **Step 1: Create lib/utils.ts**

```typescript
// lib/utils.ts
import { prisma } from '@/lib/prisma'

export function normalizePhone(phone: string): string {
  const digits = phone.replace(/\D/g, '')
  if (digits.startsWith('250') && digits.length === 12) return `+${digits}`
  if (digits.startsWith('07') && digits.length === 10) return `+250${digits.slice(1)}`
  if (digits.startsWith('7') && digits.length === 9) return `+250${digits}`
  return `+${digits}`
}

export function isRwandanPhone(phone: string): boolean {
  return /^\+2507[2-9]\d{7}$/.test(normalizePhone(phone))
}

export async function generateMemberCode(cooperativeId: string): Promise<string> {
  const cooperative = await prisma.cooperative.findUniqueOrThrow({
    where: { id: cooperativeId },
    select: { name: true },
  })
  const prefix = cooperative.name.replace(/\s+/g, '').toUpperCase().slice(0, 3)
  const count = await prisma.member.count({ where: { cooperativeId } })
  return `${prefix}${String(count + 1).padStart(4, '0')}`
}

export function formatRWF(amount: number | string): string {
  return `RWF ${Number(amount).toLocaleString('en-RW')}`
}
```

- [ ] **Step 2: Create lib/validations.ts**

```typescript
// lib/validations.ts
import { z } from 'zod'
import { isRwandanPhone, normalizePhone } from '@/lib/utils'

export const phoneSchema = z
  .string()
  .min(9, 'Nimero ya telefone igomba kugira imibare 9 nibura')
  .transform((v) => normalizePhone(v))
  .refine(isRwandanPhone, 'Nimero ya telefone ntabwo ari iya Rwanda')

export const otpSchema = z.object({
  phoneNumber: phoneSchema,
  otp: z.string().length(6, 'Kode igomba kugira imibare 6'),
})

export const sendOtpSchema = z.object({
  phoneNumber: phoneSchema,
})

export const memberCreateSchema = z.object({
  fullName: z.string().min(3, 'Izina rigomba kugira inyuguti 3 nibura'),
  nationalId: z.string().length(16, 'Indangamuntu igomba kugira imibare 16'),
  phoneNumber: phoneSchema,
  village: z.string().min(2, 'Akagari kagomba gujuza'),
  sharesOwned: z.coerce.number().min(0).default(0),
})

export const memberUpdateSchema = memberCreateSchema.partial().extend({
  isActive: z.boolean().optional(),
})
```

- [ ] **Step 3: Commit**

```powershell
git add lib/utils.ts lib/validations.ts
git commit -m "feat(auth): add phone normalization, member code gen, and Zod schemas"
```

---

## Task 10: Africa's Talking setup (manual) and client library

**Files:** `lib/africastalking.ts`

### Manual: Create Africa's Talking sandbox account

- [ ] **Step 1: Sign up**

Go to https://account.africastalking.com and create an account. Verify your email.

- [ ] **Step 2: Create sandbox app**

In the dashboard, go to **Sandbox** → **Create App**. Name it `ubumwe-sandbox`.

- [ ] **Step 3: Get API key**

Go to **API Key** → copy the key.

- [ ] **Step 4: Update .env.local**

```
AT_API_KEY=your_copied_api_key_here
AT_USERNAME=sandbox
AT_SENDER_ID=Ubumwe
```

### Code

- [ ] **Step 5: Create lib/africastalking.ts**

```typescript
// lib/africastalking.ts
import AfricasTalking from 'africastalking'

const at = AfricasTalking({
  apiKey: process.env.AT_API_KEY!,
  username: process.env.AT_USERNAME!,
})

const sms = at.SMS

export async function sendSMS(to: string, message: string): Promise<void> {
  if (process.env.DEV_OTP_BYPASS === 'true' && process.env.NODE_ENV !== 'production') {
    console.log(`[DEV SMS] To: ${to} | Message: ${message}`)
    return
  }
  try {
    await sms.send({
      to: [to],
      message,
      from: process.env.AT_SENDER_ID || 'Ubumwe',
    })
  } catch (error) {
    console.error('[AT SMS Error]', error)
    throw new Error('Gutuma ubutumwa byananiranye. Gerageza nanone.')
  }
}

export function generateOTP(): string {
  return String(Math.floor(100000 + Math.random() * 900000))
}
```

- [ ] **Step 6: Commit**

```powershell
git add lib/africastalking.ts
git commit -m "feat(auth): add Africa's Talking SMS client with dev bypass"
```

---

## Task 11: NextAuth v5 configuration

**Files:** `lib/auth.ts`, `app/api/auth/[...nextauth]/route.ts`

- [ ] **Step 1: Create lib/auth.ts**

```typescript
// lib/auth.ts
import NextAuth from 'next-auth'
import Credentials from 'next-auth/providers/credentials'
import { prisma } from '@/lib/prisma'
import type { SessionUser } from '@/types'

export const { handlers, signIn, signOut, auth } = NextAuth({
  session: { strategy: 'jwt' },
  pages: {
    signIn: '/login',
  },
  providers: [
    Credentials({
      name: 'OTP',
      credentials: {
        phoneNumber: { label: 'Phone', type: 'text' },
        otp: { label: 'OTP', type: 'text' },
      },
      async authorize(credentials) {
        const phone = credentials?.phoneNumber as string
        const otp = credentials?.otp as string
        if (!phone || !otp) return null

        // Dev bypass
        if (
          process.env.DEV_OTP_BYPASS === 'true' &&
          process.env.NODE_ENV !== 'production' &&
          otp === '123456'
        ) {
          const user = await prisma.user.findUnique({
            where: { phoneNumber: phone },
            include: { cooperative: { select: { name: true } } },
          })
          if (!user) return null
          return {
            id: user.id,
            phoneNumber: user.phoneNumber,
            fullName: user.fullName,
            role: user.role,
            cooperativeId: user.cooperativeId,
            cooperativeName: user.cooperative?.name,
          }
        }

        // Real OTP check
        const token = await prisma.oTPToken.findFirst({
          where: {
            user: { phoneNumber: phone },
            token: otp,
            used: false,
            expiresAt: { gt: new Date() },
          },
          include: { user: { include: { cooperative: { select: { name: true } } } } },
        })
        if (!token) return null

        await prisma.oTPToken.update({ where: { id: token.id }, data: { used: true } })

        return {
          id: token.user.id,
          phoneNumber: token.user.phoneNumber,
          fullName: token.user.fullName,
          role: token.user.role,
          cooperativeId: token.user.cooperativeId,
          cooperativeName: token.user.cooperative?.name,
        }
      },
    }),
  ],
  callbacks: {
    async jwt({ token, user }) {
      if (user) {
        const u = user as unknown as SessionUser & { cooperativeName?: string }
        token.id = u.id
        token.phoneNumber = u.phoneNumber
        token.fullName = u.fullName
        token.role = u.role
        token.cooperativeId = u.cooperativeId
        token.cooperativeName = u.cooperativeName
      }
      return token
    },
    async session({ session, token }) {
      session.user.id = token.id as string
      session.user.phoneNumber = token.phoneNumber as string
      session.user.fullName = token.fullName as string
      session.user.role = token.role as string
      session.user.cooperativeId = token.cooperativeId as string | null
      session.user.cooperativeName = token.cooperativeName as string | undefined
      return session
    },
  },
})

export function requireAuth(session: Awaited<ReturnType<typeof auth>>) {
  if (!session?.user) throw new Error('UNAUTHORIZED')
  return session.user
}
```

- [ ] **Step 2: Extend NextAuth types**

Create `types/next-auth.d.ts`:

```typescript
// types/next-auth.d.ts
import 'next-auth'

declare module 'next-auth' {
  interface Session {
    user: {
      id: string
      phoneNumber: string
      fullName: string
      role: string
      cooperativeId: string | null
      cooperativeName?: string
      name?: string | null
      email?: string | null
      image?: string | null
    }
  }
}
```

- [ ] **Step 3: Create app/api/auth/[...nextauth]/route.ts**

```typescript
// app/api/auth/[...nextauth]/route.ts
import { handlers } from '@/lib/auth'
export const { GET, POST } = handlers
```

- [ ] **Step 4: Commit**

```powershell
git add lib/auth.ts types/next-auth.d.ts app/api/auth/
git commit -m "feat(auth): configure NextAuth v5 with JWT + OTP credentials provider"
```

---

## Task 12: OTP API routes

**Files:** `app/api/auth/send-otp/route.ts`, `app/api/auth/verify-otp/route.ts`

- [ ] **Step 1: Create send-otp route**

```typescript
// app/api/auth/send-otp/route.ts
import { NextResponse } from 'next/server'
import { prisma } from '@/lib/prisma'
import { sendSMS, generateOTP } from '@/lib/africastalking'
import { sendOtpSchema } from '@/lib/validations'

export async function POST(req: Request) {
  try {
    const body = await req.json()
    const parsed = sendOtpSchema.safeParse(body)
    if (!parsed.success) {
      return NextResponse.json({ error: parsed.error.errors[0].message }, { status: 400 })
    }

    const { phoneNumber } = parsed.data

    // Rate limit: max 3 OTPs per phone per 15 minutes
    const fifteenMinAgo = new Date(Date.now() - 15 * 60 * 1000)
    const recentCount = await prisma.oTPToken.count({
      where: {
        user: { phoneNumber },
        createdAt: { gt: fifteenMinAgo },
      },
    })
    if (recentCount >= 3) {
      return NextResponse.json(
        { error: 'Ohereje inzira nyinshi. Tegereza iminota 15.' },
        { status: 429 }
      )
    }

    // Upsert user (create if first time)
    const user = await prisma.user.upsert({
      where: { phoneNumber },
      update: {},
      create: { phoneNumber, fullName: 'Umunyamuryango', role: 'SECRETARY' },
    })

    const otp = generateOTP()
    const expiresAt = new Date(Date.now() + 10 * 60 * 1000)

    await prisma.oTPToken.create({
      data: { userId: user.id, token: otp, expiresAt },
    })

    await sendSMS(
      phoneNumber,
      `Kode yawe ya Ubumwe ni: ${otp}. Irarinda iminota 10. Ntugabane na muntu.`
    )

    return NextResponse.json({ success: true })
  } catch (error) {
    console.error('[send-otp]', error)
    return NextResponse.json({ error: 'Hari ikibazo. Gerageza nanone.' }, { status: 500 })
  }
}
```

- [ ] **Step 2: Create verify-otp route**

```typescript
// app/api/auth/verify-otp/route.ts
import { NextResponse } from 'next/server'
import { prisma } from '@/lib/prisma'
import { otpSchema } from '@/lib/validations'

export async function POST(req: Request) {
  try {
    const body = await req.json()
    const parsed = otpSchema.safeParse(body)
    if (!parsed.success) {
      return NextResponse.json({ error: parsed.error.errors[0].message }, { status: 400 })
    }

    const { phoneNumber, otp } = parsed.data

    if (
      process.env.DEV_OTP_BYPASS === 'true' &&
      process.env.NODE_ENV !== 'production' &&
      otp === '123456'
    ) {
      return NextResponse.json({ success: true })
    }

    const token = await prisma.oTPToken.findFirst({
      where: {
        user: { phoneNumber },
        token: otp,
        used: false,
        expiresAt: { gt: new Date() },
      },
    })

    if (!token) {
      return NextResponse.json({ error: 'Kode ntabwo ihari cyangwa yararangiye.' }, { status: 401 })
    }

    await prisma.oTPToken.update({ where: { id: token.id }, data: { used: true } })

    return NextResponse.json({ success: true })
  } catch (error) {
    console.error('[verify-otp]', error)
    return NextResponse.json({ error: 'Hari ikibazo. Gerageza nanone.' }, { status: 500 })
  }
}
```

- [ ] **Step 3: Commit**

```powershell
git add app/api/auth/send-otp/ app/api/auth/verify-otp/
git commit -m "feat(auth): add send-otp and verify-otp API routes with rate limiting"
```

---

## Task 13: next-intl setup and translation files

**Files:** `next.config.ts`, `i18n.ts`, `middleware.ts`, `messages/rw.json`, `messages/en.json`

- [ ] **Step 1: Install next-intl (already installed in Task 2 — skip if done)**

- [ ] **Step 2: Create i18n.ts**

```typescript
// i18n.ts
import { getRequestConfig } from 'next-intl/server'

export default getRequestConfig(async ({ locale }) => ({
  messages: (await import(`./messages/${locale}.json`)).default,
}))
```

- [ ] **Step 3: Create middleware.ts**

```typescript
// middleware.ts
import createMiddleware from 'next-intl/middleware'

export default createMiddleware({
  locales: ['rw', 'en'],
  defaultLocale: 'rw',
})

export const config = {
  matcher: ['/((?!api|_next|_vercel|.*\\..*).*)'],
}
```

- [ ] **Step 4: Update next.config.ts**

```typescript
// next.config.ts
import type { NextConfig } from 'next'
import createNextIntlPlugin from 'next-intl/plugin'

const withNextIntl = createNextIntlPlugin('./i18n.ts')

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [],
  },
}

export default withNextIntl(nextConfig)
```

- [ ] **Step 5: Create messages/rw.json**

```json
{
  "nav": {
    "home": "Ahabanza",
    "members": "Abanyamuryango",
    "produce": "Ibikomoka",
    "credits": "Inguzanyo",
    "reports": "Raporo"
  },
  "members": {
    "title": "Abanyamuryango",
    "new": "Ongeraho Umunyamuryango",
    "registered": "{name} yanditswe neza kuri Ubumwe",
    "notFound": "Nta munyamuryango wabonetse",
    "edit": "Hindura amakuru",
    "deactivate": "Hagarika umunyamuryango",
    "fields": {
      "name": "Izina ryuzuye",
      "nationalId": "Indangamuntu",
      "phone": "Nimero ya telefone",
      "village": "Akagari",
      "shares": "Imigabane",
      "joinDate": "Itariki yo kwinjira",
      "status": "Imiterere"
    },
    "status": {
      "active": "Arakora",
      "inactive": "Ntakora"
    },
    "search": "Shakisha izina cyangwa kode..."
  },
  "auth": {
    "login": "Injira muri Ubumwe",
    "subtitle": "Injiza nimero yawe ya telefone kugira ngo ubone kode yo kwinjira",
    "phone": "Nimero ya telefone",
    "sendCode": "Ohereza Kode",
    "verifyTitle": "Injiza kode wahawe",
    "verifySubtitle": "Ohereje kode kuri {phone}",
    "confirm": "Emeza",
    "resend": "Ongera uhereze kode",
    "backToLogin": "Subira inyuma"
  },
  "common": {
    "save": "Bika",
    "cancel": "Hagarika",
    "confirm": "Emeza",
    "back": "Subira inyuma",
    "loading": "Tegereza...",
    "error": "Hari ikibazo. Gerageza nanone.",
    "submit": "Ohereza",
    "search": "Shakisha",
    "previous": "Ibanziriza",
    "next": "Ikurikira",
    "page": "Urupapuro {current} kuri {total}"
  },
  "dashboard": {
    "welcome": "Murakaza neza, {name}",
    "cooperative": "Umuryango: {name}"
  }
}
```

- [ ] **Step 6: Create messages/en.json**

```json
{
  "nav": {
    "home": "Home",
    "members": "Members",
    "produce": "Produce",
    "credits": "Credits",
    "reports": "Reports"
  },
  "members": {
    "title": "Members",
    "new": "Add Member",
    "registered": "{name} has been registered on Ubumwe",
    "notFound": "No members found",
    "edit": "Edit member",
    "deactivate": "Deactivate member",
    "fields": {
      "name": "Full name",
      "nationalId": "National ID",
      "phone": "Phone number",
      "village": "Village",
      "shares": "Shares owned",
      "joinDate": "Join date",
      "status": "Status"
    },
    "status": {
      "active": "Active",
      "inactive": "Inactive"
    },
    "search": "Search by name or code..."
  },
  "auth": {
    "login": "Sign in to Ubumwe",
    "subtitle": "Enter your phone number to receive a login code",
    "phone": "Phone number",
    "sendCode": "Send Code",
    "verifyTitle": "Enter your code",
    "verifySubtitle": "Code sent to {phone}",
    "confirm": "Confirm",
    "resend": "Resend code",
    "backToLogin": "Back"
  },
  "common": {
    "save": "Save",
    "cancel": "Cancel",
    "confirm": "Confirm",
    "back": "Back",
    "loading": "Loading...",
    "error": "Something went wrong. Please try again.",
    "submit": "Submit",
    "search": "Search",
    "previous": "Previous",
    "next": "Next",
    "page": "Page {current} of {total}"
  },
  "dashboard": {
    "welcome": "Welcome, {name}",
    "cooperative": "Cooperative: {name}"
  }
}
```

- [ ] **Step 7: Commit**

```powershell
git add i18n.ts middleware.ts next.config.ts messages/
git commit -m "feat(i18n): add next-intl with Kinyarwanda default and English toggle"
```

---

## Task 14: Root layout and app metadata

**Files:** `app/layout.tsx`

- [ ] **Step 1: Update app/layout.tsx**

```typescript
// app/layout.tsx
import type { Metadata } from 'next'
import './globals.css'
import { NextIntlClientProvider } from 'next-intl'
import { getLocale, getMessages } from 'next-intl/server'

export const metadata: Metadata = {
  title: 'Ubumwe — Imicungire y\'umuryango',
  description: 'Smart cooperative management for Rwanda\'s agricultural communities',
  icons: {
    icon: '/favicon.ico',
    shortcut: '/favicon.ico',
  },
}

export default async function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  const locale = await getLocale()
  const messages = await getMessages()

  return (
    <html lang={locale}>
      <body className="font-sans antialiased bg-white text-[#1a1a1a]">
        <NextIntlClientProvider messages={messages}>
          {children}
        </NextIntlClientProvider>
      </body>
    </html>
  )
}
```

- [ ] **Step 2: Commit**

```powershell
git add app/layout.tsx
git commit -m "chore(branding): update root layout with metadata and next-intl provider"
```

---

## Task 15: Layout components — Navbar, BottomNav, Sidebar

**Files:** `components/layout/Navbar.tsx`, `components/layout/BottomNav.tsx`, `components/layout/Sidebar.tsx`

- [ ] **Step 1: Create components/layout/Navbar.tsx**

```typescript
// components/layout/Navbar.tsx
'use client'
import Image from 'next/image'
import Link from 'next/link'
import { useTranslations } from 'next-intl'

interface NavbarProps {
  cooperativeName?: string
  userName?: string
}

export default function Navbar({ cooperativeName, userName }: NavbarProps) {
  return (
    <nav className="fixed top-0 left-0 right-0 h-14 bg-brand-green-500 z-50 flex items-center px-4 shadow-sm">
      <Link href="/dashboard" className="flex items-center gap-2 flex-1">
        <Image
          src="/logo.png"
          alt="Ubumwe Logo"
          width={36}
          height={36}
          className="object-contain"
          priority
        />
        <span className="text-white font-bold text-lg tracking-tight">Ubumwe</span>
      </Link>
      <div className="flex items-center gap-3 text-right">
        {cooperativeName && (
          <span className="text-brand-green-100 text-xs hidden sm:block">
            {cooperativeName}
          </span>
        )}
        {userName && (
          <span className="text-white text-sm font-medium">{userName}</span>
        )}
        <Link
          href="/api/auth/signout"
          className="text-brand-green-200 text-xs border border-brand-green-400 rounded px-2 py-1 hover:bg-brand-green-600 transition-colors"
        >
          Sohoka
        </Link>
      </div>
    </nav>
  )
}
```

- [ ] **Step 2: Create components/layout/BottomNav.tsx**

```typescript
// components/layout/BottomNav.tsx
'use client'
import Link from 'next/link'
import { usePathname } from 'next/navigation'
import { useTranslations } from 'next-intl'

const navItems = [
  { href: '/dashboard', labelKey: 'home', icon: HomeIcon },
  { href: '/dashboard/members', labelKey: 'members', icon: UsersIcon },
  { href: '/dashboard/produce', labelKey: 'produce', icon: LeafIcon },
  { href: '/dashboard/credits', labelKey: 'credits', icon: CreditIcon },
  { href: '/dashboard/reports', labelKey: 'reports', icon: ChartIcon },
]

export default function BottomNav() {
  const pathname = usePathname()
  const t = useTranslations('nav')

  return (
    <nav className="fixed bottom-0 left-0 right-0 h-16 bg-white border-t border-brand-green-100 flex md:hidden z-50">
      {navItems.map((item) => {
        const active = pathname.startsWith(item.href) && (item.href !== '/dashboard' || pathname === '/dashboard')
        const Icon = item.icon
        return (
          <Link
            key={item.href}
            href={item.href}
            className={`flex-1 flex flex-col items-center justify-center gap-1 text-xs font-medium transition-colors ${
              active ? 'text-brand-orange-500' : 'text-brand-green-400'
            }`}
          >
            <Icon className="w-5 h-5" />
            <span>{t(item.labelKey)}</span>
          </Link>
        )
      })}
    </nav>
  )
}

function HomeIcon({ className }: { className?: string }) {
  return (
    <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6" />
    </svg>
  )
}
function UsersIcon({ className }: { className?: string }) {
  return (
    <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z" />
    </svg>
  )
}
function LeafIcon({ className }: { className?: string }) {
  return (
    <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z" />
    </svg>
  )
}
function CreditIcon({ className }: { className?: string }) {
  return (
    <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M3 10h18M7 15h1m4 0h1m-7 4h12a3 3 0 003-3V8a3 3 0 00-3-3H6a3 3 0 00-3 3v8a3 3 0 003 3z" />
    </svg>
  )
}
function ChartIcon({ className }: { className?: string }) {
  return (
    <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z" />
    </svg>
  )
}
```

- [ ] **Step 3: Create components/layout/Sidebar.tsx**

```typescript
// components/layout/Sidebar.tsx
'use client'
import Link from 'next/link'
import { usePathname } from 'next/navigation'
import { useTranslations } from 'next-intl'

const navItems = [
  { href: '/dashboard', labelKey: 'home', icon: '🏠' },
  { href: '/dashboard/members', labelKey: 'members', icon: '👥' },
  { href: '/dashboard/produce', labelKey: 'produce', icon: '🌿' },
  { href: '/dashboard/credits', labelKey: 'credits', icon: '💳' },
  { href: '/dashboard/reports', labelKey: 'reports', icon: '📊' },
]

interface SidebarProps {
  cooperativeName?: string
  userName?: string
}

export default function Sidebar({ cooperativeName, userName }: SidebarProps) {
  const pathname = usePathname()
  const t = useTranslations('nav')

  return (
    <aside className="hidden md:flex flex-col w-56 min-h-screen bg-brand-green-50 border-r border-brand-green-100 fixed top-14 left-0 bottom-0 z-40">
      <nav className="flex-1 py-4">
        {navItems.map((item) => {
          const active = pathname.startsWith(item.href) && (item.href !== '/dashboard' || pathname === '/dashboard')
          return (
            <Link
              key={item.href}
              href={item.href}
              className={`flex items-center gap-3 px-4 py-3 text-sm font-medium transition-colors ${
                active
                  ? 'border-l-4 border-brand-orange-500 bg-brand-green-100 text-brand-green-700'
                  : 'border-l-4 border-transparent text-brand-green-600 hover:bg-brand-green-100'
              }`}
            >
              <span className="text-base">{item.icon}</span>
              {t(item.labelKey)}
            </Link>
          )
        })}
      </nav>
      <div className="p-4 border-t border-brand-green-100">
        {cooperativeName && (
          <p className="text-xs text-brand-green-600 font-medium truncate">{cooperativeName}</p>
        )}
        {userName && (
          <p className="text-xs text-brand-green-500 truncate mt-0.5">{userName}</p>
        )}
      </div>
    </aside>
  )
}
```

- [ ] **Step 4: Commit**

```powershell
git add components/layout/
git commit -m "feat(branding): add Navbar, BottomNav, and Sidebar layout components"
```

---

## Task 16: Dashboard layout and home page

**Files:** `app/(dashboard)/layout.tsx`, `app/(dashboard)/page.tsx`

- [ ] **Step 1: Create app/(dashboard)/layout.tsx**

```typescript
// app/(dashboard)/layout.tsx
import { auth } from '@/lib/auth'
import { redirect } from 'next/navigation'
import Navbar from '@/components/layout/Navbar'
import Sidebar from '@/components/layout/Sidebar'
import BottomNav from '@/components/layout/BottomNav'

export default async function DashboardLayout({
  children,
}: {
  children: React.ReactNode
}) {
  const session = await auth()
  if (!session?.user) redirect('/login')

  return (
    <div className="min-h-screen bg-white">
      <Navbar
        cooperativeName={session.user.cooperativeName}
        userName={session.user.fullName}
      />
      <Sidebar
        cooperativeName={session.user.cooperativeName}
        userName={session.user.fullName}
      />
      <main className="pt-14 pb-16 md:pb-0 md:pl-56 min-h-screen">
        <div className="p-4 md:p-6">{children}</div>
      </main>
      <BottomNav />
    </div>
  )
}
```

- [ ] **Step 2: Create app/(dashboard)/page.tsx**

```typescript
// app/(dashboard)/page.tsx
import { auth } from '@/lib/auth'
import { prisma } from '@/lib/prisma'
import Link from 'next/link'

export default async function DashboardPage() {
  const session = await auth()
  if (!session?.user?.cooperativeId) return null

  const [memberCount, activeSeason] = await Promise.all([
    prisma.member.count({
      where: { cooperativeId: session.user.cooperativeId, isActive: true },
    }),
    prisma.season.findFirst({
      where: { cooperativeId: session.user.cooperativeId, status: 'ACTIVE' },
      select: { name: true, cropType: true, pricePerKg: true },
    }),
  ])

  return (
    <div>
      <h1 className="text-2xl font-bold text-brand-green-500 mb-1">
        Murakaza neza, {session.user.fullName}
      </h1>
      <p className="text-sm text-gray-500 mb-6">{session.user.cooperativeName}</p>

      <div className="grid grid-cols-2 gap-4 mb-8">
        <div className="bg-brand-green-50 border border-brand-green-100 rounded-lg p-4">
          <p className="text-3xl font-bold text-brand-green-500">{memberCount}</p>
          <p className="text-sm text-brand-green-700 mt-1">Abanyamuryango bakora</p>
        </div>
        <div className="bg-brand-gold-50 border border-brand-gold-200 rounded-lg p-4">
          <p className="text-sm font-semibold text-brand-green-700">
            {activeSeason ? activeSeason.name : 'Nta gihembwe'}
          </p>
          {activeSeason && (
            <p className="text-xs text-brand-green-600 mt-1">
              {activeSeason.cropType} · RWF {Number(activeSeason.pricePerKg)}/kg
            </p>
          )}
        </div>
      </div>

      <div className="grid grid-cols-1 gap-3">
        <Link
          href="/dashboard/members/new"
          className="block bg-brand-orange-500 text-white text-center font-semibold py-3 rounded-lg hover:bg-brand-orange-600 transition-colors"
        >
          + Ongeraho Umunyamuryango
        </Link>
        <Link
          href="/dashboard/members"
          className="block bg-brand-blue-500 text-white text-center font-semibold py-3 rounded-lg hover:bg-brand-blue-600 transition-colors"
        >
          Reba Abanyamuryango
        </Link>
      </div>
    </div>
  )
}
```

- [ ] **Step 3: Commit**

```powershell
git add app/(dashboard)/
git commit -m "feat(dashboard): add dashboard layout with auth guard and home page"
```

---

## Task 17: Auth UI — Login and Verify pages

**Files:** `app/(auth)/login/page.tsx`, `app/(auth)/verify/page.tsx`

- [ ] **Step 1: Create app/(auth)/login/page.tsx**

```typescript
// app/(auth)/login/page.tsx
'use client'
import { useState } from 'react'
import { useRouter } from 'next/navigation'
import Image from 'next/image'

export default function LoginPage() {
  const [phone, setPhone] = useState('')
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState('')
  const router = useRouter()

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault()
    setLoading(true)
    setError('')

    const res = await fetch('/api/auth/send-otp', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ phoneNumber: phone }),
    })
    const data = await res.json()

    if (!res.ok) {
      setError(data.error || 'Hari ikibazo. Gerageza nanone.')
      setLoading(false)
      return
    }

    const encoded = encodeURIComponent(phone)
    router.push(`/verify?phone=${encoded}`)
  }

  return (
    <div className="min-h-screen bg-brand-green-50 flex items-center justify-center p-4">
      <div className="w-full max-w-sm bg-white rounded-2xl p-8 shadow-sm border border-brand-green-100">
        <div className="flex justify-center mb-6">
          <Image src="/logo.png" alt="Ubumwe" width={80} height={80} className="object-contain" priority />
        </div>
        <h1 className="text-2xl font-bold text-brand-green-500 text-center mb-1">
          Injira muri Ubumwe
        </h1>
        <p className="text-sm text-gray-500 text-center mb-8">
          Injiza nimero yawe ya telefone kugira ngo ubone kode yo kwinjira
        </p>

        <form onSubmit={handleSubmit} className="space-y-4">
          <div>
            <label className="block text-sm font-medium text-brand-green-700 mb-1">
              Nimero ya telefone
            </label>
            <div className="flex">
              <span className="inline-flex items-center px-3 bg-brand-green-50 border border-r-0 border-brand-green-200 rounded-l-lg text-brand-green-600 text-sm font-medium">
                +250
              </span>
              <input
                type="tel"
                value={phone}
                onChange={(e) => setPhone(e.target.value)}
                placeholder="07XXXXXXXX"
                required
                className="flex-1 border border-brand-green-200 rounded-r-lg px-3 py-3 text-base focus:outline-none focus:ring-2 focus:ring-brand-green-400"
              />
            </div>
          </div>

          {error && (
            <p className="text-red-600 text-sm bg-red-50 border border-red-200 rounded-lg px-3 py-2">
              {error}
            </p>
          )}

          <button
            type="submit"
            disabled={loading}
            className="w-full bg-brand-orange-500 text-white font-semibold py-3 rounded-lg text-base hover:bg-brand-orange-600 transition-colors disabled:opacity-50"
          >
            {loading ? 'Tegereza...' : 'Ohereza Kode'}
          </button>
        </form>

        <p className="text-xs text-gray-400 text-center mt-6">
          Ubumwe ikorera imitwe y&apos;ubuhinzi i Rwanda. Serivisi irarinda abanyamuryango.
        </p>
      </div>
    </div>
  )
}
```

- [ ] **Step 2: Create app/(auth)/verify/page.tsx**

```typescript
// app/(auth)/verify/page.tsx
'use client'
import { useRef, useState } from 'react'
import { useRouter, useSearchParams } from 'next/navigation'
import { signIn } from 'next-auth/react'
import Image from 'next/image'
import Link from 'next/link'

export default function VerifyPage() {
  const [digits, setDigits] = useState(['', '', '', '', '', ''])
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState('')
  const refs = useRef<(HTMLInputElement | null)[]>([])
  const router = useRouter()
  const searchParams = useSearchParams()
  const phone = searchParams.get('phone') || ''

  function handleInput(index: number, value: string) {
    if (!/^\d*$/.test(value)) return
    const next = [...digits]
    next[index] = value.slice(-1)
    setDigits(next)
    if (value && index < 5) refs.current[index + 1]?.focus()
  }

  function handleKeyDown(index: number, e: React.KeyboardEvent) {
    if (e.key === 'Backspace' && !digits[index] && index > 0) {
      refs.current[index - 1]?.focus()
    }
  }

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault()
    const otp = digits.join('')
    if (otp.length !== 6) { setError('Injiza imibare yose 6'); return }

    setLoading(true)
    setError('')

    const result = await signIn('credentials', {
      phoneNumber: phone,
      otp,
      redirect: false,
    })

    if (result?.error) {
      setError('Kode ntabwo ihari cyangwa yararangiye.')
      setLoading(false)
      return
    }

    router.push('/dashboard')
  }

  return (
    <div className="min-h-screen bg-brand-green-50 flex items-center justify-center p-4">
      <div className="w-full max-w-sm bg-white rounded-2xl p-8 shadow-sm border border-brand-green-100">
        <div className="flex justify-center mb-6">
          <Image src="/logo.png" alt="Ubumwe" width={64} height={64} className="object-contain" />
        </div>
        <h1 className="text-xl font-bold text-brand-green-500 text-center mb-1">
          Injiza kode wahawe
        </h1>
        <p className="text-sm text-gray-500 text-center mb-8">
          Kode yoherejwe kuri {phone}
        </p>

        <form onSubmit={handleSubmit} className="space-y-6">
          <div className="flex gap-2 justify-center">
            {digits.map((d, i) => (
              <input
                key={i}
                ref={(el) => { refs.current[i] = el }}
                type="tel"
                inputMode="numeric"
                maxLength={1}
                value={d}
                onChange={(e) => handleInput(i, e.target.value)}
                onKeyDown={(e) => handleKeyDown(i, e)}
                className="w-12 h-14 text-center text-2xl font-bold border-2 border-brand-green-200 rounded-lg focus:outline-none focus:border-brand-green-500 text-brand-green-700"
              />
            ))}
          </div>

          {error && (
            <p className="text-red-600 text-sm bg-red-50 border border-red-200 rounded-lg px-3 py-2 text-center">
              {error}
            </p>
          )}

          <button
            type="submit"
            disabled={loading}
            className="w-full bg-brand-orange-500 text-white font-semibold py-3 rounded-lg text-base hover:bg-brand-orange-600 transition-colors disabled:opacity-50"
          >
            {loading ? 'Tegereza...' : 'Emeza'}
          </button>
        </form>

        <div className="text-center mt-4">
          <Link href="/login" className="text-sm text-brand-green-600 hover:underline">
            ← Subira inyuma
          </Link>
        </div>
      </div>
    </div>
  )
}
```

- [ ] **Step 3: Commit**

```powershell
git add app/(auth)/
git commit -m "feat(auth): add phone login and OTP verification UI pages"
```

---

## Task 18: Member API routes

**Files:** `app/api/members/route.ts`, `app/api/members/[id]/route.ts`, `app/api/members/search/route.ts`

- [ ] **Step 1: Create app/api/members/route.ts**

```typescript
// app/api/members/route.ts
import { NextResponse } from 'next/server'
import { auth, requireAuth } from '@/lib/auth'
import { prisma } from '@/lib/prisma'
import { memberCreateSchema } from '@/lib/validations'
import { generateMemberCode } from '@/lib/utils'
import { ActivityType } from '@prisma/client'

export async function GET(req: Request) {
  try {
    const session = await auth()
    const user = requireAuth(session)
    if (!user.cooperativeId) return NextResponse.json({ error: 'No cooperative' }, { status: 403 })

    const { searchParams } = new URL(req.url)
    const page = Math.max(1, Number(searchParams.get('page') ?? '1'))
    const pageSize = 20
    const q = searchParams.get('q') ?? ''

    const where = {
      cooperativeId: user.cooperativeId,
      ...(q
        ? {
            OR: [
              { fullName: { contains: q, mode: 'insensitive' as const } },
              { memberCode: { contains: q, mode: 'insensitive' as const } },
            ],
          }
        : {}),
    }

    const [data, total] = await Promise.all([
      prisma.member.findMany({
        where,
        select: {
          id: true, memberCode: true, fullName: true, village: true,
          phoneNumber: true, isActive: true, joinDate: true, sharesOwned: true,
        },
        orderBy: { createdAt: 'asc' },
        skip: (page - 1) * pageSize,
        take: pageSize,
      }),
      prisma.member.count({ where }),
    ])

    return NextResponse.json({
      data,
      total,
      page,
      pageSize,
      totalPages: Math.ceil(total / pageSize),
    })
  } catch {
    return NextResponse.json({ error: 'Hari ikibazo.' }, { status: 500 })
  }
}

export async function POST(req: Request) {
  try {
    const session = await auth()
    const user = requireAuth(session)
    if (!user.cooperativeId) return NextResponse.json({ error: 'No cooperative' }, { status: 403 })

    const body = await req.json()
    const parsed = memberCreateSchema.safeParse(body)
    if (!parsed.success) {
      return NextResponse.json({ error: parsed.error.errors[0].message }, { status: 400 })
    }

    const memberCode = await generateMemberCode(user.cooperativeId)

    const member = await prisma.member.create({
      data: {
        cooperativeId: user.cooperativeId,
        memberCode,
        fullName: parsed.data.fullName,
        nationalId: parsed.data.nationalId,
        phoneNumber: parsed.data.phoneNumber,
        village: parsed.data.village,
        sharesOwned: parsed.data.sharesOwned,
      },
      select: { id: true, memberCode: true, fullName: true },
    })

    await prisma.activityLog.create({
      data: {
        userId: user.id,
        action: ActivityType.MEMBER_REGISTERED,
        description: `Yanditse umunyamuryango mushya: ${member.fullName} (${member.memberCode})`,
        entityType: 'Member',
        entityId: member.id,
      },
    })

    return NextResponse.json(member, { status: 201 })
  } catch {
    return NextResponse.json({ error: 'Hari ikibazo.' }, { status: 500 })
  }
}
```

- [ ] **Step 2: Create app/api/members/[id]/route.ts**

```typescript
// app/api/members/[id]/route.ts
import { NextResponse } from 'next/server'
import { auth, requireAuth } from '@/lib/auth'
import { prisma } from '@/lib/prisma'
import { memberUpdateSchema } from '@/lib/validations'

export async function GET(
  _req: Request,
  { params }: { params: { id: string } }
) {
  try {
    const session = await auth()
    const user = requireAuth(session)

    const member = await prisma.member.findFirst({
      where: { id: params.id, cooperativeId: user.cooperativeId ?? '' },
      select: {
        id: true, memberCode: true, fullName: true, nationalId: true,
        phoneNumber: true, village: true, sharesOwned: true, isActive: true,
        joinDate: true, createdAt: true,
      },
    })

    if (!member) return NextResponse.json({ error: 'Ntibonetse' }, { status: 404 })
    return NextResponse.json(member)
  } catch {
    return NextResponse.json({ error: 'Hari ikibazo.' }, { status: 500 })
  }
}

export async function PATCH(
  req: Request,
  { params }: { params: { id: string } }
) {
  try {
    const session = await auth()
    const user = requireAuth(session)

    const existing = await prisma.member.findFirst({
      where: { id: params.id, cooperativeId: user.cooperativeId ?? '' },
    })
    if (!existing) return NextResponse.json({ error: 'Ntibonetse' }, { status: 404 })

    const body = await req.json()
    const parsed = memberUpdateSchema.safeParse(body)
    if (!parsed.success) {
      return NextResponse.json({ error: parsed.error.errors[0].message }, { status: 400 })
    }

    const updated = await prisma.member.update({
      where: { id: params.id },
      data: parsed.data,
      select: { id: true, memberCode: true, fullName: true, isActive: true },
    })

    return NextResponse.json(updated)
  } catch {
    return NextResponse.json({ error: 'Hari ikibazo.' }, { status: 500 })
  }
}
```

- [ ] **Step 3: Create app/api/members/search/route.ts**

```typescript
// app/api/members/search/route.ts
import { NextResponse } from 'next/server'
import { auth, requireAuth } from '@/lib/auth'
import { prisma } from '@/lib/prisma'

export async function GET(req: Request) {
  try {
    const session = await auth()
    const user = requireAuth(session)
    if (!user.cooperativeId) return NextResponse.json([], { status: 200 })

    const { searchParams } = new URL(req.url)
    const q = searchParams.get('q') ?? ''
    if (!q.trim()) return NextResponse.json([])

    const members = await prisma.member.findMany({
      where: {
        cooperativeId: user.cooperativeId,
        isActive: true,
        OR: [
          { fullName: { contains: q, mode: 'insensitive' } },
          { memberCode: { contains: q, mode: 'insensitive' } },
        ],
      },
      select: {
        id: true, memberCode: true, fullName: true, village: true, phoneNumber: true,
      },
      take: 10,
      orderBy: { fullName: 'asc' },
    })

    return NextResponse.json(members)
  } catch {
    return NextResponse.json({ error: 'Hari ikibazo.' }, { status: 500 })
  }
}
```

- [ ] **Step 4: Commit**

```powershell
git add app/api/members/
git commit -m "feat(members): add member CRUD and search API routes"
```

---

## Task 19: Member UI pages

**Files:** `app/(dashboard)/members/page.tsx`, `app/(dashboard)/members/new/page.tsx`, `app/(dashboard)/members/[id]/page.tsx`

- [ ] **Step 1: Create app/(dashboard)/members/page.tsx**

```typescript
// app/(dashboard)/members/page.tsx
import { auth } from '@/lib/auth'
import { prisma } from '@/lib/prisma'
import Link from 'next/link'

interface Props {
  searchParams: { q?: string; page?: string }
}

export default async function MembersPage({ searchParams }: Props) {
  const session = await auth()
  if (!session?.user?.cooperativeId) return null

  const q = searchParams.q ?? ''
  const page = Math.max(1, Number(searchParams.page ?? '1'))
  const pageSize = 20

  const where = {
    cooperativeId: session.user.cooperativeId,
    ...(q
      ? {
          OR: [
            { fullName: { contains: q, mode: 'insensitive' as const } },
            { memberCode: { contains: q, mode: 'insensitive' as const } },
          ],
        }
      : {}),
  }

  const [members, total] = await Promise.all([
    prisma.member.findMany({
      where,
      select: { id: true, memberCode: true, fullName: true, village: true, isActive: true },
      orderBy: { createdAt: 'asc' },
      skip: (page - 1) * pageSize,
      take: pageSize,
    }),
    prisma.member.count({ where }),
  ])

  const totalPages = Math.ceil(total / pageSize)

  return (
    <div>
      <div className="flex items-center justify-between mb-6">
        <h1 className="text-xl font-bold text-brand-green-500">Abanyamuryango</h1>
        <Link
          href="/dashboard/members/new"
          className="bg-brand-orange-500 text-white text-sm font-semibold px-4 py-2 rounded-lg hover:bg-brand-orange-600 transition-colors"
        >
          + Ongeraho
        </Link>
      </div>

      {/* Search */}
      <form method="GET" className="mb-4">
        <input
          name="q"
          defaultValue={q}
          placeholder="Shakisha izina cyangwa kode..."
          className="w-full border border-brand-green-200 rounded-lg px-4 py-3 text-base focus:outline-none focus:ring-2 focus:ring-brand-green-400"
        />
      </form>

      {/* List */}
      {members.length === 0 ? (
        <div className="text-center py-16 text-brand-green-400">
          <p className="text-4xl mb-3">🌿</p>
          <p className="font-medium">Nta munyamuryango wabonetse</p>
        </div>
      ) : (
        <div className="space-y-2">
          {members.map((m) => (
            <Link
              key={m.id}
              href={`/dashboard/members/${m.id}`}
              className="flex items-center gap-3 bg-brand-green-50 border border-brand-green-100 rounded-lg p-3 hover:bg-brand-green-100 transition-colors"
            >
              <span className="bg-brand-green-100 text-brand-green-700 text-xs font-bold px-2 py-1 rounded">
                {m.memberCode}
              </span>
              <div className="flex-1 min-w-0">
                <p className="font-semibold text-brand-green-800 truncate">{m.fullName}</p>
                <p className="text-xs text-gray-500">{m.village}</p>
              </div>
              <span
                className={`text-xs font-medium px-2 py-0.5 rounded-full ${
                  m.isActive
                    ? 'bg-brand-leaf-100 text-brand-leaf-700'
                    : 'bg-gray-100 text-gray-500'
                }`}
              >
                {m.isActive ? 'Arakora' : 'Ntakora'}
              </span>
            </Link>
          ))}
        </div>
      )}

      {/* Pagination */}
      {totalPages > 1 && (
        <div className="flex items-center justify-between mt-6">
          {page > 1 ? (
            <Link
              href={`?q=${q}&page=${page - 1}`}
              className="text-brand-blue-500 text-sm font-medium hover:underline"
            >
              ← Ibanziriza
            </Link>
          ) : <span />}
          <p className="text-xs text-gray-500">
            Urupapuro {page} kuri {totalPages} ({total} abanyamuryango)
          </p>
          {page < totalPages ? (
            <Link
              href={`?q=${q}&page=${page + 1}`}
              className="text-brand-blue-500 text-sm font-medium hover:underline"
            >
              Ikurikira →
            </Link>
          ) : <span />}
        </div>
      )}
    </div>
  )
}
```

- [ ] **Step 2: Create app/(dashboard)/members/new/page.tsx**

```typescript
// app/(dashboard)/members/new/page.tsx
'use client'
import { useState } from 'react'
import { useRouter } from 'next/navigation'
import Link from 'next/link'

export default function NewMemberPage() {
  const [form, setForm] = useState({
    fullName: '', nationalId: '', phoneNumber: '', village: '', sharesOwned: '0',
  })
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState('')
  const [success, setSuccess] = useState('')
  const router = useRouter()

  function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
    setForm((f) => ({ ...f, [e.target.name]: e.target.value }))
  }

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault()
    setLoading(true)
    setError('')

    const res = await fetch('/api/members', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ ...form, sharesOwned: Number(form.sharesOwned) }),
    })
    const data = await res.json()

    if (!res.ok) {
      setError(data.error || 'Hari ikibazo. Gerageza nanone.')
      setLoading(false)
      return
    }

    setSuccess(`✓ ${data.fullName} yanditswe neza kuri Ubumwe`)
    setTimeout(() => router.push('/dashboard/members'), 3000)
  }

  if (success) {
    return (
      <div className="fixed inset-0 bg-brand-green-500 flex items-center justify-center z-50">
        <div className="text-center text-white p-8">
          <p className="text-5xl mb-4">✓</p>
          <p className="text-xl font-bold">{success}</p>
        </div>
      </div>
    )
  }

  return (
    <div className="max-w-lg">
      <div className="flex items-center gap-3 mb-6">
        <Link href="/dashboard/members" className="text-brand-green-600 hover:text-brand-green-800">
          ←
        </Link>
        <h1 className="text-xl font-bold text-brand-green-500">Ongeraho Umunyamuryango</h1>
      </div>

      <form onSubmit={handleSubmit} className="space-y-4 bg-white border border-brand-green-100 rounded-xl p-6">
        {[
          { name: 'fullName', label: 'Izina ryuzuye', type: 'text', placeholder: 'Hakizimana Jean' },
          { name: 'nationalId', label: 'Indangamuntu', type: 'text', placeholder: '1199780123456789' },
          { name: 'phoneNumber', label: 'Nimero ya telefone', type: 'tel', placeholder: '0788000000' },
          { name: 'village', label: 'Akagari', type: 'text', placeholder: 'Gasaka' },
          { name: 'sharesOwned', label: 'Imigabane', type: 'number', placeholder: '0' },
        ].map((field) => (
          <div key={field.name}>
            <label className="block text-sm font-medium text-brand-green-700 mb-1">
              {field.label}
            </label>
            <input
              name={field.name}
              type={field.type}
              value={form[field.name as keyof typeof form]}
              onChange={handleChange}
              placeholder={field.placeholder}
              required={field.name !== 'sharesOwned'}
              className="w-full border border-brand-green-200 rounded-lg px-3 py-2.5 text-base focus:outline-none focus:ring-2 focus:ring-brand-green-400"
            />
          </div>
        ))}

        {error && (
          <p className="text-red-600 text-sm bg-red-50 border border-red-200 rounded-lg px-3 py-2">
            {error}
          </p>
        )}

        <button
          type="submit"
          disabled={loading}
          className="w-full bg-brand-orange-500 text-white font-semibold py-3 rounded-lg text-base hover:bg-brand-orange-600 transition-colors disabled:opacity-50"
        >
          {loading ? 'Tegereza...' : 'Emeza — Bika Umunyamuryango'}
        </button>
      </form>
    </div>
  )
}
```

- [ ] **Step 3: Create app/(dashboard)/members/[id]/page.tsx**

```typescript
// app/(dashboard)/members/[id]/page.tsx
import { auth } from '@/lib/auth'
import { prisma } from '@/lib/prisma'
import { notFound } from 'next/navigation'
import Link from 'next/link'
import { format } from 'date-fns'

export default async function MemberDetailPage({
  params,
}: {
  params: { id: string }
}) {
  const session = await auth()
  if (!session?.user?.cooperativeId) return null

  const member = await prisma.member.findFirst({
    where: { id: params.id, cooperativeId: session.user.cooperativeId },
  })
  if (!member) notFound()

  return (
    <div className="max-w-lg">
      <div className="flex items-center gap-3 mb-6">
        <Link href="/dashboard/members" className="text-brand-green-600 hover:text-brand-green-800">
          ←
        </Link>
        <div>
          <h1 className="text-xl font-bold text-brand-green-500">{member.fullName}</h1>
          <span className="bg-brand-green-100 text-brand-green-700 text-xs font-bold px-2 py-0.5 rounded">
            {member.memberCode}
          </span>
        </div>
      </div>

      {/* Status */}
      <span
        className={`inline-block text-xs font-semibold px-3 py-1 rounded-full mb-4 ${
          member.isActive
            ? 'bg-brand-leaf-100 text-brand-leaf-700'
            : 'bg-gray-100 text-gray-500'
        }`}
      >
        {member.isActive ? 'Arakora' : 'Ntakora'}
      </span>

      {/* Info grid */}
      <div className="bg-brand-green-50 border border-brand-green-100 rounded-xl p-4 mb-4">
        <dl className="grid grid-cols-2 gap-3">
          {[
            { label: 'Telefone', value: member.phoneNumber },
            { label: 'Indangamuntu', value: member.nationalId },
            { label: 'Akagari', value: member.village },
            { label: 'Imigabane', value: String(member.sharesOwned) },
            { label: 'Yinjiye', value: format(member.joinDate, 'dd/MM/yyyy') },
          ].map((item) => (
            <div key={item.label}>
              <dt className="text-xs text-brand-green-600">{item.label}</dt>
              <dd className="text-sm font-semibold text-brand-green-800">{item.value}</dd>
            </div>
          ))}
        </dl>
      </div>

      {/* Season placeholders — filled in Phase 2 */}
      <div className="grid grid-cols-2 gap-3 mb-6">
        <div className="bg-white border border-brand-green-100 rounded-xl p-4">
          <p className="text-xs text-gray-500 mb-1">Ibikomoka iki gihembwe</p>
          <p className="text-lg font-bold text-brand-green-500">—</p>
        </div>
        <div className="bg-white border border-brand-gold-200 rounded-xl p-4">
          <p className="text-xs text-gray-500 mb-1">Inguzanyo ikibuze</p>
          <p className="text-lg font-bold text-brand-gold-600">—</p>
        </div>
      </div>

      {/* Actions */}
      <div className="flex gap-3">
        <Link
          href={`/dashboard/members/${member.id}/edit`}
          className="flex-1 text-center bg-brand-orange-500 text-white font-semibold py-3 rounded-lg hover:bg-brand-orange-600 transition-colors"
        >
          Hindura
        </Link>
        <form action={`/api/members/${member.id}`} method="POST">
          <input type="hidden" name="_method" value="PATCH" />
          <button
            type="button"
            className="flex-1 text-center border border-red-300 text-red-600 font-semibold py-3 px-4 rounded-lg hover:bg-red-50 transition-colors"
          >
            {member.isActive ? 'Hagarika' : 'Subiza'}
          </button>
        </form>
      </div>
    </div>
  )
}
```

- [ ] **Step 4: Commit**

```powershell
git add app/(dashboard)/members/
git commit -m "feat(members): add member list, registration form, and detail page"
```

---

## Task 20: Public landing page and app/page.tsx redirect

**Files:** `app/page.tsx`

- [ ] **Step 1: Create app/page.tsx**

```typescript
// app/page.tsx
import { auth } from '@/lib/auth'
import { redirect } from 'next/navigation'
import Image from 'next/image'
import Link from 'next/link'

export default async function HomePage() {
  const session = await auth()
  if (session?.user) redirect('/dashboard')

  return (
    <div className="min-h-screen bg-white">
      {/* Hero */}
      <div className="bg-brand-green-500 text-white text-center py-16 px-4">
        <div className="flex justify-center mb-6">
          <Image src="/logo.png" alt="Ubumwe" width={96} height={96} className="object-contain" priority />
        </div>
        <h1 className="text-3xl font-bold mb-2">Ubumwe</h1>
        <p className="text-brand-green-200 text-lg mb-1">Imicungire y&apos;umuryango inoze</p>
        <p className="text-brand-green-300 text-sm">Smart cooperative management for Rwanda&apos;s agricultural communities</p>
        <Link
          href="/login"
          className="inline-block mt-8 bg-brand-orange-500 text-white font-semibold px-8 py-3 rounded-lg hover:bg-brand-orange-600 transition-colors"
        >
          Injira muri Ubumwe
        </Link>
      </div>

      {/* Feature cards */}
      <div className="max-w-2xl mx-auto px-4 py-12 grid grid-cols-1 sm:grid-cols-3 gap-6">
        {[
          { icon: '🌿', title: 'Gukurikirana ibikomoka', desc: 'Track produce collection by member, season, and grade' },
          { icon: '💳', title: 'Gucunga inguzanyo', desc: 'Manage input credit disbursements and repayments' },
          { icon: '📱', title: 'USSD kubanyamuryango', desc: 'Members check balances by dialing a shortcode' },
        ].map((f) => (
          <div key={f.title} className="text-center p-6 bg-brand-green-50 border border-brand-green-100 rounded-xl">
            <p className="text-3xl mb-3">{f.icon}</p>
            <p className="font-semibold text-brand-green-700 mb-1">{f.title}</p>
            <p className="text-xs text-gray-500">{f.desc}</p>
          </div>
        ))}
      </div>

      {/* Footer */}
      <footer className="text-center py-6 text-xs text-gray-400 border-t border-brand-green-50">
        © 2025 Ubumwe · Imicungire y&apos;umuryango inoze
      </footer>
    </div>
  )
}
```

- [ ] **Step 2: Commit**

```powershell
git add app/page.tsx
git commit -m "feat: add public landing page with redirect to dashboard for authed users"
```

---

## Task 21: vercel.json

**Files:** `vercel.json`

- [ ] **Step 1: Create vercel.json**

```json
{
  "crons": [
    {
      "path": "/api/cron/monthly-statements",
      "schedule": "0 8 1 * *"
    },
    {
      "path": "/api/cron/overdue-reminders",
      "schedule": "0 9 * * 1"
    }
  ]
}
```

- [ ] **Step 2: Commit**

```powershell
git add vercel.json
git commit -m "chore: add vercel.json with cron job schedule placeholders"
```

---

## Task 22: Unit tests

**Files:** `jest.config.ts`, `__tests__/api/members.test.ts`, `__tests__/api/otp.test.ts`

- [ ] **Step 1: Create jest.config.ts**

```typescript
// jest.config.ts
import type { Config } from 'jest'

const config: Config = {
  testEnvironment: 'node',
  transform: {
    '^.+\\.tsx?$': ['ts-jest', { tsconfig: { module: 'commonjs' } }],
  },
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/$1',
  },
  testMatch: ['**/__tests__/**/*.test.ts'],
}

export default config
```

- [ ] **Step 2: Create __tests__/api/otp.test.ts**

```typescript
// __tests__/api/otp.test.ts
import { normalizePhone, isRwandanPhone } from '@/lib/utils'

describe('phone normalization', () => {
  it('normalizes 07XX to +25070XX', () => {
    expect(normalizePhone('0788123456')).toBe('+250788123456')
  })
  it('normalizes 7XX (9 digits) to +2507XX', () => {
    expect(normalizePhone('788123456')).toBe('+250788123456')
  })
  it('passes through +250XXXXXXXXX unchanged', () => {
    expect(normalizePhone('+250788123456')).toBe('+250788123456')
  })
  it('validates a correct Rwandan number', () => {
    expect(isRwandanPhone('+250788123456')).toBe(true)
  })
  it('rejects a non-Rwandan number', () => {
    expect(isRwandanPhone('+15551234567')).toBe(false)
  })
  it('rejects a short number', () => {
    expect(isRwandanPhone('123')).toBe(false)
  })
})
```

- [ ] **Step 3: Create __tests__/api/members.test.ts**

```typescript
// __tests__/api/members.test.ts
import { memberCreateSchema } from '@/lib/validations'

describe('memberCreateSchema', () => {
  const valid = {
    fullName: 'Hakizimana Jean',
    nationalId: '1199780123456789',
    phoneNumber: '0788123456',
    village: 'Gasaka',
    sharesOwned: 10,
  }

  it('accepts valid member data', () => {
    const result = memberCreateSchema.safeParse(valid)
    expect(result.success).toBe(true)
  })

  it('normalizes phone to +250 format', () => {
    const result = memberCreateSchema.safeParse(valid)
    expect(result.success && result.data.phoneNumber).toBe('+250788123456')
  })

  it('rejects national ID shorter than 16 digits', () => {
    const result = memberCreateSchema.safeParse({ ...valid, nationalId: '12345' })
    expect(result.success).toBe(false)
  })

  it('rejects name shorter than 3 chars', () => {
    const result = memberCreateSchema.safeParse({ ...valid, fullName: 'Jo' })
    expect(result.success).toBe(false)
  })

  it('rejects invalid phone number', () => {
    const result = memberCreateSchema.safeParse({ ...valid, phoneNumber: '0123456789' })
    expect(result.success).toBe(false)
  })
})
```

- [ ] **Step 4: Add test script to package.json**

In `package.json` scripts:
```json
"test": "jest",
"test:watch": "jest --watch"
```

- [ ] **Step 5: Run tests**

```powershell
npm test
```

Expected:
```
PASS __tests__/api/otp.test.ts
PASS __tests__/api/members.test.ts

Test Suites: 2 passed, 2 total
Tests:       9 passed, 9 total
```

- [ ] **Step 6: Commit**

```powershell
git add jest.config.ts __tests__/
git commit -m "test: add unit tests for phone validation and member schema"
```

---

## Task 23: TypeScript and ESLint clean pass

- [ ] **Step 1: Run TypeScript check**

```powershell
npx tsc --noEmit
```

Expected: no output (zero errors). If errors appear, fix them before continuing.

- [ ] **Step 2: Run ESLint**

```powershell
npx eslint . --ext .ts,.tsx
```

Expected: no warnings or errors. Fix any that appear.

- [ ] **Step 3: Run dev server and test manually**

```powershell
npm run dev
```

Open http://localhost:3000 in your browser and verify:
- Landing page loads with Ubumwe logo and green hero
- `/login` shows login form with logo
- Enter `+250780000000` (the seeded secretary) and submit
- Since `DEV_OTP_BYPASS=true`, go to `/verify?phone=%2B250780000000`
- Enter `123456` and submit
- Dashboard loads showing "Murakaza neza, Uwimana Marie"
- BottomNav shows on mobile viewport
- Sidebar shows on desktop viewport
- `/dashboard/members` lists 25 seeded members
- `/dashboard/members/new` — register a new member, confirm green success overlay
- Member appears in the list

- [ ] **Step 4: Fix any issues found during manual testing**

- [ ] **Step 5: Commit final clean pass**

```powershell
git add .
git commit -m "chore: TypeScript and ESLint clean pass, manual test verified"
```

---

## Task 24: Vercel deployment setup (manual)

- [ ] **Step 1: Create Vercel account**

Go to https://vercel.com and sign up (free Hobby plan).

- [ ] **Step 2: Import GitHub repo**

Click **Add New → Project** → Import from GitHub → find `tuyisengeaurele/ubumwe` → Import.

- [ ] **Step 3: Configure framework**

Vercel should auto-detect Next.js. Leave build settings as default.

- [ ] **Step 4: Add environment variables**

In the Vercel project settings → Environment Variables, add all keys from `.env.local`:

| Key | Value |
|-----|-------|
| `DATABASE_URL` | (from Railway) |
| `NEXTAUTH_SECRET` | (generate: `openssl rand -base64 32` in any terminal) |
| `NEXTAUTH_URL` | `https://your-app.vercel.app` (update after first deploy) |
| `AT_API_KEY` | (from Africa's Talking) |
| `AT_USERNAME` | `sandbox` |
| `AT_SENDER_ID` | `Ubumwe` |
| `CRON_SECRET` | (any random string) |
| `DEV_OTP_BYPASS` | `false` (production uses real OTP) |

- [ ] **Step 5: Deploy**

Click **Deploy**. Wait for build to complete (~2 minutes).

Expected: green checkmark, live URL like `https://ubumwe.vercel.app`.

- [ ] **Step 6: Update NEXTAUTH_URL**

Copy the live Vercel URL → go to Environment Variables → update `NEXTAUTH_URL` to the actual URL → Redeploy.

- [ ] **Step 7: Run seed on production DB (optional)**

If you want production data, temporarily set `DATABASE_URL` in your local `.env.local` to the Railway production URL and run:

```powershell
npx prisma db seed
```

Then restore your local Railway dev URL.

---

## Task 25: PR creation

- [ ] **Step 1: Final commit and push**

```powershell
git add .
git status  # confirm nothing unexpected
git push origin feature/phase1-foundation
```

- [ ] **Step 2: Open PR on GitHub**

Go to https://github.com/tuyisengeaurele/ubumwe and click **Compare & pull request**.

- Base: `develop`
- Compare: `feature/phase1-foundation`

Title: `Phase 1 — Foundation, branding, OTP auth, member management`

Body:
```markdown
## What this PR does
Sets up the complete foundation for Ubumwe: Next.js 14 App Router with the full brand palette, phone-OTP authentication, and member CRUD for cooperative secretaries.

## Changes
- [x] Next.js 14 + TypeScript strict + Tailwind brand palette (5 brand colors)
- [x] Plus Jakarta Sans font, Ubumwe logo in navbar and as favicon
- [x] Phone-OTP login with rate limiting and dev bypass (DEV_OTP_BYPASS=true → 123456)
- [x] Africa's Talking SMS client with sandbox support
- [x] NextAuth v5 JWT session with cooperativeId scoping on all routes
- [x] Prisma schema with all 15 models + Railway PostgreSQL migration
- [x] Seed: 1 cooperative, 1 secretary, 25 Rwandan members, 1 active season
- [x] Member list (paginated 20/page), search, registration form, detail page
- [x] next-intl with Kinyarwanda default + English toggle
- [x] Navbar (fixed, brand-green), BottomNav (mobile), Sidebar (desktop)
- [x] Unit tests: phone validation + member schema (9 tests passing)

## Testing done
- [x] Unit tests passing (npm test)
- [x] Manual test: login → dashboard → register member → view member list
- [x] Mobile viewport: BottomNav visible, forms usable on small screen
- [x] TypeScript: zero errors (npx tsc --noEmit)
- [x] ESLint: zero errors
- [x] Deployed on Vercel, database on Railway

## Phase 1 deliverables checklist
- [x] Ubumwe logo visible in navbar and as favicon
- [x] Brand colors applied throughout — no default Tailwind blues
- [x] Secretary logs in via phone OTP
- [x] Member registration, list, search, and detail working
- [x] All strings in Kinyarwanda with English toggle
- [x] Seed data loads 25 members correctly
- [x] Zero TypeScript errors
- [x] Zero ESLint errors
- [x] Deployed on Vercel, database on Railway
- [x] PR open: feature/phase1-foundation → develop
```

- [ ] **Step 3: Confirm and report**

After the PR is open, report the PR URL and stop. Phase 2 starts only after explicit approval to continue.

---

## Self-Review Checklist

**Spec coverage:**
- ✅ Git identity + branch setup (Task 1)
- ✅ Next.js scaffold + all deps (Task 2)
- ✅ Tailwind brand palette (Task 3)
- ✅ Logo + favicon (Task 4)
- ✅ Environment files (Task 5)
- ✅ Railway setup guide (Task 6)
- ✅ Full Prisma schema + lib/prisma.ts (Task 7)
- ✅ Migration + seed with 25 members (Task 8)
- ✅ Phone normalization + memberCode gen + Zod schemas (Task 9)
- ✅ AT setup guide + SMS client (Task 10)
- ✅ NextAuth v5 credentials + session typing (Task 11)
- ✅ send-otp + verify-otp routes with rate limit (Task 12)
- ✅ next-intl + rw.json + en.json (Task 13)
- ✅ Root layout with font + favicon metadata (Task 14)
- ✅ Navbar + BottomNav + Sidebar (Task 15)
- ✅ Dashboard layout with auth guard (Task 16)
- ✅ Login page (phone input, +250 prefix) (Task 17)
- ✅ Verify page (6 individual digit boxes, auto-advance) (Task 17)
- ✅ Member POST + GET (paginated 20/page) (Task 18)
- ✅ Member PATCH (soft update only, no delete) (Task 18)
- ✅ Member search (max 10, scoped to coop) (Task 18)
- ✅ Member list with search bar + pagination (Task 19)
- ✅ Member new form + 3s success overlay (Task 19)
- ✅ Member detail with season placeholder cards (Task 19)
- ✅ Landing page (Task 20)
- ✅ vercel.json cron placeholders (Task 21)
- ✅ Unit tests: phone validation + Zod schemas (Task 22)
- ✅ TypeScript + ESLint clean pass (Task 23)
- ✅ Vercel deployment guide (Task 24)
- ✅ PR with filled description (Task 25)

**Gaps found and fixed:**
- Added `types/next-auth.d.ts` for session type extension (would have caused TS errors in later tasks)
- Included `requireAuth` helper in `lib/auth.ts` (used by all API routes)
- Rate limit in send-otp checks OTPToken count, not a cache (correct for Railway/serverless)
