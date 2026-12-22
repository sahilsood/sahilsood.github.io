# Sahil Sood — Portfolio

The personal portfolio of **Sahil Sood**, a Senior Android Engineer and Mobile
Team Lead who builds scalable, secure, and user-centric mobile apps.

## Explore

- **Website:** https://sahilsood.com/
- **New experience:** https://sahilsood.com/new/
- **Résumé:** https://sahilsood.com/SahilSoodResume.pdf

## About

This site brings together my experience as a mobile engineer — the teams and
products I've worked on, the projects I've shipped, and the skills I bring — in
a dark, Sith-inspired interface.

## Connect

- [LinkedIn](https://www.linkedin.com/in/sahilsood28/)
- [GitHub](https://github.com/sahilsood/)
- [X](https://x.com/sahil_sood28)

## Security

- Dependency advisories are tracked with `npm audit`; all direct and transitive
  packages are pinned to patched versions (see `overrides` in `package.json`).
- Legacy vendored libraries are kept current: jQuery 3.7.1, Bootstrap 4.6.2,
  and Popper 1.16.1. Unused duplicate assets were removed.
- All pages include a restrictive `Content-Security-Policy` and
  `Referrer-Policy` via `<meta>` tags.
- The legacy contact script renders server responses as text only
  (`alert.text(...)`) to prevent HTML injection.
- The former Google Maps embed (and its browser API key) was removed because
  the page has no map element.
- GitHub Pages does not support custom HTTP response headers, so
  `Strict-Transport-Security`, `X-Frame-Options`, and `Permissions-Policy`
  cannot be set here. If the site is fronted by a CDN/reverse proxy (e.g.
  Cloudflare), add those headers there.

---

© 2026 Sahil Sood. All rights reserved.
