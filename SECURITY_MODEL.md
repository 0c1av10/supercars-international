# Security model: Super Cars International (supercars-international.com)

Written for the NGINX2Root threat (nginx CVE-2026-123007, -123633, -121810, -123634 and -113425, plus a Linux SCTP privilege escalation), but it describes the whole system.

## System overview and trust boundaries
- **Visitors → Cloudflare edge → origin droplet (nginx → WordPress/PHP).** Checked on 2026-11-21: responses come from `server: cloudflare` on Cloudflare IPs. Cloudflare's edge serves HTTP/2 and HTTP/3 (`alt-svc: h3`). The origin nginx version and its HTTP/2 or HTTP/3 settings are not visible from outside.
- The origin is a DigitalOcean droplet running nginx with a custom WordPress theme, `supercars-wp-theme`. Neither the theme nor the nginx config is in a git repository.
- This repository contains only static HTML, `css/style.css` and `js/main.js`, which are the design source for the theme. It has no server, nginx, Docker or deploy definitions.

## Components
| Name | Covers |
|---|---|
| Static pages | `*.html` (catalog, vehicle detail, services, process, contact, privacy, terms) |
| Client JS | `js/main.js` (nav, catalog rendering via `innerHTML`, contact form with a simulated send, WhatsApp links) |
| WordPress theme | `supercars-wp-theme` on the droplet, including `functions.php` and the CTA logging endpoint; not in this repo |
| Origin nginx | nginx on the DigitalOcean droplet; not in this repo |
| Cloudflare edge | CDN/WAF in front of the origin; Cloudflare's managed config |

## Entry points
- Public HTTPS on the Cloudflare edge, open to anyone on the internet.
- Origin nginx on ports 443 and 80, if it is reachable without going through Cloudflare (unknown).
- WordPress REST endpoints (`/wp-json/`, `?rest_route=`) and wp-admin.
- WhatsApp deep links. The site has no backend form submission.

## Assets
- The droplet host and WordPress: admin credentials, and the database with the CTA click log.
- Site integrity and brand reputation: defacement or malicious script injection.
- Lead and contact data sent through WhatsApp, which leaves the site.

## Attackers
- Unauthenticated internet attacker: the main attacker for NGINX2Root. It can only reach the origin if the origin is exposed beyond Cloudflare.
- Visitors have no accounts. wp-admin is assumed to be staff only (not yet confirmed).

## Existing controls
- Cloudflare proxies all traffic and handles visitors' HTTP/2 and HTTP/3 itself, so NGINX2Root HTTP/2 and QUIC frames sent through it don't reach the origin.
- Security headers set at the origin: HSTS, CSP, X-Frame-Options and nosniff.
- nginx blocks `/wp-json/wp/v2/users`. The same data can still be reached via `?rest_route=` unless it is also blocked in PHP.

## Out of scope or accepted risk
- None stated yet.

## Open questions
- Is the origin firewalled so only Cloudflare IPs can reach it?
- Is origin nginx patched (1.30.7, 1.31.9 or a distro backport)? Are `http2`, `quic`/`http3`, `resolver` with a variable `proxy_pass`, `mirror`/SSI, or the mail proxy enabled?
- Does the droplet kernel load SCTP?
- Should the theme and nginx config move into git so scans can cover them?
