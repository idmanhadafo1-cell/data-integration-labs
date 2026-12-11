# Lab 7 · Task 8 · Clean a source of our project

- My pull request: [Esmaa21/Data-Integration-3.3#16](https://github.com/Esmaa21/Data-Integration-3.3/pull/16)
- The pull request I reviewed: [LINK]

**My source:** Wikimedia Pageviews (table B), monthly views of the German Wikipedia articles of our five artists, 01/2017–01/2026. Scripts: `src/get_pageviews.py` (downloads once into `data/raw/pageviews/`) and `src/clean_pageviews.py` (rules as `assert`s, log in `data/processed/pageviews_cleaning_log.csv`). I also wrote the scraper and cleaning for the tour tables (`src/scrape_tours.py`, `src/clean_tours.py`).

**Report:** All eight rules for the page views passed, and my rebuilt table matches the team's earlier `data/wikimedia_pageviews.csv` in all 545 rows. The rule "every artist has 109 months" works together with the `reindex`: a missing month would be added as NaN, flagged as `missing`, and the last rule would stop the script. In the tour tables the rule "at most 200,000 visitors per show" fired twice. The first time it was my bug (row numbers were read as text, so the rows were sorted wrongly), which I fixed in the code. The second time it was the data: the Eras Tour page gives the same figure (753,112) for Wembley in June and in August 2024, although it covers all 8 nights, so I count a repeated figure at the same venue only once. The spike of Elton John in 04/2021 (623,833 views) stays in the data, flagged as `spike`.
