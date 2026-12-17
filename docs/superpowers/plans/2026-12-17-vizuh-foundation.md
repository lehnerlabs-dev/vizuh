# Vizuh Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stand up vizuh's multi-tenant foundation — auth, tenant creation
(solo professional or multi-staff salon), staff membership and invites,
service management, and a public branded page per tenant. No booking,
search, or payments yet; those are separate plans (Booking core →
Payments → E-commerce → Newsletter) that build on this one.

**Architecture:** One Next.js (App Router) app backed by a single
Postgres database (via Supabase), accessed through Prisma. Prisma
connects with full database privileges, so Postgres Row Level Security
does not protect anything at this layer — tenant isolation is enforced
entirely in application code through one guard, `requireStaffMembership`,
that every tenant-scoped read or write must call. Supabase Auth provides
one `auth.users` table shared by consumers, tenant owners and staff; a
`Profile` row mirrors each authenticated user, and a `Staff` row is what
actually grants access to a given tenant.

**Tech Stack:** Next.js 16 (App Router), TypeScript, React 19, Tailwind
CSS 4, Prisma 6 + PostgreSQL (via Supabase), Supabase Auth
(`@supabase/supabase-js`, `@supabase/ssr`), Vitest, Supabase CLI local
stack (`supabase start`) for dev and tests — no cloud Supabase account
needed for this plan.

**Spec:** docs/superpowers/specs/2026-12-17-vizuh-design.md

## Global Constraints

- Framework: Next.js, App Router.
- Data/infra: Supabase (Postgres + Auth + Storage + Realtime + RLS);
  Prisma on top for schema, migrations, and typed queries.
- Multi-tenant from day one: both solo professionals (single calendar)
  and multi-staff salons are first-class tenant kinds.
- Tenant public identity: a branded slug page
  (`vizuh.com.br/barbearia-do-joao`), not a subdomain.
- Source control: commits land on the existing `vizuh` repo (`main`
  branch), pushed to GitHub as `lehnerlabs-dev/vizuh` (public),
  incrementally as tasks land.

## Review Focus

- Creating a tenant with a slug that collides with a reserved application
  route (`login`, `dashboard`, `api`, etc.) must be rejected, or that
  tenant's public page would shadow or be shadowed by a real route.
- Creating a tenant with a slug that's already taken must fail with a
  clear error, not a raw database constraint crash.
- A staff member of one tenant must never be able to read or write
  another tenant's services or staff list — and since Prisma's DB
  connection has no RLS protection, this has to be verified at the
  application layer, not assumed from the database.
- A SOLO tenant (one calendar) must never end up with a second staff
  member — that's the distinction that makes "solo" meaningful.
- A person must be able to be staff at more than one tenant (e.g. a
  freelancer who works at two salons) — inviting someone already staffed
  elsewhere must succeed, not error.

---

### Task 1: Project scaffold + slug rules

**Files:**
- Create: `package.json`, `tsconfig.json`, `next.config.ts`,
  `postcss.config.mjs`, `eslint.config.mjs`, `vitest.config.ts`,
  `app/layout.tsx`, `app/page.tsx`, `app/globals.css`, `.env.example`,
  `.gitignore`
- Create: `lib/slug.ts`
- Test: `lib/slug.test.ts`

**Interfaces:**
- Produces: `isReservedSlug(slug: string): boolean`,
  `validateSlug(slug: string): { valid: true } | { valid: false; error: string }`
  — used by Task 5's `createTenant`.

- [ ] **Step 1: Scaffold the Next.js app**

Run: `npx create-next-app@16 . --typescript --tailwind --eslint --app --src-dir=false --import-alias "@/*" --use-npm --no-turbopack`
Expected: project files exist; `npm run dev` boots on port 3000 without
error (stop it once confirmed).

- [ ] **Step 2: Add Vitest**

Run: `npm install -D vitest`, add `"test": "vitest run"` to
`package.json` scripts, create `vitest.config.ts` with the default
Node environment (no jsdom needed yet — no component tests in this
plan).

- [ ] **Step 3: Write the failing test**

```ts
// lib/slug.test.ts
import { describe, it, expect } from "vitest";
import { isReservedSlug, validateSlug } from "./slug";

describe("isReservedSlug", () => {
  it("flags reserved words", () => {
    expect(isReservedSlug("dashboard")).toBe(true);
    expect(isReservedSlug("barbearia-do-joao")).toBe(false);
  });
});

describe("validateSlug", () => {
  it("accepts lowercase letters, digits and hyphens, 3-40 chars", () => {
    expect(validateSlug("barbearia-do-joao")).toEqual({ valid: true });
  });
  it("rejects slugs shorter than 3 or longer than 40 characters", () => {
    expect(validateSlug("ab")).toEqual({ valid: false, error: "too_short" });
    expect(validateSlug("a".repeat(41))).toEqual({ valid: false, error: "too_long" });
  });
  it("rejects uppercase letters, spaces, and underscores", () => {
    expect(validateSlug("Barbearia Joao")).toEqual({ valid: false, error: "invalid_format" });
  });
  it("rejects reserved slugs", () => {
    expect(validateSlug("dashboard")).toEqual({ valid: false, error: "reserved" });
  });
});
```

- [ ] **Step 4: Run test to verify it fails**

Run: `npm test -- lib/slug.test.ts`
Expected: FAIL — `./slug` has no exported members `isReservedSlug`,
`validateSlug`.

- [ ] **Step 5: Implement `lib/slug.ts`**

```ts
export const RESERVED_SLUGS = [
  "login", "signup", "logout", "onboarding", "dashboard", "api",
  "admin", "static", "_next", "favicon.ico", "assets", "public",
];
```

`isReservedSlug(slug)` checks membership in `RESERVED_SLUGS`.
`validateSlug(slug)` checks, in order: length 3–40 → format
`/^[a-z0-9]+(-[a-z0-9]+)*$/` → not reserved; returns the first failing
error code (`too_short`, `too_long`, `invalid_format`, `reserved`) or
`{ valid: true }`.

- [ ] **Step 6: Run test to verify it passes**

Run: `npm test -- lib/slug.test.ts`
Expected: PASS, all 6 assertions.

- [ ] **Step 7: Commit**

```bash
git add -A
git commit -m "Scaffold Next.js app, add slug validation rules"
```

---

### Task 2: Supabase local stack + Prisma data layer

**Files:**
- Create: `prisma/schema.prisma`, `prisma/migrations/**` (generated),
  `supabase/config.toml` (generated by `supabase init`), `lib/db.ts`,
  `tests/helpers/resetDb.ts`
- Modify: `.env.example` (add `DATABASE_URL`, `SUPABASE_URL`,
  `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`), `.gitignore` (add
  `.env.local`, `supabase/.branches`, `supabase/.temp`)
- Test: `tests/db.test.ts`

**Interfaces:**
- Produces: `prisma` (singleton `PrismaClient`) from `lib/db.ts`, and
  `resetDb(): Promise<void>` from `tests/helpers/resetDb.ts` — every
  later task's tests call `resetDb()` in `beforeEach` to start from a
  clean database.
- Produces Prisma models: `Profile { id, email, fullName, phone,
  createdAt }`, `Tenant { id, slug, displayName, kind: TenantKind,
  createdAt }`, `TenantKind = SOLO | SALON`, `Staff { id, tenantId,
  profileId?, inviteEmail?, role: StaffRole, createdAt }`,
  `StaffRole = OWNER | MEMBER`, `Service { id, tenantId, name,
  durationMinutes, priceCents, createdAt }`, `StaffService { staffId,
  serviceId }` — every later task's Prisma calls use these exact model
  and field names.

- [ ] **Step 1: Start the local Supabase stack**

Run: `npx supabase init && npx supabase start`
Expected: Docker containers start; the command prints `API URL`,
`DB URL`, `anon key`, `service_role key`. Copy these into a local
`.env.local` (not committed).

- [ ] **Step 2: Add Prisma and point it at the local stack**

Run: `npm install prisma @prisma/client && npx prisma init --datasource-provider postgresql`
Set `datasource db { url = env("DATABASE_URL") }` in
`prisma/schema.prisma`, where `DATABASE_URL` is the local stack's
`DB URL` from Step 1.

- [ ] **Step 3: Write the Prisma schema**

```prisma
model Profile {
  id        String   @id @db.Uuid
  email     String   @unique
  fullName  String
  phone     String?
  createdAt DateTime @default(now())
  staff     Staff[]
}

enum TenantKind {
  SOLO
  SALON
}

model Tenant {
  id          String     @id @default(uuid()) @db.Uuid
  slug        String     @unique
  displayName String
  kind        TenantKind
  createdAt   DateTime   @default(now())
  staff       Staff[]
  services    Service[]
}

enum StaffRole {
  OWNER
  MEMBER
}

model Staff {
  id            String         @id @default(uuid()) @db.Uuid
  tenantId      String         @db.Uuid
  tenant        Tenant         @relation(fields: [tenantId], references: [id])
  profileId     String?        @db.Uuid
  profile       Profile?       @relation(fields: [profileId], references: [id])
  inviteEmail   String?
  role          StaffRole
  createdAt     DateTime       @default(now())
  staffServices StaffService[]

  @@unique([tenantId, profileId])
}

model Service {
  id              String         @id @default(uuid()) @db.Uuid
  tenantId        String         @db.Uuid
  tenant          Tenant         @relation(fields: [tenantId], references: [id])
  name            String
  durationMinutes Int
  priceCents      Int
  createdAt       DateTime       @default(now())
  staffServices   StaffService[]
}

model StaffService {
  staffId   String  @db.Uuid
  staff     Staff   @relation(fields: [staffId], references: [id])
  serviceId String  @db.Uuid
  service   Service @relation(fields: [serviceId], references: [id])

  @@id([staffId, serviceId])
}
```

- [ ] **Step 4: Run the migration**

Run: `npx prisma migrate dev --name init`
Expected: migration applies cleanly against the local stack; all five
tables exist.

- [ ] **Step 5: Write the failing test**

```ts
// tests/db.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { prisma } from "@/lib/db";
import { resetDb } from "./helpers/resetDb";

beforeEach(resetDb);

describe("prisma data layer", () => {
  it("creates and reads back a tenant", async () => {
    const tenant = await prisma.tenant.create({
      data: { slug: "barbearia-do-joao", displayName: "Barbearia do João", kind: "SOLO" },
    });
    const found = await prisma.tenant.findUniqueOrThrow({ where: { id: tenant.id } });
    expect(found.slug).toBe("barbearia-do-joao");
  });
});
```

- [ ] **Step 6: Run test to verify it fails**

Run: `npm test -- tests/db.test.ts`
Expected: FAIL — cannot resolve `@/lib/db` or `./helpers/resetDb`.

- [ ] **Step 7: Implement `lib/db.ts` and `tests/helpers/resetDb.ts`**

`lib/db.ts` exports a single `PrismaClient` instance, reused across hot
reloads in dev (standard `globalThis` singleton pattern).
`resetDb()` runs `TRUNCATE "StaffService", "Service", "Staff", "Tenant", "Profile" RESTART IDENTITY CASCADE` via `prisma.$executeRawUnsafe`.

- [ ] **Step 8: Run test to verify it passes**

Run: `npm test -- tests/db.test.ts`
Expected: PASS.

- [ ] **Step 9: Commit**

```bash
git add -A
git commit -m "Add Prisma schema and local Supabase data layer"
```

---

### Task 3: Profile upsert

**Files:**
- Create: `lib/profile.ts`
- Test: `lib/profile.test.ts`

**Interfaces:**
- Consumes: `prisma` (Task 2), `resetDb` (Task 2).
- Produces: `getOrCreateProfile(authUser: { id: string; email: string; fullName?: string }): Promise<Profile>` — used by Task 4's auth actions and Task 7's `claimPendingStaff`.

- [ ] **Step 1: Write the failing tests**

```ts
// lib/profile.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { getOrCreateProfile } from "./profile";
import { resetDb } from "../tests/helpers/resetDb";

beforeEach(resetDb);

describe("getOrCreateProfile", () => {
  it("creates a profile when none exists, defaulting fullName to the email's local part", async () => {
    const profile = await getOrCreateProfile({ id: "00000000-0000-0000-0000-000000000001", email: "joao@example.com" });
    expect(profile.fullName).toBe("joao");
    expect(profile.email).toBe("joao@example.com");
  });

  it("returns the existing profile unchanged on a second call", async () => {
    const first = await getOrCreateProfile({ id: "00000000-0000-0000-0000-000000000002", email: "ana@example.com", fullName: "Ana Silva" });
    const second = await getOrCreateProfile({ id: "00000000-0000-0000-0000-000000000002", email: "ana@example.com" });
    expect(second.fullName).toBe("Ana Silva");
    expect(second.id).toBe(first.id);
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- lib/profile.test.ts`
Expected: FAIL — `./profile` has no exported member `getOrCreateProfile`.

- [ ] **Step 3: Implement `getOrCreateProfile` in `lib/profile.ts`**

Use `prisma.profile.upsert`: on create, set `fullName` to
`authUser.fullName ?? authUser.email.split("@")[0]`; on update, pass an
empty update object so an existing row is never overwritten.

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- lib/profile.test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "Add profile upsert"
```

---

### Task 4: Supabase Auth wiring

**Files:**
- Create: `lib/supabase/server.ts`, `lib/supabase/client.ts`,
  `lib/auth.ts`, `app/actions/auth.ts`, `app/login/page.tsx`,
  `app/signup/page.tsx`, `tests/helpers/resetAuth.ts`
- Test: `lib/auth.test.ts`

**Interfaces:**
- Consumes: `getOrCreateProfile` (Task 3).
- Produces: `getCurrentProfile(): Promise<Profile | null>` from
  `lib/auth.ts` — used by every later page/action that needs "who is
  logged in." Produces server actions `signUpAction(email, password)`,
  `signInAction(email, password)`, `signOutAction()` from
  `app/actions/auth.ts`.

- [ ] **Step 1: Install Supabase client libraries**

Run: `npm install @supabase/supabase-js @supabase/ssr`

- [ ] **Step 2: Write the failing tests**

```ts
// lib/auth.test.ts
import { describe, it, expect, beforeEach, afterEach } from "vitest";
import { createClient } from "@supabase/supabase-js";
import { signUpAction } from "@/app/actions/auth";
import { getCurrentProfile } from "./auth";
import { resetDb } from "../tests/helpers/resetDb";
import { deleteTestUser } from "../tests/helpers/resetAuth";

const email = "test-auth@example.com";

beforeEach(resetDb);
afterEach(() => deleteTestUser(email));

describe("signUpAction", () => {
  it("creates a Supabase auth user and a matching Profile row", async () => {
    await signUpAction(email, "correct-horse-battery-staple");
    const admin = createClient(process.env.SUPABASE_URL!, process.env.SUPABASE_SERVICE_ROLE_KEY!);
    const { data } = await admin.auth.admin.listUsers();
    const authUser = data.users.find((u) => u.email === email);
    expect(authUser).toBeDefined();
  });
});

describe("getCurrentProfile", () => {
  it("returns null when there is no session", async () => {
    expect(await getCurrentProfile()).toBeNull();
  });
});
```

- [ ] **Step 3: Run tests to verify they fail**

Run: `npm test -- lib/auth.test.ts`
Expected: FAIL — `@/app/actions/auth` and `./auth` have no such exports.

- [ ] **Step 4: Implement the Supabase client factories and auth logic**

`lib/supabase/server.ts` and `lib/supabase/client.ts` follow
`@supabase/ssr`'s standard Next.js App Router cookie-based factories.
`signUpAction`/`signInAction` call `supabase.auth.signUp` /
`signInWithPassword`, then `getOrCreateProfile` with the resulting
user's `id`/`email`. `signOutAction` calls `supabase.auth.signOut`.
`getCurrentProfile` reads the current session via the server client and,
if present, calls `getOrCreateProfile`; returns `null` otherwise.

- [ ] **Step 5: Implement `tests/helpers/resetAuth.ts`**

`deleteTestUser(email: string): Promise<void>` looks up the user by
email via the admin client's `listUsers` and calls
`admin.auth.admin.deleteUser(id)` if found.

- [ ] **Step 6: Run tests to verify they pass**

Run: `npm test -- lib/auth.test.ts`
Expected: PASS.

- [ ] **Step 7: Build the login/signup pages**

`app/signup/page.tsx` and `app/login/page.tsx`: plain forms (email,
password) posting to `signUpAction`/`signInAction`.
Manual check: run `npm run dev`, sign up a real test user through the
UI, confirm a `Profile` row exists (`npx prisma studio`).

- [ ] **Step 8: Commit**

```bash
git add -A
git commit -m "Wire up Supabase Auth"
```

---

### Task 5: Tenant creation

**Files:**
- Create: `lib/tenants.ts`, `app/onboarding/page.tsx`,
  `app/actions/tenants.ts`
- Test: `lib/tenants.test.ts`

**Interfaces:**
- Consumes: `validateSlug`, `isReservedSlug` (Task 1), `prisma` (Task 2),
  `getCurrentProfile` (Task 4).
- Produces: `createTenant(input: { profileId: string; displayName: string; slug: string; kind: "SOLO" | "SALON" }): Promise<Tenant>` and error classes `SlugReservedError`, `SlugTakenError` from
  `lib/tenants.ts` — used by Task 7, Task 8, Task 9.

- [ ] **Step 1: Write the failing tests**

```ts
// lib/tenants.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { createTenant, SlugReservedError, SlugTakenError } from "./tenants";
import { prisma } from "@/lib/db";
import { resetDb } from "../tests/helpers/resetDb";

beforeEach(resetDb);

const profileId = "00000000-0000-0000-0000-000000000001";

describe("createTenant", () => {
  it("creates a tenant and an OWNER staff row for the given profile", async () => {
    const tenant = await createTenant({ profileId, displayName: "Barbearia do João", slug: "barbearia-do-joao", kind: "SOLO" });
    const owner = await prisma.staff.findFirstOrThrow({ where: { tenantId: tenant.id } });
    expect(owner.profileId).toBe(profileId);
    expect(owner.role).toBe("OWNER");
  });

  it("throws SlugReservedError for a reserved slug", async () => {
    await expect(createTenant({ profileId, displayName: "X", slug: "dashboard", kind: "SOLO" })).rejects.toBeInstanceOf(SlugReservedError);
  });

  it("throws SlugTakenError when the slug already exists", async () => {
    await createTenant({ profileId, displayName: "X", slug: "taken-slug", kind: "SOLO" });
    await expect(createTenant({ profileId, displayName: "Y", slug: "taken-slug", kind: "SALON" })).rejects.toBeInstanceOf(SlugTakenError);
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- lib/tenants.test.ts`
Expected: FAIL — `./tenants` has no such exports.

- [ ] **Step 3: Implement `createTenant` in `lib/tenants.ts`**

Validate the slug with `validateSlug`/`isReservedSlug` first, throwing
`SlugReservedError`/a generic validation error as appropriate; then run
`prisma.$transaction` creating the `Tenant` and an `OWNER` `Staff` row
for `profileId`. Catch Prisma's unique-constraint error (`P2002`) on
the slug and re-throw as `SlugTakenError`.

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- lib/tenants.test.ts`
Expected: PASS.

- [ ] **Step 5: Build the onboarding page**

`app/actions/tenants.ts` wraps `createTenant` as a server action using
`getCurrentProfile` for `profileId`. `app/onboarding/page.tsx`: a form
(display name, slug, kind radio SOLO/SALON) posting to it, redirecting
to `/dashboard/{slug}` on success and showing the thrown error's message
otherwise.
Manual check: via `npm run dev`, create a tenant, confirm it shows in
`npx prisma studio`; try a reserved and a duplicate slug and confirm
both are rejected with a readable message.

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "Add tenant creation with slug validation"
```

---

### Task 6: Tenant-scoped access control

**Files:**
- Create: `lib/staff-context.ts`
- Test: `lib/staff-context.test.ts`

**Interfaces:**
- Consumes: `prisma` (Task 2).
- Produces: `requireStaffMembership(profileId: string, tenantId: string): Promise<Staff>` (throws `NotTenantMemberError`) and
  `listTenantsForProfile(profileId: string): Promise<Tenant[]>` from
  `lib/staff-context.ts` — every later tenant-scoped mutation (Task 7,
  Task 8) calls `requireStaffMembership` first; the dashboard listing
  page calls `listTenantsForProfile`.

- [ ] **Step 1: Write the failing tests**

```ts
// lib/staff-context.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { requireStaffMembership, listTenantsForProfile, NotTenantMemberError } from "./staff-context";
import { createTenant } from "./tenants";
import { resetDb } from "../tests/helpers/resetDb";

beforeEach(resetDb);

const ownerId = "00000000-0000-0000-0000-000000000001";
const strangerId = "00000000-0000-0000-0000-000000000002";

describe("requireStaffMembership", () => {
  it("resolves with the staff row for a tenant's owner", async () => {
    const tenant = await createTenant({ profileId: ownerId, displayName: "X", slug: "x-salon", kind: "SALON" });
    const staff = await requireStaffMembership(ownerId, tenant.id);
    expect(staff.role).toBe("OWNER");
  });

  it("throws NotTenantMemberError for a profile with no staff row on that tenant", async () => {
    const tenant = await createTenant({ profileId: ownerId, displayName: "X", slug: "x-salon-2", kind: "SALON" });
    await expect(requireStaffMembership(strangerId, tenant.id)).rejects.toBeInstanceOf(NotTenantMemberError);
  });
});

describe("listTenantsForProfile", () => {
  it("returns an empty array for a profile with no tenants", async () => {
    expect(await listTenantsForProfile(strangerId)).toEqual([]);
  });

  it("returns every tenant the profile is staff at", async () => {
    const tenant = await createTenant({ profileId: ownerId, displayName: "X", slug: "x-salon-3", kind: "SALON" });
    const tenants = await listTenantsForProfile(ownerId);
    expect(tenants.map((t) => t.id)).toEqual([tenant.id]);
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- lib/staff-context.test.ts`
Expected: FAIL — `./staff-context` has no such exports.

- [ ] **Step 3: Implement `lib/staff-context.ts`**

`requireStaffMembership` does `prisma.staff.findFirst({ where: { tenantId, profileId } })`, throwing `NotTenantMemberError` if null.
`listTenantsForProfile` does `prisma.tenant.findMany({ where: { staff: { some: { profileId } } } })`.

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- lib/staff-context.test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "Add tenant-scoped access control"
```

---

### Task 7: Staff invites

**Files:**
- Create: `lib/staff-invite.ts`
- Modify: `app/actions/auth.ts` (call `claimPendingStaff` after profile
  creation in `signUpAction`)
- Test: `lib/staff-invite.test.ts`

**Interfaces:**
- Consumes: `prisma` (Task 2), `Profile` (Task 3).
- Produces: `inviteStaff(tenantId: string, email: string): Promise<Staff>` (throws `SoloTenantFullError`) and
  `claimPendingStaff(profile: Profile): Promise<Staff[]>` from
  `lib/staff-invite.ts`.

- [ ] **Step 1: Write the failing tests**

```ts
// lib/staff-invite.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { inviteStaff, claimPendingStaff, SoloTenantFullError } from "./staff-invite";
import { createTenant } from "./tenants";
import { prisma } from "@/lib/db";
import { resetDb } from "../tests/helpers/resetDb";

beforeEach(resetDb);
const ownerId = "00000000-0000-0000-0000-000000000001";

describe("inviteStaff", () => {
  it("links an existing profile by email on a SALON tenant", async () => {
    const tenant = await createTenant({ profileId: ownerId, displayName: "X", slug: "salon-a", kind: "SALON" });
    const existing = await prisma.profile.create({ data: { id: "00000000-0000-0000-0000-000000000003", email: "maria@example.com", fullName: "Maria" } });
    const staff = await inviteStaff(tenant.id, existing.email);
    expect(staff.profileId).toBe(existing.id);
    expect(staff.role).toBe("MEMBER");
  });

  it("creates a pending staff row (no profile yet) when the email has no profile", async () => {
    const tenant = await createTenant({ profileId: ownerId, displayName: "X", slug: "salon-b", kind: "SALON" });
    const staff = await inviteStaff(tenant.id, "future@example.com");
    expect(staff.profileId).toBeNull();
    expect(staff.inviteEmail).toBe("future@example.com");
  });

  it("throws SoloTenantFullError when inviting to a SOLO tenant that already has a staff member", async () => {
    const tenant = await createTenant({ profileId: ownerId, displayName: "X", slug: "solo-a", kind: "SOLO" });
    await expect(inviteStaff(tenant.id, "someone@example.com")).rejects.toBeInstanceOf(SoloTenantFullError);
  });

  it("allows the same email to be invited to two different tenants", async () => {
    const tenantA = await createTenant({ profileId: ownerId, displayName: "A", slug: "salon-c", kind: "SALON" });
    const tenantB = await createTenant({ profileId: ownerId, displayName: "B", slug: "salon-d", kind: "SALON" });
    await expect(inviteStaff(tenantA.id, "freelancer@example.com")).resolves.toBeDefined();
    await expect(inviteStaff(tenantB.id, "freelancer@example.com")).resolves.toBeDefined();
  });
});

describe("claimPendingStaff", () => {
  it("links pending staff rows matching the profile's email", async () => {
    const tenant = await createTenant({ profileId: ownerId, displayName: "X", slug: "salon-e", kind: "SALON" });
    await inviteStaff(tenant.id, "late-signup@example.com");
    const profile = await prisma.profile.create({ data: { id: "00000000-0000-0000-0000-000000000004", email: "late-signup@example.com", fullName: "Late" } });
    const claimed = await claimPendingStaff(profile);
    expect(claimed).toHaveLength(1);
    expect(claimed[0].profileId).toBe(profile.id);
    expect(claimed[0].inviteEmail).toBeNull();
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- lib/staff-invite.test.ts`
Expected: FAIL — `./staff-invite` has no such exports.

- [ ] **Step 3: Implement `lib/staff-invite.ts`**

`inviteStaff`: load the tenant; if `kind === "SOLO"` and a `Staff` row
already exists for it, throw `SoloTenantFullError`. Otherwise look up a
`Profile` by `email`; create a `Staff` row with `role: "MEMBER"` and
either `profileId` set (profile found) or `inviteEmail` set (not found).
`claimPendingStaff`: `prisma.staff.updateMany({ where: { inviteEmail: profile.email, profileId: null }, data: { profileId: profile.id, inviteEmail: null } })`, then return the updated rows via a follow-up `findMany`.

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- lib/staff-invite.test.ts`
Expected: PASS.

- [ ] **Step 5: Wire claiming into signup**

Modify `signUpAction` (`app/actions/auth.ts`) to call
`claimPendingStaff(profile)` right after `getOrCreateProfile` resolves.

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "Add staff invites and pending-invite claiming"
```

---

### Task 8: Service management

**Files:**
- Create: `lib/services.ts`, `app/actions/services.ts`,
  `app/dashboard/[slug]/services/page.tsx`
- Test: `lib/services.test.ts`

**Interfaces:**
- Consumes: `requireStaffMembership` (Task 6), `prisma` (Task 2).
- Produces: `createService(profileId: string, tenantId: string, input: { name: string; durationMinutes: number; priceCents: number }): Promise<Service>`,
  `assignServiceToStaff(profileId: string, tenantId: string, serviceId: string, staffId: string): Promise<StaffService>`,
  `listServicesForTenant(tenantId: string): Promise<Service[]>` from
  `lib/services.ts`.

- [ ] **Step 1: Write the failing tests**

```ts
// lib/services.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { createService, assignServiceToStaff, listServicesForTenant } from "./services";
import { createTenant } from "./tenants";
import { requireStaffMembership, NotTenantMemberError } from "./staff-context";
import { resetDb } from "../tests/helpers/resetDb";

beforeEach(resetDb);
const ownerId = "00000000-0000-0000-0000-000000000001";
const strangerId = "00000000-0000-0000-0000-000000000002";

describe("createService", () => {
  it("creates a service for the tenant when called by its owner", async () => {
    const tenant = await createTenant({ profileId: ownerId, displayName: "X", slug: "svc-a", kind: "SOLO" });
    const service = await createService(ownerId, tenant.id, { name: "Corte", durationMinutes: 30, priceCents: 5000 });
    expect(service.tenantId).toBe(tenant.id);
    expect((await listServicesForTenant(tenant.id)).map((s) => s.id)).toContain(service.id);
  });

  it("throws NotTenantMemberError when called by a non-member", async () => {
    const tenant = await createTenant({ profileId: ownerId, displayName: "X", slug: "svc-b", kind: "SOLO" });
    await expect(createService(strangerId, tenant.id, { name: "Corte", durationMinutes: 30, priceCents: 5000 })).rejects.toBeInstanceOf(NotTenantMemberError);
  });
});

describe("assignServiceToStaff", () => {
  it("links a service to a staff row of the same tenant", async () => {
    const tenant = await createTenant({ profileId: ownerId, displayName: "X", slug: "svc-c", kind: "SOLO" });
    const service = await createService(ownerId, tenant.id, { name: "Corte", durationMinutes: 30, priceCents: 5000 });
    const owner = await requireStaffMembership(ownerId, tenant.id);
    const link = await assignServiceToStaff(ownerId, tenant.id, service.id, owner.id);
    expect(link.staffId).toBe(owner.id);
    expect(link.serviceId).toBe(service.id);
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- lib/services.test.ts`
Expected: FAIL — `./services` has no such exports.

- [ ] **Step 3: Implement `lib/services.ts`**

Every function calls `requireStaffMembership(profileId, tenantId)`
first (letting `NotTenantMemberError` propagate). `createService`
does `prisma.service.create`. `assignServiceToStaff` does
`prisma.staffService.create` with a composite key on
`(staffId, serviceId)`. `listServicesForTenant` takes no profile — it's
used by the public tenant page (Task 9) too, where there's no acting
staff member.

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- lib/services.test.ts`
Expected: PASS.

- [ ] **Step 5: Build the dashboard services page**

`app/actions/services.ts` wraps `createService`/`assignServiceToStaff`
as server actions using `getCurrentProfile` for `profileId`.
`app/dashboard/[slug]/services/page.tsx`: lists the tenant's services
and a form to add one.
Manual check: via `npm run dev`, add a service as the tenant's owner,
confirm it appears; confirm a second logged-in user with no staff row
on that tenant gets a rejected/error response if they try the same
action.

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "Add service management"
```

---

### Task 9: Public tenant page

**Files:**
- Create: `lib/tenant-page.ts`, `app/[slug]/page.tsx`
- Test: `lib/tenant-page.test.ts`

**Interfaces:**
- Consumes: `prisma` (Task 2), `listServicesForTenant` (Task 8).
- Produces: `getTenantPageData(slug: string): Promise<{ tenant: Tenant; services: Service[] } | null>` from `lib/tenant-page.ts`.

- [ ] **Step 1: Write the failing tests**

```ts
// lib/tenant-page.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { getTenantPageData } from "./tenant-page";
import { createTenant } from "./tenants";
import { createService } from "./services";
import { resetDb } from "../tests/helpers/resetDb";

beforeEach(resetDb);
const ownerId = "00000000-0000-0000-0000-000000000001";

describe("getTenantPageData", () => {
  it("returns the tenant and its services for a known slug", async () => {
    const tenant = await createTenant({ profileId: ownerId, displayName: "Barbearia do João", slug: "barbearia-do-joao", kind: "SOLO" });
    await createService(ownerId, tenant.id, { name: "Corte", durationMinutes: 30, priceCents: 5000 });
    const page = await getTenantPageData("barbearia-do-joao");
    expect(page?.tenant.displayName).toBe("Barbearia do João");
    expect(page?.services).toHaveLength(1);
  });

  it("returns null for an unknown slug", async () => {
    expect(await getTenantPageData("does-not-exist")).toBeNull();
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test -- lib/tenant-page.test.ts`
Expected: FAIL — `./tenant-page` has no such exports.

- [ ] **Step 3: Implement `lib/tenant-page.ts`**

`getTenantPageData` does `prisma.tenant.findUnique({ where: { slug } })`; if null, return `null`; otherwise return `{ tenant, services: await listServicesForTenant(tenant.id) }`.

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test -- lib/tenant-page.test.ts`
Expected: PASS.

- [ ] **Step 5: Build the page**

`app/[slug]/page.tsx`: calls `getTenantPageData(params.slug)`; calls
Next's `notFound()` if it returns `null`; otherwise renders
`displayName`, `kind`, and the services list (name, duration, price).
Manual check: via `npm run dev`, visit a real tenant's slug and an
unknown slug, confirm the former renders the tenant and the latter
404s.

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "Add public tenant page"
```
