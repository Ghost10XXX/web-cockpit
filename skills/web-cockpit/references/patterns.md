# Web Preview — Browsing Patterns

Reference for common tasks driven through the visible Chrome window. All
patterns follow the core workflow: navigate → `take_snapshot` → interact →
`take_snapshot` to confirm. Every error encountered along the way is logged
per the Error Reporting section of SKILL.md.

## Web Search

Bot detection: from a fresh automated profile, Google redirects searches to
a CAPTCHA page and Reuters-class news sites show DataDome "Verification
Required" walls. DuckDuckGo and The Guardian accept the same profile
without challenge. Prefer bot-detection-friendly sites first; treat a
CAPTCHA wall as a site-level block — log it per the Error Reporting section
of SKILL.md and fall back to an alternative site, never to CAPTCHA solving.

1. Navigate to `https://duckduckgo.com` (Google frequently CAPTCHAs fresh
   automated profiles; try it only as a fallback).
2. `take_snapshot` to find the search box element.
3. `fill` the search box with the query, then `press_key` "Enter"
   (or click the search button from the snapshot).
4. `wait_for` a snippet of expected result text, then `take_snapshot`.
5. To open a result: `click` its link from the snapshot; the page changes in
   the visible window. Snapshot the new page before summarizing.

Consent dialogs, cookie banners, and sign-in prompts: handle them from the
snapshot (`click` "Accept"/"Reject all"/"Continue" as appropriate) and log
the detour per the Error Reporting section of SKILL.md.

## Reading the News

1. Navigate to the news site the user named (or search for the story first).
2. `take_snapshot` — headlines and sections are visible in the accessibility
   tree without screenshots.
3. For a specific story, `click` through and snapshot the article page.
4. Quote article text from the snapshot; do not screenshot.
5. Paywalls: report that the article is paywalled, do not attempt to bypass.

DataDome-protected sites (Reuters and similar) block fresh automated
profiles with a "Verification Required" wall. Prefer sites without
aggressive bot detection (The Guardian works well) or navigate directly to
the user-named section URL; log the block and fall back to another site.

## Stock and Crypto Prices

Prices change constantly, so read them as close to "now" as possible:

1. Navigate to a price page: `https://finance.yahoo.com/quote/AAPL` for
   stocks, `https://www.coingecko.com` for crypto, or a DuckDuckGo search
   for "AAPL stock price" (result cards show live quotes). All google.com
   properties, including Google Finance deep links, CAPTCHA fresh automated
   profiles — treat them as blocked.
2. `take_snapshot` and read the current price from the result.
3. Quote price, change, and timestamp of the read to the user.
4. If the user wants to watch movement live, they already can — the visible
   window shows the page. For a value that must be fresh at reply time,
   `evaluate_script` reading the price node's text is acceptable.

Navigation timeout ≠ failure: heavy sites like Yahoo Finance often exceed
the default 10s navigation timeout while still loading fully. When
`navigate_page` reports a timeout, check the returned page title and take a
snapshot before declaring the navigation failed — the snapshot proves
whether content arrived.

## Filling Forms and Logging Into Public Sites

1. `take_snapshot` to enumerate fields.
2. `fill_form` for multiple fields at once; `fill` for a single field.
3. `click` the submit control; `wait_for` a success indicator, then snapshot.
4. Never enter credentials into the shared profile — the fresh profile has no
   user logins, and the skill must not ask for or store passwords. If a task
   requires the user's personal account, hand that step to the user: tell
   them to type it themselves in the visible window, then continue.

## Handling Popups, Dialogs, and New Tabs

- JavaScript dialogs: `handle_dialog` (accept or dismiss by context).
- Popups opening a new page: `list_pages` shows all pages; `select_page` to
  switch. Close stray popup pages with `close_page` and log them per the
  Error Reporting section of SKILL.md.
- Sticky overlays blocking content: hide via `evaluate_script`
  (e.g. set `display:none` on the overlay) rather than force-clicking
  obscured elements, and note the page misbehavior per the Error Reporting
  section of SKILL.md.

## When a Selector or Element Is Missing

1. Re-`take_snapshot` — the page may have re-rendered and invalidated
   references.
2. If the element genuinely is absent, try `evaluate_script` against a stable
   selector, or navigate to a more direct URL (deep links beat clicking
   through menus).
3. Log the miss and the workaround either way.

## Troubleshooting

- **chrome-devtools MCP reports no browser** — the debug-port Chrome died or
  was never started. Relaunch per "Starting the Browser"; reuse the same
  profile dir and port.
- **Port 9222 in use by a non-Chrome process** — pick the next free port,
  launch on it, and log the port change.
- **Page never settles** — cap `wait_for` attempts, snapshot whatever state
  exists, and report partial results honestly rather than looping.
- **Playwright fallback** — when Playwright is the driver, its tools run their
  own visible browser; the same patterns apply with the `browser_*` names.
