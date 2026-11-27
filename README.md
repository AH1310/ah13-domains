# AH13 Domains

A fresh Arabic subdomain marketplace for `*.ah13-ar.com`, built with Cloudflare Workers, static HTML assets and Supabase.

## Included
- Responsive Arabic homepage, live catalog search and booking form.
- Private admin dashboard with site listings, activation controls and booking status management.
- Only `ah10med2013@gmail.com` can create an admin session. Sign-in uses Supabase Auth; there is no public sign-up form.
- A per-site HTTPS origin is stored in Supabase and served through that site's subdomain.
- Booking requests are collected for admin follow-up. No payment gateway or automatic domain registrar is included.

## 1. Supabase setup
1. In the existing project, open SQL Editor and run `supabase.sql`. It preserves existing rows, adds marketplace fields and tables, and restricts direct client table access.
2. In Authentication, create or confirm the owner account `ah10med2013@gmail.com`. Keep public sign-ups disabled.
3. Keep the Supabase secret key in Cloudflare Secrets only. Do not put it in these files.

## 2. Cloudflare bindings
Set these for Production (and Preview only if needed):
- `SUPABASE_URL` — project URL as a regular variable.
- `SUPABASE_PUBLISHABLE_KEY` — publishable key as a regular variable.
- `SUPABASE_SECRET_KEY` — secret API key as a Secret.

The code checks that the Supabase URL is the AH13 project. `wrangler.jsonc` includes the `global_fetch_strictly_public` compatibility flag and both root and wildcard Worker routes.

## 3. DNS and deployment
The `ah13-ar.com` zone needs a proxied wildcard DNS record named `*` if one is not already present. Cloudflare routes require a DNS record for the host and the Worker route to match. Review existing records before adding a wildcard because exact records take precedence.

Deploy from this folder with Wrangler, or map `src/index.js`, `public/`, the bindings and routes to the Cloudflare Worker. Do not paste keys into source code or commit them.

## 4. Add a site
1. Sign in at `https://admin.ah13-ar.com` with the confirmed Supabase account.
2. Add a subdomain label, such as `store`, plus its title, price and HTTPS origin root such as `https://example.com`.
3. Activate it. The public URL will be `https://store.ah13-ar.com`.

Origins must use HTTPS, the default port, and the root URL without a path. Local names, IP literals, and hosts under `ah13-ar.com` are rejected. Upstream redirects are not followed automatically. Common HTML URL attributes and same-origin redirects are rewritten; JavaScript-generated URLs, CSS `url()` values, `srcset`, WebSockets, and site-specific CSP/cookie behavior may require additional work. Review compatibility with each origin before enabling it.
