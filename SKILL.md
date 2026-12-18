---
name: web-cockpit
description: This skill should be used when the user asks to "get the news", "check the news", "check a stock price", "check a crypto price", "search the web", "look up", "browse to", "open a website", or makes any request that requires live web access. It drives a real, visible Chrome window over the Chrome DevTools Protocol so the user can watch the browsing happen at full frame rate, and logs every error to a dated markdown report.
version: 0.1.0
---

# Web Preview

Drive a real, visible Chrome window over the DevTools Protocol so the user watches
the browsing live while Claude controls it. Log every error to a dated markdown
report. Never store screenshots.

## Core Rules

1. **Live, visible browsing.** All browsing happens in a dedicated, visible Chrome
   window the user can watch at full frame rate. Do not use headless mode. Do not
   take screenshots for observation — read page state via accessibility snapshots,
   DOM evaluation, and network inspection instead.
2. **Separate Chrome instance.** Launch a dedicated Chrome process with a debug
   port and a fresh profile directory. Never attach to the user's daily browser or
   reuse their profile/logins.
3. **Browser is primary.** Anything the user should see live (news, prices, search
   results, navigation) goes through the visible browser. Pure data lookups with
   nothing to watch (a single price quoted back) may use fast HTTP fetch or a web
   search tool instead — but when in doubt, use the browser.
4. **Log every error, however small.** Any failed tool call, failed navigation,
   timeout, selector miss, or hiccup gets an entry in a dated markdown report in
   the session's working directory. See [Error Reporting](#error-reporting).

## Starting the Browser

Launch a separate Chrome instance with a remote debugging port and a fresh
profile directory (so it does not touch the user's daily browser session):

```bash
# Windows example — adjust path if Chrome is installed elsewhere
"C:\Program Files\Google\Chrome\Application\chrome.exe" \
  --remote-debugging-port=9222 \
  --user-data-dir="$TEMP/web-cockpit-chrome-profile" \
  --no-first-run --no-default-browser-check \
  "https://www.google.com" &
```

Then attach the chrome-devtools MCP tools to it (they discover the browser on the
debug port). Use `mcp__plugin_chrome-devtools-mcp_chrome-devtools__list_pages` to
confirm attachment. If the port is already in use by a previous session, reuse the
running instance instead of launching a second one.

If chrome-devtools MCP fails to attach, fall back to the Playwright MCP tools
(`mcp__plugin_playwright_playwright__browser_navigate` and related), which run
their own browser. Note in the error report which driver was used.

## Controlling the Browser

Preferred tool set (chrome-devtools MCP, CDP-based):

- `navigate_page` — go to a URL
- `take_snapshot` — accessibility tree snapshot of the current page (this is how
  the page is "read"; it replaces screenshots)
- `click`, `fill`, `fill_form`, `hover`, `drag` — interact with elements
- `evaluate_script` — read computed values from the DOM
- `list_network_requests`, `get_network_request` — inspect API responses
- `wait_for` — wait for text or a condition
- `press_key`, `resize_page`, `new_page`, `close_page`, `select_page`, `list_pages`, `handle_dialog` — session control
- `list_console_message`, `get_console_message` — read page console errors

Playwright MCP equivalents (`browser_navigate`, `browser_snapshot`,
`browser_click`, `browser_type`, `browser_evaluate`, `browser_console_messages`,
`browser_network_requests`, `browser_wait_for`, `browser_tabs`) work the same way
when Playwright is the active driver.

Workflow per task:

1. Navigate to the target URL.
2. `take_snapshot` to read the page structure.
3. Interact (click/type) referencing elements from the snapshot.
4. `take_snapshot` again to confirm the result before reporting to the user.

## Error Reporting

Every error, however small, is logged. This includes: navigation failures,
timeouts, element-not-found, tool call errors from the MCP layer, invalid input,
and unexpected page states.

Log file: `web-cockpit-errors-YYYY-MM-DD.md` in the current working directory.
Create it on first error; append thereafter. Entry format:

```markdown
## HH:MM:SS — <short title>

- **What was attempted:** <tool call or action>
- **Error:** <exact error message>
- **Context:** <URL, page state, what was being done>
- **Resolution:** <retried? worked around? gave up? — fill in when resolved>
```

Do not silently retry: if a call fails and a retry succeeds, both the failure and
the resolution are logged. Do not suppress errors to keep output clean — the log
exists so the user can audit everything that went wrong later.

When a task is finished and the user does not want to keep watching the browser,
close the pages the task opened and leave the debug Chrome running (restarting
it per session is wasteful; it holds no user logins). Only clean up the profile
directory (`$TEMP/web-cockpit-chrome-profile`) if the user asks.

## Tool Reference

For detailed element-interaction patterns, snapshot interpretation, and
troubleshooting, consult:

- **`references/patterns.md`** — Common browsing patterns (searching, reading
  news, checking prices, handling consent dialogs and popups)
