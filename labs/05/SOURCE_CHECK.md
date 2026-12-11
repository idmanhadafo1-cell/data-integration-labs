# Lab 5 · Task 7 · Source check

Source checked by our team: the English Wikipedia pages of our artists' concert tours (one page per tour).

1. **Source:** `https://en.wikipedia.org/wiki/<tour>`, 9 tour pages of our five artists, e.g. [The Eras Tour](https://en.wikipedia.org/wiki/The_Eras_Tour) and [Springsteen and E Street Band 2023–2025 Tour](https://en.wikipedia.org/wiki/Springsteen_and_E_Street_Band_2023%E2%80%932025_Tour). We need the concert tables: date, city, country, venue, attendance, revenue, and the tables of cancelled shows.

2. **Data ladder:** No download of the tables. There is the MediaWiki API (`/w/api.php?action=parse`), which returns the same HTML, and database dumps (far too big for 9 pages). The tables themselves are only HTML.

3. **robots.txt:** Checked on 11.12.2026 at https://en.wikipedia.org/robots.txt. For all user agents, `/wiki/<article>` is allowed, but `/w/` (so also `/w/api.php`) and `/api/` are disallowed. So we fetch the article pages under `/wiki/`, not the API.

4. **Terms of use:** Text is licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/): we credit Wikipedia, link the pages and share our derived table under the same licence. The [Wikimedia User-Agent policy](https://foundation.wikimedia.org/wiki/Policy:Wikimedia_Foundation_User-Agent_Policy) asks for a descriptive User-Agent with contact details. No login, paywall or CAPTCHA.

5. **Personal data:** Only names of artists and opening acts (public figures, in their public role). No data about visitors. We keep only the columns we need.

6. **Technique:** The tables are in the page source (no JavaScript needed). We use `requests` and Beautiful Soup, because many cells span several rows (`rowspan`), e.g. one attendance figure for two nights. Our own parser records which cells were copied down, so that we do not count those figures twice.

7. **Effort:** All concerts of a tour are on one page, so a full download needs one request per tour page: 9 pages plus 1 request for `robots.txt`, so 10 requests. With a pause of 2 seconds between requests, this takes about 20 seconds. Each page is fetched only once and cached in `data/raw/`; the parser then runs on the saved files. Some pages split the dates into several tables (one per year), and we must filter the shows to our period (01/2017–01/2026).

8. **Verdict:** Scrape it, politely: the article pages under `/wiki/`, with a descriptive User-Agent, 2 seconds between requests, each page once. After parsing we check the number of shows per tour against the pages (counted on 11.12.2026: Eras Tour 149 played and 3 cancelled, Reputation Stadium Tour 53, Springsteen 2023–2025 130 played and 33 cancelled).
