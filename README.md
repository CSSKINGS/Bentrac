# Bentrac Trading Enterprise

Quotation-led catalogue website and protected content-management system for Bentrac Trading Enterprise. It includes the public product catalogue, category and delivery-area pages, quotation basket, contact and quotation forms, protected product/supplier/customer-request administration, supplier CSV imports, notification retries and search/business-detail controls.

## Technology

- TanStack Start, TanStack Router and React 19
- TypeScript and Tailwind CSS 4
- Lovable Cloud for the PostgreSQL database, authentication, storage and server runtime
- Vitest for rule and component tests
- Lovable image-asset pointers for supplier product photographs; public/category images are in `public/images`

## Run locally

Use Bun and a current Node.js runtime.

```sh
bun install
bun run dev
```

The development server listens on `http://localhost:8080`.

```sh
bun test                 # rule and component tests
bun run build            # production build
bun run preview          # serve the production build
```

Do not commit `.env`, `.dev.vars`, credentials, session files, database exports or customer-request exports.

## Configuration

The application reads these server settings at runtime:

- `SUPABASE_URL`
- `SUPABASE_PUBLISHABLE_KEY`
- `LOVABLE_API_KEY` for platform email/workflow services
- `LOVABLE_SEND_URL` when the platform email sender supplies it
- `LOVABLE_DB_MIGRATION_URL` only for local Drizzle migration tooling

On Lovable Cloud, the platform supplies the available runtime settings. The service-role key and database password are not available to Lovable Cloud users; do not invent them or place them in source code. Never expose server secrets through `VITE_` variables.

The public canonical origin is configured in `src/lib/site.ts` as `https://bentractrading.co.za`. Change it only when the real public website address changes.

## Database and storage

- `drizzle/schema.ts` describes the application schema.
- `drizzle/migrations/` contains the ordered SQL migrations, including catalogue, quotation, staff-role, private sourcing, notification and search-field changes.
- Apply migrations in filename order to an empty database. Back up an existing database before applying migrations to it.
- Product, category and page content is loaded from the database; the ZIP does not contain customer information or a database dump.
- Private supplier costs, supplier details, quotations, enquiries and staff roles are protected by server checks and row-level security.
- Public sign-up is disabled. An authorised Super Administrator must grant staff roles.

## Images and imports

- Local category and website photographs are in `public/images` with AVIF/WebP size variants.
- Files ending in `.asset.json` are Lovable CDN asset pointers, not credentials. Keep each pointer with the source code so the Lovable build can resolve the corresponding authorised supplier photograph.
- Supplier and category photograph provenance is recorded in `.lovable/imports/`.
- The four products documented in `roadmap.md` still await exact authorised photographs; do not substitute different colours, sizes or generated illustrations.

## Publishing on Lovable

1. Import or open the source in Lovable and connect the project to its Lovable Cloud backend.
2. Run the production build and tests.
3. Confirm the public canonical origin, business details and administrator account.
4. Configure and verify the email sending domain before relying on live owner notifications.
5. Publish from Lovable, then test the published quotation, contact, sign-in and email flows.
6. Submit `https://bentractrading.co.za/sitemap.xml` in Google Search Console and Bing Webmaster Tools after DNS and hosting are live.

The preview and published app share one Lovable Cloud instance. Be careful when testing administrator writes: use a temporary test account and do not alter genuine customer or catalogue records.

## Operations still requiring the owner

See `roadmap.md` for the current list. Important owner-side items include entering the real street address and opening hours, accepting the administrator invitation, verifying the sending domain, supplying four missing exact product photographs, and providing genuine Google Business Profile/review links. No address, hours, reviews, prices or stock claims should be invented.
