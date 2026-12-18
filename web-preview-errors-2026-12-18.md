# Web Preview Error Log — 2026-12-18

## 14:24 — Google Finance quote deep link redirected to CAPTCHA
- **What was attempted:** Direct navigation to `https://www.google.com/finance/quote/AAPL` for the stock-price test.
- **Error:** Redirected through `google.com/sgsync` to `google.com/sorry/index` — same reCAPTCHA "unusual traffic" wall as the earlier Google search, even though this was a direct deep link, not a search.
- **Context:** Fresh debug-Chrome profile. Google now rate-limits all google.com properties (search AND Finance) from this profile/IP, not just search queries. The earlier prediction that deep links would bypass the CAPTCHA was wrong.
- **Resolution:** For quotes, prefer non-Google sources: DuckDuckGo search results show quote cards, or navigate directly to `coingecko.com` (crypto) or `finance.yahoo.com` (stocks). Treat all of google.com as CAPTCHA-gated from a fresh automated profile.

## 14:16 — Reuters blocked by DataDome CAPTCHA
- **What was attempted:** Clicked the Reuters AI-news search result (uid 3_82) from DuckDuckGo results, navigating to `https://www.reuters.com/technology/artificial-intelligence/`.
- **Error:** Page rendered only a DataDome "Verification Required" iframe (`geo.captcha-delivery.com`) — "You have been blocked... We detected unusual activity from your device or network (IP 129.222.1.80)". No article content loaded.
- **Context:** Fresh debug-Chrome profile; Reuters uses DataDome device fingerprinting, which flags automated CDP-driven browsers on first visit.
- **Resolution:** Fell back to The Guardian AI section (direct navigation). Expect DataDome on other high-profile news sites (Reuters, Bloomberg, similar); prefer sites without aggressive bot detection for news reading, or navigate to sections the user names directly.

## 14:08 — Google search blocked by CAPTCHA
- **What was attempted:** Google search flow — navigate to google.com, fill the search box (uid 1_18), press Enter with query "latest AI news".
- **Error:** Navigation redirected to `https://www.google.com/sorry/index` — "Our systems have detected unusual traffic from your computer network." reCAPTCHA challenge shown. Page reported IP 129.222.1.80 at 2026-12-18T19:08:46Z.
- **Context:** Fresh debug-Chrome profile (`$TEMP/web-preview-chrome-profile`) with no cookies/history; Google's bot detection flags fresh profiles + automated input on first search.
- **Resolution:** Retry with an alternative search engine (DuckDuckGo) for this test. Future sessions should expect this on Google search from a fresh profile and prefer DuckDuckGo/Bing for search queries, keeping Google for finance quote deep links (which may still work since they are direct navigations, not searches).
