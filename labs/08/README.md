# Lab 8 · Task 8 · Our dataset at the World Café

- My pull request (profile + join check + my question): [Esmaa21/Data-Integration-3.3#16](https://github.com/Esmaa21/Data-Integration-3.3/pull/16)
- The pull request I reviewed: [LINK]
- Notebook: `notebooks/profil_join_frage.ipynb`, the notebook saves the chart as `figures/aufrufe_konzertmonate.png`

## Pitch for table C · Integration (1 minute)

We join on two keys: **month** (`YYYY-MM`) and **artist**. Wikipedia page views (B) and GDELT news articles (C) both have exactly one row per artist and month, so we check the merge with `validate="one_to_one"`: 545 of 545 rows match, none is left over. The concerts come as one row per day from 9 Wikipedia tour pages, so we first count them per month; then all 43 artist-months with concerts find their page-view month, 0 are left over. **One problem:** a month without a concert is missing in the tour data, and there "missing" means 0 concerts, not unknown, so only there do we fill with 0. We also had to align the granularity (days to months) and the language (German page views, English tour pages).

## Pitch for table D · The dataset (1 minute)

**One row is one month of one artist.** The dataset has 545 rows and 10 columns, five artists × 109 months from 01/2017 to 01/2026. It combines page views, news articles and concerts per month. **One number:** in months with concerts in Germany, the German Wikipedia article is read 8.3 times as often as in other months (median of Taylor Swift and Bruce Springsteen, the two artists with tour data so far; only 5 concert months, so it is a first hint). **One problem:** Wikipedia often gives one attendance figure for several nights at the same venue. If you add it up per night, you count it two or three times, so we keep it on the first night only and store for how many nights it counts.
