# Cloudflare Setup Skill

## Initial Setup
1. Add klyonlabs.com as a new site in Cloudflare (free plan is sufficient)
2. Change nameservers at your domain registrar to the Cloudflare nameservers provided
3. Wait for nameserver propagation (can take up to 24 hours, usually faster)

## DNS Records

Create the following DNS records:

| Type | Name | Target | Proxy |
|------|------|--------|-------|
| CNAME | @ | cname.vercel-dns.com | ON (orange cloud) |
| CNAME | www | klyonlabs.com | ON (orange cloud) |

## Redirect Rules
Create a redirect rule to redirect www to apex domain:
- **When**: Hostname equals `www.klyonlabs.com`
- **Then**: Redirect to `https://klyonlabs.com`
- **Status code**: 301 (permanent)

## SSL/TLS Configuration
- Set SSL/TLS encryption mode to **Full (strict)**
- This ensures end-to-end encryption between Cloudflare and Vercel
- Vercel automatically provisions SSL certificates

## DDoS Protection
- Automatic on all Cloudflare plans including free
- No configuration needed
- Cloudflare absorbs DDoS attacks at the edge

## Caching Configuration
- **Cache Level**: Standard
- **Browser Cache TTL**: 4 hours for static assets
- Cloudflare automatically caches static assets (CSS, JS, images)
- Dynamic content (HTML) is not cached by default
- Use Cache Rules for fine-grained control
