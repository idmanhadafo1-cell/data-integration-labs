# Lab 5 · Task 7 · Source check

Source checked by our team: the English Wikipedia pages of our artists' concert tours (one page per tour).

1. **Source:** _To be added by the team._

2. **Data ladder:** _To be added by the team._

3. **robots.txt:** _To be added by the team._

4. **Terms of use:** _To be added by the team._

5. **Personal data:** _To be added by the team._

6. **Technique:** _To be added by the team._

7. **Effort:** All concerts of a tour are on one page, so a full download needs one request per tour page: 9 pages plus 1 request for `robots.txt`, so 10 requests. With a pause of 2 seconds between requests, this takes about 20 seconds. Each page is fetched only once and cached in `data/raw/`; the parser then runs on the saved files. Some pages split the dates into several tables (one per year), and we must filter the shows to our period (01/2017–01/2026).

8. **Verdict:** Scrape it, politely. Wikipedia also offers the MediaWiki API, which returns the same page HTML; either way the data we need is the concert tables. We send a descriptive User-Agent with contact details (Wikipedia answers 403 without one), pause 2 seconds between requests, download each page once, and parse the tables with `pandas.read_html()` or Beautiful Soup. The content is licensed CC BY-SA 4.0, so we credit Wikipedia and share our derived table under the same licence. After parsing we check the counts per tour against the pages.
