---
title: "How I built CineFeedarr"
---

# How I built CineFeedarr

## Why I started

Radarr, the movie manager, is only as good as the lists you feed it. Most of the lists out there are popularity charts. I wanted something with more taste behind it.

The Angelika Film Center in NYC has been showing independent and international films since 1989. Somebody on Letterboxd (rundmc, thank you) had already done the hard part and kept a list of every film that has played there. That’s 35-plus years of curation by people who pick films for a living. I wanted that list in Radarr.

There was also a second reason. I work on my DevOps skills by building apps with a requirement or two that isn’t conventional, then figuring out how to ship them. This looked like a good one. So I vibe coded [CineFeedarr](https://cinefeedarr.app). In my last post, Hosting a Website for Free on Azure Static Web Apps, I covered how it’s built, deployed and hosted for nothing. This post is about the app itself: what I asked for, and why.

## The requirements

Vibe coding doesn’t mean no plan. I kept a written list of what the app had to do, and every requirement got an ID and a status. That list lives in the repo at `docs/requirements.md`, and it kept me (and the AI) honest. The short version of the goals:

- Organize films into curated collections, starting with the Angelika, and add new ones without reworking the app.
- Keep each collection in sync on a schedule.
- Filter by date, TMDB rating, vote count and genre, with four ready-made lists.
- Serve every list as a Radarr feed URL and as a downloadable file.
- Publish the catalog as documented JSON for anyone else’s app.
- Host it free on Azure Static Web Apps.
- Let anyone build the whole site locally with the same scripts the scheduled build uses.

Under those goals are about 60 numbered requirements. Here’s what each group covers:

| Group | What it asks for |
| --- | --- |
| Sources (SRC) | Scrape every page of the Letterboxd list at one request a second, match each film to TMDB, and keep each source behind an adapter |
| Data (DB) | Never delete a film, refresh ratings every build, apply manual fixes from a YAML file, and manage schema changes with Alembic |
| TMDB terms (TMDB) | Refresh data at least every 6 months, show the logo and notice everywhere, stay non-commercial, never publish the database |
| Build (BLD) | Five commands (`fetch-db`, `sync`, `build`, `preview`, `deploy`) that work on Windows, macOS and Linux; a failed build never replaces the live site |
| Filtering (FLT) | Filter on about ten fields, rank by a weighted rating, and reject unknown parameters |
| Feeds (FEED) | RSS and JSON for every preset, no login, an hour of caching, plus custom feeds with any filter |
| Public data (PUBLIC) | Static JSON under `/data/v1/` and a paged `/api/v1/movies` endpoint |
| Web UI (UI) | Every page works without JavaScript, except Explore’s live filtering |
| Hosting (HOST) | Stay under the Free plan’s 250 MB and 100 GB limits, and run the Function on Python 3.11 |

I also wrote down what it would not do: no long-running server, no public copy of the database, no TMDB data in the feeds, no scraping past bot protection, and no stored user input.

The four ready-made lists are just filters saved as data:

| List | Rule |
| --- | --- |
| Top 100 | Rating 7.0 or better, 1,000+ votes, top 100 by weighted rating |
| 1990s and 2000s | Released 1990 to 2009, rating 7.0 or better, 500+ votes |
| Last 5 years | Shown in the last 5 years, rating 7.0 or better, 500+ votes, newest first |
| Foreign and independent | Non-US/UK or independent, rating 7.0 or better, 300+ votes, top 100 |

## Why it’s built this way

Most of the requirements fall out of a handful of decisions. Here’s the reasoning behind each one.

**A static site, not a server.** The goal was free hosting, and the cheapest server is no server. Nearly everything is generated once a day as plain files: about 1,700 HTML pages, the feeds and the JSON. Only the Explore page and custom feeds need to answer live, so they get one small Azure Function. Everything else just sits on Azure’s edge.

**Letterboxd as the source.** The Angelika’s own “now playing” page renders its listings with JavaScript, so scraping it was more trouble than it was worth. I parked that one. The Letterboxd list already had the whole history, and a test run showed GitHub’s runners could read it. Scraping is polite: one request a second, an honest User-Agent, each film page fetched once. If a source ever throws a bot challenge, the build fails loudly instead of trying to get around it.

**Match by ID first, title last.** Matching about 2,000 films by title is asking for trouble; there are a lot of films called *Crash*. So matching tries Letterboxd’s TMDB id first, then the IMDb id, then title and year, and records which one worked. When it still gets one wrong, I fix it in `data/overrides.yaml` through a pull request, and the fix is applied after every sync.

**A US release date stands in for the screening date.** The Letterboxd list doesn’t say when a film played the Angelika. The US release date is close enough for my purposes. There’s a fallback and a manual override, and the database records which one it used.

**TMDB data stays on my pages.** This one shaped more of the app than I expected. TMDB’s terms are clear about caching and redistribution, so ratings, genres, overviews and posters only appear on CineFeedarr’s own pages, with attribution. The feeds and the open JSON carry facts and ids only: title, year, dates, labels and the IMDb and TMDB ids. That’s all Radarr needs anyway. It’s also why the database is never public.

**“Acclaimed” means 7.0 with 500 votes.** A film with a 9.1 from 12 people shouldn’t outrank one with an 8.2 from 40,000. So the lists rank by a Bayesian weighted rating, and the cut-off is a TMDB rating of 7.0 or better with at least 500 votes. Both numbers are settings, not code. The “last 5 years” list keeps the same 500-vote floor, even though new films have had less time to collect votes.

**Collections are pluggable.** The Angelika is the first collection, not the only one. Every source sits behind an adapter, and every list’s URL starts with its collection (`angelika-top-100`), so feed URLs won’t break when Criterion or Cannes shows up next to it.

**Same commands locally and in CI.** The scheduled build only calls the five commands I run at my desk. If it breaks at 6 a.m., I can run the same command and see the same error. That one is a DevOps rule as much as an app rule.

## How it came together

With the requirements written, the AI did most of the typing and I did the deciding. The pieces ended up fairly plain:

1. **`sync`** scrapes the Letterboxd list, matches new films to TMDB, refreshes ratings for the 300 films that are most out of date, and applies my overrides. It never deletes a film. Everything lands in a SQLite database, with Alembic handling schema changes.
2. **`build`** reads the database and writes the site to `dist/`: the pages, the RSS and JSON feeds, the open JSON, and the Function with a private copy of the database tucked inside it.
3. **`preview`** serves the whole thing at localhost:8000, Function routes included, so I can click around before anything ships.
4. **`deploy`** pushes it to Azure. On a fresh machine, **`fetch-db`** grabs yesterday’s database first so I don’t wait an hour for a full sync.

The Explore page is the only part that needs JavaScript. It sends your filters to the Function, gets rendered HTML back, and shows you the feed URL for exactly what you picked. Paste that into Radarr and you have a custom list.

Keeping the AI on a short leash came down to two things. The requirement IDs gave every change something to point at, so I could ask for SRC-2 and check it against SRC-2. And CI runs Ruff and pytest on Python 3.11 and 3.12 on every push, with no live network calls in the tests, so a confident-looking change that broke something got caught before it shipped.

## Verdict

CineFeedarr does what I wanted. The Angelika’s 2,007 films are in a site that rebuilds itself every morning, and four Radarr lists are a paste away. It costs me the domain name and nothing else.

A few things are still open. Each collection needs its own scoped presets and feeds before a second one can go in (COL-3), so that’s next. After that come Criterion, Cannes, Sundance and classic cinema, each after I check the source’s terms. I’d also like an end-to-end test against a real Radarr instance in CI (FEED-6).

If you use Radarr, give it a try at [cinefeedarr.app](https://cinefeedarr.app). The code and the full requirements list are at [t3knoid/CineFeedarr](https://github.com/t3knoid/CineFeedarr).

## Credits

- The Angelika collection is based on a [Letterboxd](https://letterboxd.com) list by rundmc.
- Film data comes from [TMDB](https://www.themoviedb.org). CineFeedarr uses the TMDB API but is not endorsed or certified by TMDB.
- CineFeedarr isn’t affiliated with Radarr, Letterboxd or the Angelika Film Center.
