# Vizuh — Design Doc

## Intent & why

Vizuh (vizuh.com.br) is a two-sided marketplace + SaaS platform for the
Brazilian beauty/grooming industry (salons and independent professionals —
barbeiros, manicures, etc.).

- **Consumer side:** people search for a nearby professional or salon, see
  services, offers and real-time availability, and book and pay in one
  place.
- **Business side:** vizuh is a licensed product. Salons and independent
  professionals ("tenants") pay vizuh a subscription to run their booking,
  staff schedules, retail storefront, and client marketing, without
  managing any hosting or software themselves.
- Vizuh also acts as the **payment facilitator** for client payments:
  money is split automatically to each tenant's own account, and vizuh
  takes a transaction fee on top of the subscription.

Paulo owns this build end-to-end. The plan is to launch small — one
city/region, a lean feature set — and expand based on real usage rather
than building everything up front.

## Goals

- Consumers can find nearby salons/professionals, see services, prices and
  real-time availability, and book instantly.
- Consumers can pay in-app via PIX, card, or vizuh's own in-app wallet
  balance; money is split automatically to the tenant's own account.
- Tenants can manage: their profile and offers, staff and individual
  schedules/services, bookings, a small retail storefront, and email
  marketing to their own client list.
- Vizuh charges tenants a monthly subscription **and** a transaction fee
  on each split payment.
- Ships as one Next.js web app, installable as a PWA — no native app at
  launch.
- Multi-tenant from day one: both solo professionals (one calendar) and
  multi-staff salons (per-staff schedules/services) are first-class.

## Non-goals (for now)

- Native iOS/Android apps — may come later if traction justifies it.
- E-commerce beyond each tenant's own retail products — no vizuh-wide
  catalog or cross-tenant storefront.
- WhatsApp/SMS notifications — likely fast-follow, not MVP (email only at
  first).
- Multi-country or multi-currency support — Brazil only, BRL only.
- Multi-location chains under one login — each physical location is its
  own tenant for now; can be revisited if demand shows up.

## Anti-goals

- Requiring each new tenant to pre-configure their own payment gateway
  before they can accept online payments — friction like that kills
  marketplace onboarding.
- Coupling booking/e-commerce domain logic so tightly to one payment
  facilitator that swapping PSPs later means rewriting those domains. The
  ledger and booking models should stay PSP-agnostic even though Pagar.me
  is the pick now.
- Treating the wallet balance as a cosmetic counter instead of a real
  ledger — money correctness matters even at small scale.

## Constraints

- Brazilian payment rails: PIX and cards are mandatory; the PSP must
  support splitting one payment across many small recipients, each
  needing its own onboarding/KYC.
- Pagar.me's split-payment recipients need a CNPJ, not a bare CPF. MEI
  (Microempreendedor Individual) satisfies this: it's a free, ~10-minute
  online registration, and barbeiro/manicure/cabeleireiro are explicitly
  eligible MEI categories — so this is an onboarding step for informal
  professionals, not a dead end.
- Tenants are explicitly sold "no hosting or software management worries"
  — the stack has to stay managed and low-ops to honor that.
- Existing convention: `aplicash` already uses Next.js + Prisma. Vizuh
  follows a related but not identical stack (adds Supabase for managed
  infra Prisma alone doesn't give you).
- GitHub: public repos under the `lehnerlabs-dev` account, matching
  `aplicash` and `bazaar-oseu`.

## Approaches considered

1. **Supabase-only** (Postgres/Auth/Storage/Realtime, queried directly via
   the Supabase client, no ORM). Fast, but loses type-safe migrations and
   breaks from the query patterns already used on `aplicash`.
2. **Self-managed Postgres + Prisma + Auth.js** (`aplicash`'s exact
   stack). Full control, but means rebuilding storage, realtime, and
   tenant-isolation logic that Supabase provides for free — not worth it
   for a marketplace where staying unblocked matters more than owning the
   infra.
3. **Supabase (Postgres/Auth/Storage/Realtime/RLS) + Prisma on top for
   schema/migrations/typed queries** (chosen). Managed infra for the
   pieces that are genuinely annoying to self-host, with the same
   ORM/migration convention already used on `aplicash`.

For payments, **Mercado Pago Marketplace** was considered over **Pagar.me**
— bigger brand recognition and consumers may already hold a Mercado Pago
wallet balance — but its marketplace/split API is clunkier to integrate
and doesn't cleanly also handle vizuh's own subscription billing in the
same vendor. Pagar.me was chosen; Mercado Pago is worth revisiting later
if data shows consumers want to pay from an existing Mercado Pago balance.

## Decisions made

- **Framework:** Next.js (App Router), one app, route groups separating
  the consumer marketplace from the tenant dashboard.
- **Data/infra:** Supabase (Postgres + Auth + Storage + Realtime + RLS);
  Prisma on top for schema, migrations, and typed queries.
- **Geo search:** PostGIS (via Supabase) for "near me" search; MVP can
  start with a simple lat/lng + radius query before anything fancier.
- **Payments:** Pagar.me as payment facilitator — split payments
  (client → tenant), PIX, cards, and recurring billing for vizuh's own
  subscription charges to tenants, all through one vendor.
- **Wallet:** a custom ledger (tables in vizuh's own Postgres, not
  PSP-provided) for in-app balance, top-ups, spends, and refunds.
- **Revenue model:** monthly subscription per tenant + a transaction fee
  taken from each split payment.
- **Newsletter:** per-tenant tool — each salon emails its own client list
  (promos, birthday reminders, confirmations). Not a vizuh-wide
  newsletter at this stage.
- **E-commerce:** retail products scoped to each tenant's own small
  storefront (pickup/delivery), not a cross-tenant catalog.
- **Tenancy:** both solo professionals (single calendar) and multi-staff
  salons (per-staff schedules/services) supported from day one.
- **Platform:** web-only, installable PWA; no native apps at launch.
- **Payout eligibility:** tenants must hold a CNPJ/MEI to receive online
  payments. Tenants without one are guided to register MEI during
  onboarding (free, ~10 minutes, covers the target professions).
- **Tenant lifecycle:** a tenant can create their profile, services and
  calendar, and appear in the marketplace, as soon as they sign up. The
  "pay online" option on their bookings only turns on once their Pagar.me
  payout recipient is approved; before that, bookings can still happen
  without online payment (e.g. pay in person) — tenants aren't fully
  blocked out of the marketplace while payout approval is pending.
- **Tenant public identity:** each tenant gets a branded slug page (e.g.
  `vizuh.com.br/barbearia-do-joao`) rather than a subdomain or being just
  a listing inside the marketplace search — no DNS/SSL overhead, still
  feels like "their page."
- **Invoicing:** each tenant issues their own nota fiscal/NFS-e for
  services rendered, same as they would off-platform today. Vizuh only
  invoices tenants for its own subscription + transaction fee; it does
  not automate client-facing service invoicing at this stage.
- **Wallet settlement:** a top-up is charged once via Pagar.me, but the
  resulting balance gets spent later across possibly many different
  tenants, so a wallet spend can't reuse the original charge's split.
  The ledger tracks "owed to tenant X" entries, settled by a separate
  payout transfer when spent.
- **Booking concurrency:** a short reservation hold (TTL) from the start
  of checkout, plus a DB-level uniqueness constraint on
  (staff/resource, time slot), prevents double-booking.
- **Source control:** repo `vizuh`, local at `paulo-projects/vizuh`,
  pushed to GitHub as `lehnerlabs-dev/vizuh` (public, matching existing
  convention), committed incrementally as work lands.

## What's left to the builder

- Exact DB schema: tenants, staff, services, bookings/slots, orders,
  wallet ledger entries, payout records, etc.
- Concrete geo-search implementation (bounding box vs. PostGIS radius
  query) given the MVP will likely launch in a single city.
- Exact Pagar.me integration flow: the recipient (tenant) onboarding UX
  itself, webhook handling, retry/reconciliation logic for split
  payments.
- Visual/UI design direction — not yet discussed; needs its own pass.
- Subscription pricing tiers and the transaction fee percentage.
- Notification channels beyond email (WhatsApp/SMS) — explicitly
  deferred, to revisit once MVP is live.
- Mechanics of "offers"/promos (how a tenant creates and a client redeems
  a discount) — to be defined during planning.
- Detailed auth flows: separate login experiences for consumers, tenant
  owners, and staff members under a tenant.
