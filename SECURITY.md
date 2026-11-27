# HadaLink application security

## Authentication protections

- New and reset passwords require at least 12 characters, reject a short list of common passwords, and are limited to bcrypt's 72-byte input maximum. Existing passwords remain valid for sign-in; changing or resetting one applies the new rule.
- Sessions expire after 30 minutes without activity and have a 12-hour absolute lifetime. At most three active sessions are kept per account. Resetting a password revokes every active session.
- Session cookies are HttpOnly, Secure in production, and use the configured SameSite policy. Authenticated write requests require an exact trusted `Origin` from `FRONTEND_ORIGIN`.
- Authentication and email-code routes are rate limited. Request JSON is limited to 1 MB. Helmet and Vercel response headers add browser security protections.
- Authentication and email-code routes are rate limited. This project version does not include a CAPTCHA or bot challenge.

## Cloudflare and the current hosting setup

The application is currently served on a `vercel.app` hostname, which HadaLink does not control in DNS. To use a Cloudflare-managed domain, first attach a domain HadaLink owns to the Vercel project. Vercel advises against putting another reverse proxy in front of its edge; if Cloudflare manages that domain, keep its DNS records DNS-only for the Vercel app unless there is a specific, tested reason to proxy them. Cloudflare WAF rules cannot protect the existing `vercel.app` hostname from the Cloudflare edge.

The Render API is still served directly from its Render hostname. To put Cloudflare WAF in front of the API, HadaLink would need an owned API hostname, DNS/origin configuration, and a matching `VITE_API_BASE_URL` plus `FRONTEND_ORIGIN` update. No DNS zone or Cloudflare account credentials are available in this repository, so those account-side changes must be completed in the hosting dashboards.

## Session configuration

Optional Render variables (defaults shown):

- `SESSION_IDLE_MINUTES=30`
- `SESSION_MAX_HOURS=12`
- `SESSION_MAX_PER_USER=3`

Regenerate and store `SESSION_SECRET` and `CODE_HASH_SECRET` as private Render secrets. Never commit credentials or paste them into chat.
