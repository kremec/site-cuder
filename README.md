# Senčila Cuder

## Development

Use Bun and Node.js 22.23.4 or newer. Install the locked dependencies with
`bun install --frozen-lockfile`.

- `bun run dev` starts the local development server.
- `bun run check` checks Astro and TypeScript.
- `bun run build` generates the static site in `dist/`.
- `bun run preview` serves the last static build.
- `bun run verify` checks formatting, audits dependencies, runs type checks and builds the site.

Development runs the local Cloudflare Worker with Wrangler. Static preview
does not run the contact endpoint. Verification also runs the Business Profile
sync tests without contacting Google or PostHog.

## Shareable previews

Cloudflare Workers Builds deploys pushes to feature branches as Worker Previews.
The stable `workers.dev` URL updates on each push and appears in the Cloudflare
Worker's **Previews** tab and on the GitHub pull request. Only `develop` deploys
to the production website.

To deploy the current branch manually after `bunx wrangler login`, run
`bunx wrangler preview`.

Previews intentionally omit production email and queue bindings. The pages work,
but submitting the contact form returns an error and does not send an email.

## Business Profile analytics

The `Sync Google Business Profile` GitHub Actions workflow imports performance
data into PostHog daily at 07:23 UTC. It reads Google data; it never edits listings.
Repository secrets `GOOGLE_BUSINESS_PROFILE_CLIENT` (downloaded Desktop client
JSON) and `GOOGLE_BUSINESS_PROFILE_REFRESH_TOKEN` authorize it. Repository variable
`GBP_LOCATION` selects the business (`locations/<id>`).

Each run refreshes the two previous calendar months and the current month;
**Run workflow → start_date** allows an earlier backfill. Google search terms are
imported for completed months, including privacy thresholds. Snapshot queries in
`scripts/business-profile-*.sql` select the latest data per date/month, so reruns
and corrected figures do not inflate totals. They follow the dashboard's selected
calendar month. Views sum Google's daily device/platform counts, not unique
monthly people; button clicks do not prove calls, visits or sales.

GitHub disables schedules in public repositories after 60 days without repository
activity. Re-enable this workflow under Actions if that happens; a backfill can
recover the missed period.
