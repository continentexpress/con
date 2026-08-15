# Continent Express — Website (v1)

Next.js 16 (App Router) + TypeScript + Tailwind v4. Bilingual (EN/PT), mobile-first,
navy/gold/cream editorial design. This is the "quote/consultation engine" milestone —
no live flight/hotel booking yet, on purpose (see the roadmap below).

## What's included

- **Homepage** (`/`) — hero with an animated route board, personal vs. corporate paths,
  services grid, quote request form, corporate travel, visa consultancy, destinations
  (tabbed by region), testimonials (honest empty state), WhatsApp banner, trust/contact
  section, footer.
- **Dedicated pages**: `/services`, `/corporate`, `/destinations`, `/visa`, `/quote`, `/contact`.
- **Quote form** that:
  - Inserts into Supabase (`leads` table) when `NEXT_PUBLIC_SUPABASE_URL` /
    `NEXT_PUBLIC_SUPABASE_ANON_KEY` are set, **or**
  - Falls back to opening a pre-filled WhatsApp chat when Supabase isn't configured yet.
  - Either way, a "Continue on WhatsApp" link is always offered.
- **EN / PT language toggle** (persisted in `localStorage`), covering nav, all section
  copy, and the form.
- Floating WhatsApp button, mobile hamburger nav, reduced-motion support, visible focus states.

## Getting started

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Connecting Supabase (optional, for now)

1. Create a project at supabase.com.
2. In the SQL editor, run `supabase/schema.sql` — creates a `leads` table with
   row-level security that allows the public site to INSERT new leads only.
3. Copy `.env.local.example` to `.env.local` and fill in your project URL and anon key.
4. Restart `npm run dev`. The quote form will now save to Supabase (and still offer
   the WhatsApp link).

Until you do this, the site works exactly the same for visitors — the form just goes
straight to WhatsApp instead of a database.

## Editing content

- **Text & translations**: `lib/dictionary.ts` — one object per language, same keys.
- **Destinations, services, routes board, contact info**: `lib/content.ts`.
  Update `CONTACT.whatsappNumber`, `CONTACT.email`, `CONTACT.office` there first.
- **Colors/fonts**: CSS variables and `@theme` tokens in `app/globals.css`
  (navy/gold/cream palette, Fraunces + Public Sans + IBM Plex Mono).
- **Sections**: one component per section in `components/`.

## Deploying

- **Hosting**: push this repo to GitHub and import it in Vercel — zero config needed,
  Next.js is auto-detected. Add the two Supabase env vars in the Vercel project settings
  once you've connected Supabase.
- **Domain/DNS**: point your domain at Vercel through Cloudflare (proxy off, or
  "DNS only", for the CNAME Vercel gives you — Vercel issues its own SSL cert).
- **Email**: set up `info@continentexpress...` (or your real domain) separately with
  a provider like Google Workspace or Zoho Mail — not part of this codebase.

## Admin dashboard (staff lead pipeline)

Once Supabase is connected (see above) and you've created at least one staff login
(Authentication → Users in the Supabase dashboard — email + password is enough for v1),
staff can sign in at `/admin/login` and manage leads at `/admin`:

- Filter leads by status, or search by name/contact/destination.
- Change status inline: `new → contacted → quote_sent → negotiating → confirmed → paid → completed`.
- Expand a lead ("Manage") to set the quote amount, assign a consultant, and add notes.
- A quiet "Staff Login" link sits in the site footer.

There's no per-consultant permission split in v1 — any signed-in staff account can see and
edit every lead (see the RLS policies in `supabase/schema.sql` if you want to restrict that
later). If Supabase isn't connected yet, `/admin` just explains what to set up rather than
erroring.

## Roadmap (per the agreed plan)

1. ✅ **Milestone 1** — premium homepage + subpages, quote/consultation engine, WhatsApp
   as the primary conversion channel.
2. ✅ **Milestone 2 (this update)** — admin dashboard: sign in, view leads, move them through
   the pipeline, record quote amount and assigned consultant.
3. **Customer accounts** — request → quote → approve → pay → itinerary → manage trip.
4. **Payments** — added once the quote workflow is proven, not before.
5. **Live flight/hotel inventory** — only after real booking volume justifies the
   GDS/hotel API integration cost.

## Project structure

```text
continent-express/
├── app/
│   ├── page.tsx            # homepage
│   ├── layout.tsx          # fonts, metadata, language provider
│   ├── globals.css         # design tokens (navy/gold/cream)
│   ├── services/page.tsx
│   ├── corporate/page.tsx
│   ├── destinations/page.tsx
│   ├── visa/page.tsx
│   ├── quote/page.tsx
│   ├── contact/page.tsx
│   └── admin/
│       ├── page.tsx         # lead pipeline (protected)
│       └── login/page.tsx   # staff sign-in
├── components/
│   ├── Navbar.tsx  Hero.tsx  Paths.tsx  Services.tsx
│   ├── QuoteForm.tsx  Corporate.tsx  Visa.tsx  Destinations.tsx
│   ├── Testimonials.tsx  WhatsAppBanner.tsx  Trust.tsx  Footer.tsx
│   ├── FloatingWhatsApp.tsx  PageHeader.tsx  ui.tsx
├── lib/
│   ├── dictionary.ts        # EN/PT copy
│   ├── content.ts           # destinations, services, routes, contact info
│   ├── LanguageContext.tsx  # language state + t()
│   └── supabase.ts          # Supabase client (safe when unconfigured)
├── supabase/
│   └── schema.sql           # leads table + RLS policy
├── .env.local.example
└── package.json
```
