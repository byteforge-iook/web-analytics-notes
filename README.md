# Web analytics notes

Notes on privacy-friendly analytics for small sites.

## Umami

- Cloud free tier: 1 website, 100k events/month, 6 months retention
- API access starts on the paid Pro plan
- Workaround for read-only data: the share URL. The share page loads data
  from `/analytics/<region>/api/share/<slug>`, which returns a token; stats
  and metrics endpoints then accept `x-umami-share-token` plus
  `x-umami-share-context` headers.
- Custom events carry properties (platform, location, code), which makes
  conversion breakdowns possible without extra tooling.

## Bot traffic on new domains

A brand-new domain gets crawler and scanner visits immediately. Telltale
signs in session data:

- Datacenter cities (Boardman, Ashburn, Council Bluffs)
- Fake screen sizes (800x600, iOS reporting 1920x1080)
- en-US language, single pageview, zero events

Real users look different: local language, real resolutions, multiple
pages, occasional conversion events. Filter before drawing conclusions.
