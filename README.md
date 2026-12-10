# What Drives Netflix Viewership?
### Netflix premieres vs. licensed films across 16,272 films and six engagement reports, 2023 to 2026

[![BigQuery](https://img.shields.io/badge/BigQuery-SQL-4285F4?logo=googlecloud&logoColor=white)](notebooks/What-Drives-Netflix-Viewership.ipynb)
[![Tableau](https://img.shields.io/badge/Tableau-Public-E97627?logo=tableau&logoColor=white)](https://public.tableau.com/views/A04_Netflix_Final/Story1)
[![Website](https://img.shields.io/badge/Website-live-000000?logo=vercel&logoColor=white)](https://a04-netflix-viewership.vercel.app)
[![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white)](notebooks/What-Drives-Netflix-Viewership.ipynb)

**Is a Netflix original watched more because Netflix released it, or because it is simply a different kind of film? We joined Netflix's own viewing reports to Wikidata and MovieLens in BigQuery to find out.**

![Storyboard 2: is it really the label?](figures/dashboard_story2.jpg)

**The short answer:** the Netflix label wins the launch, but not the long run. A Netflix premiere draws about five times the views of a comparable licensed film, in every genre, for the same directors and in every country we tested. But premieres keep under a third of their launch audience six months later, while licensed films keep half.

[My role](#my-role) · [Key findings](#key-findings) · [Recommendations](#recommendations) · [Data challenges](#data-challenges-we-solved) · [Method](#method) · [Explore it](#explore-it-yourself)

---

## Project at a glance

| | |
|---|---|
| **Business question** | What drives the gap in viewing between Netflix premieres and licensed films, and what should Netflix make, license, promote and renew? |
| **Stakeholder** | Netflix's content, licensing and marketing teams |
| **My role** | Data cleaning (films), Tableau Storyboard 2 and its live demo, in a team of four |
| **Timeline** | November to December 2026 |
| **Data** | 13 Netflix "What We Watched" report sheets, Wikidata film metadata (SPARQL), MovieLens 32M ratings |
| **Tools** | Google BigQuery (SQL), Google Colab, Tableau Public, Wikidata Query Service |
| **Skills** | SQL cleaning and type fixing, `UNION ALL` stacking, window functions (`RANK`, `LEAD`), title matching across sources, relational modeling (ERD), dashboard storytelling |
| **Deliverables** | A [SQL analysis notebook](notebooks/What-Drives-Netflix-Viewership.ipynb), two [Tableau](https://public.tableau.com/views/A04_Netflix_Final/Story1) [storyboards](https://public.tableau.com/views/A04_Netflix_Final/Story2), a [live website](https://a04-netflix-viewership.vercel.app) with a film finder, and the [presentation slides](docs/slides.pdf) |

---

## My role

**Albert Dorofeev, data and dashboard contributor.**

- **Built the film tables (notebook Section 4).** Stacked the six film report sheets into one table of 54,009 rows with `UNION ALL`, fixing columns that two newer reports stored as text with `CAST`, then rolled them up into one row per film (16,272 films) with a primary key check.
- **Answered the first film questions** in the team assignment: how concentrated film viewing is, which films lead, and how Netflix premieres compare with licensed films.
- **Built five of the six charts in Tableau Storyboard 2, "What: is it really the label?"** on one relational data source: the genre dumbbell with a switch between total views and views per report, the country dumbbell, the same director comparison, the box office scatter on log axes, and licensed films by release period and box office. I also built the show types chart in Storyboard 1.
- **Presented Storyboard 2 live in class**, including the film finder on the team website.

---

## Key findings

| Question | Short answer |
|---|---|
| Who wins the top 10? | Netflix premieres. Licensed films held 1 to 3 of the top 10 spots per report through 2025 H1, and none in the last two reports. |
| Does the lead last? | No. Premieres keep 29.6% of their launch views one report later, licensed films 50.3%. *Back in Action* went from #1 to #48 to #84. |
| Is it the genre? | No. Premieres win in all 17 genres with enough films. The gap is widest in mystery (11.2× per report), romantic comedy (6.8×), crime and thriller (6.4×). |
| Is it the director? | No. Directors who made both kinds of film average 33.0M views on Netflix premieres and 6.6M on licensed films. 130 of 166 did better on Netflix. |
| Is it the country? | No. A German premiere draws 22.5M views, as much as an American one (23.4M). A licensed German film gets about 4M. |
| Do licensed films still matter? | Yes. They supply 59.9% of all film views. A recent ($100M+, 2010 or later) box office hit gets 4.58M views per report against 0.82M for an older, smaller film. |
| Do ratings predict viewing? | No (correlation −0.045). Box office does (0.42): $500M+ films average 31.3M views, under $10M just 3.5M. |
| What about shows? | Returning seasons carry 41.5% of all show hours, and a second season keeps 73% to 95% of the first season's hours. |

Full answers, hypotheses and caveats for every question are in the [notebook](notebooks/What-Drives-Netflix-Viewership.ipynb).

![Storyboard 1: the launch and after](figures/dashboard_story1.jpg)

---

## Recommendations

What we would tell Netflix:

1. **Make premieres where the gap is widest, and spend the promotion budget at launch.** Mystery, romantic comedy, crime and thriller. A top 10 premiere is out of the top 100 within a year, so the launch window is where marketing works hardest.
2. **Keep licensing recent, family friendly box office hits.** They are the steady base of Netflix film viewing.
3. **Launch local originals globally.** A German or Canadian premiere draws as much as an American one.
4. **Promote the hidden gems Netflix already licenses.** Highly rated films such as *The Good, the Bad and the Ugly* (4.13 stars) sit at about 0.1M views.
5. **Renew shows on Season 1 hours,** because the audience comes back for Season 2.

---

## Data challenges we solved

| Challenge | What we did |
|---|---|
| **Numbers and dates stored as text** in the two newest reports, caused by added total and footnote rows | Found and removed those rows, then converted the columns with `CAST` |
| **13 separate report sheets** with slightly different columns | Stacked them with `UNION ALL`, tagging each row with its half year and type |
| **Wikidata extracts silently cut off** by query timeouts | Spotted the error text at the end of the files and re-pulled with smaller queries |
| **Wikidata repeats each film** once per release date and box office figure, and stores unknown values as links | Grouped to one row per film and turned those links into NULLs before converting box office to numbers |
| **No shared film id** between Netflix and Wikidata | Matched on title, kept only titles that belong to one film (946 shared titles dropped), and stated the 40% coverage wherever we used matched data |
| **Two different films called *War Machine*** in one report | Flagged it rather than guessed |

![Entity relationship diagram](figures/erd.png)

---

## Method

- **Loaded** 13 Netflix report sheets, Wikidata SPARQL extracts and MovieLens files into BigQuery (`netflix_project` dataset).
- **Cleaned** every source in SQL, logged step by step in the notebook's cleaning log, keeping raw files unchanged.
- **Joined** Netflix films to Wikidata on title and to MovieLens through IMDb ids, building a central `film_master` table (see the ERD).
- **Tested** the premiere advantage while holding genre, director and country fixed, using views per report so films listed in more reports get no head start.
- **Visualized** the results in two Tableau storyboards and a website with a film finder for every film.

### Limits we state up front

- Our data shows what happened, not why. "The Netflix label" bundles home page placement, marketing and a global launch, and we have no promotion data to separate them.
- Title matching covers 3,339 films and 40% of film views, mostly larger English language films.
- Netflix reports its own numbers, lists only titles above 50,000 hours, and rounds hours to 100,000.
- MovieLens ratings come from MovieLens users, not Netflix viewers.

### What we would do next

- Add promotion data (home page placement or marketing spend) to separate the label from the marketing.
- Build a genre by genre shortlist of hidden gems and test it with a small promotion experiment.
- Repeat the analysis as new reports come out, to see whether premieres start holding their audience longer.

---

## Explore it yourself

- **Website with film finder:** [a04-netflix-viewership.vercel.app](https://a04-netflix-viewership.vercel.app). Look up any film and see its rank and views in every report.
- **Tableau Storyboard 1, When: the launch and after:** [public.tableau.com](https://public.tableau.com/views/A04_Netflix_Final/Story1)
- **Tableau Storyboard 2, What: is it really the label?:** [public.tableau.com](https://public.tableau.com/views/A04_Netflix_Final/Story2)
- **Notebook:** open the [notebook on GitHub](notebooks/What-Drives-Netflix-Viewership.ipynb); every query output is saved, so nothing needs to run.

To rerun the queries, load the source files into your own BigQuery project (see [data/README.md](data/README.md)), replace the project id `ba777-team-4` in the `%%bigquery` cells, and run the notebook top to bottom in Google Colab.

---

## Repository map

```
.
├── README.md
├── notebooks/
│   └── What-Drives-Netflix-Viewership.ipynb   full SQL analysis with saved outputs
├── figures/                                   dashboard screenshots and the ERD
├── docs/
│   └── slides.pdf                             final presentation
├── data/
│   └── README.md                              where the source files come from
├── requirements.txt
└── .gitignore
```

---

## Data

| Source | Gives us | Coverage |
|---|---|---|
| [Netflix "What We Watched" reports](https://about.netflix.com/en/news/what-we-watched-the-first-half-of-2026) | Hours viewed and views for every title | H1 2023 to H1 2026 (views from H2 2023) |
| [Wikidata](https://query.wikidata.org/) | Genre, director, country, box office, age rating | SPARQL queries, CC0 |
| [MovieLens 32M](https://grouplens.org/datasets/movielens/32m/) | Audience ratings | GroupLens Research, research use only |

---

## Team

Team A04: Hassan Imran Malik (project manager), Eliza Bashirian, Albert Dorofeev, Aashna Pathi.

Built for BA777 Business Analytics Toolbox, MS in Business Analytics, Questrom School of Business, Boston University, Fall 2026.

## AI disclosure

Generative AI tools were used for SQL tutoring and debugging, drafting supporting text, the ERD and the website, documented per team member in the notebook's disclosure section. The team wrote the analysis queries and checked every number in the text against the query output.

## Contact

**Albert Dorofeev** · MS in Business Analytics candidate, Boston University Questrom (January 2028)
[LinkedIn](https://www.linkedin.com/in/albert-dorofeev/) · [More projects](https://github.com/albertdrfvv)
