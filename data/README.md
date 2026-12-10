# Data

The raw files are not stored in this repository. MovieLens may not be redistributed, and the full set is about 1 GB, so `data/*` is git ignored except this file.

To rerun the notebook, load these files into a BigQuery dataset called `netflix_project` with the table names below:

| Table(s) | Source | Notes |
|---|---|---|
| `netflix_2023_h1_all` | Netflix "What We Watched", H1 2023 | One sheet for all titles; no views column |
| `netflix_2023_h2_films` to `netflix_2026_h1_films` | Netflix "What We Watched", H2 2023 to H1 2026 | One film sheet per report (6 tables) |
| `netflix_2023_h2_shows` to `netflix_2026_h1_shows` | Same reports | One show sheet per report (6 tables) |
| `wd_films`, `wd_film_genres`, `wd_film_countries`, `wd_film_directors` | Wikidata Query Service (SPARQL) | Film details, one row per film and genre, country or director |
| `links`, `ratings` | MovieLens 32M | MovieLens to IMDb id map and user ratings |

Each Netflix report is one Excel file on [about.netflix.com](https://about.netflix.com/en/news/what-we-watched-the-first-half-of-2026); each sheet was exported to CSV (13 files, 6.9 MB). MovieLens 32M is at [grouplens.org](https://grouplens.org/datasets/movielens/32m/).

Licenses: Netflix publishes the reports freely with no formal license, so they are used here for non-commercial academic analysis only. Wikidata is CC0. MovieLens is free for research use, may not be redistributed, and must be cited (Harper and Konstan, 2015).
