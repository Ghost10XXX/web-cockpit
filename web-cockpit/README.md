# Web Preview

Interactive live web browsing for Claude Code. Drive a real, visible Chrome
window to navigate, click, type, and search the web in real time — you watch
everything happen at full frame rate in the browser window, no screenshots.

## What it does

- **Live visible browsing** — Claude drives a separate Chrome instance over
  the DevTools protocol (CDP) on debug port 9222. The window is real Chrome:
  every navigation, click, and keystroke is visible as it happens.
- **Full browser control** — navigate, snapshot the page structure, click
  elements, fill forms, press keys, handle dialogs, and switch tabs.
- **Search fallback** — the browser is primary; pure lookups may use fast
  search/fetch instead.
- **Complete error reporting** — every error, however small (a failed tool
  call, a CAPTCHA redirect, a navigation timeout), is logged to a dated
  markdown report in the working directory.

## Installation

Install as a local plugin:

```
claude plugin install <path-to-this-folder>
```

Or add the folder to your plugin repositories and enable `web-cockpit@local`.

The plugin also requires the **chrome-devtools MCP** plugin (for the CDP
driver) and optionally the **Playwright MCP** plugin (fallback driver).

## Usage

The skill triggers on phrases like "get the news", "check a stock price",
"check a crypto price", "search the web", "look up X", "browse to X", or
"open a website". Claude will:

1. Launch a dedicated Chrome window with a fresh profile and debug port
   (it does not touch your daily browsing session or logins).
2. Navigate to the target and read the page via accessibility snapshots.
3. Interact — search, click, scroll, open articles — all visible to you.
4. Report results with prices/timestamps quoted from the page.
5. Log any errors to `web-cockpit-errors-YYYY-MM-DD.md`.

## Files

- `.claude-plugin/plugin.json` — plugin manifest.
- `skills/web-cockpit/SKILL.md` — the skill: rules, browser startup, control
  workflow, error reporting format, tool reference.
- `skills/web-cockpit/references/patterns.md` — task patterns (search, news,
  prices, forms, dialogs) and troubleshooting, including live-tested notes on
  bot detection (Google/Google Finance CAPTCHAs, DataDome walls) and the
  navigation-timeout-vs-loaded-page distinction.

## Notes

- The debug Chrome uses `$TEMP/web-cockpit-chrome-profile` — a fresh profile
  with no user logins. The skill never enters credentials; if a task needs
  your personal account, Claude hands that step to you to type in the
  visible window.
- Some sites block automated browsers: Google (search and Finance) shows
  reCAPTCHA and Reuters-class sites show DataDome walls from a fresh
  profile. The skill logs the block and falls back to sites that work
  (DuckDuckGo, The Guardian, Yahoo Finance, CoinGecko).
- Closing the Chrome window ends the session; the skill can relaunch it any
  time.
