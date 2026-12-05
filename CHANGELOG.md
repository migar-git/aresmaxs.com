# Changelog

All notable changes to aresmaxs.com are documented here.

## [Unreleased]

## [1.1.0] — 2026-12-04

- Digital CEO Toolkit buy button held back ("Coming soon") until its Stripe link delivers the download; the Guide stays on sale.

### Fixed
- Buy buttons now use live Stripe payment links; the Stripe test link is gone.
  - Prompt Engineering Guide, $19.99: buy.stripe.com/5kQbJ0eTG58IdwN9Zzew80a (delivers the PDF after payment)
  - Digital CEO Toolkit, $79.99: buy.stripe.com/5kQ4gy26U7gQdwNdbLew801
- Toolkit description matches what the product contains.
- "Browse Full Catalog" no longer points to anavr.in (parked domain); it links to the AI Lead Responder page.
- Contact form posted to "#" and lost every message; it now opens a mail to hello@aresmaxs.com.
- Removed og:image and logo references that returned 404.
- Social links use x.com and one YouTube handle everywhere.
- Legal entity named as Aresmax LLC in footers and policies.

### Removed
- "Verified Buyer" testimonials: Stripe shows no completed sales, so they could not be verified.
- Revenue Channels (12) and System Uptime (99.7%) figures with no source; Live Products set to 9 (live Stripe products).

### Added
- AI Lead Responder page in sitemap, robots and footer.

## [1.0.0] — 2026-04-07

### Added
- Cinematic animated gradient hero with multi-layer radial gradients
- Bold oversized typography with staggered fade-in animations
- Custom interactive cursor with follower effect (desktop)
- Smooth-scroll IntersectionObserver reveal animations
- CSP headers hardened; nonce-based inline script policy
- robots.txt, sitemap.xml, privacy/terms/refund pages
- CNAME configured for aresmaxs.com

### Fixed
- Content Security Policy inline-script bypass patched
