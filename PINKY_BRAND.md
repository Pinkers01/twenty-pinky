# Pinky CRM Pro — branding overlay

This fork preserves the upstream Twenty image untouched; brand customisations are
injected via nginx `sub_filter` at the reverse proxy on the production VPS.

The nginx config rewrites:

- `<title>Twenty</title>` → `<title>Pinky CRM Pro</title>`
- meta description / og:title / twitter:title
- before `</body>` injects: branded footer, WhatsApp FAB, Konami code easter
  egg, console signature, ?pinky=1 dev overlay, nocny badge, ASCII art comment.

This keeps GraphQL types and React component names intact (per upstream rule
"don't rename schema field names or GraphQL types") while delivering the
white-label experience.

Note: PWA icons (manifest.json, launchericons) are upstream defaults at runtime;
nginx also rewrites manifest.json `name`/`short_name` and serves overlay logo at
`/images/pinky-logo.svg`.

Public fork: <https://github.com/Pinkers01/twenty-pinky>
Upstream: <https://github.com/twentyhq/twenty> (AGPL-3.0)

License: this fork remains AGPL-3.0; modifications published per AGPL §13.
