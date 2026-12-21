---
title: "How I vibe coded CineFeedarr"
---

# How I vibe coded CineFeedarr

## Why vibe code it

This is the third post about [CineFeedarr](https://cinefeedarr.app), my site that turns the Angelika Film Center’s 35-year history into lists Radarr can import. The first post covered hosting it for free on Azure. The second covered how the app works. This one is about how it got written, because I didn’t write most of it. An AI did.

I build apps like this to practice DevOps, not to become a better Python programmer. So handing the typing to an AI made sense. I wanted to spend my time on the pipeline, the hosting and the decisions, not on boilerplate.

The catch with vibe coding is that the AI is always confident. It will happily write code that looks right, passes a glance and quietly breaks something two files away. Here’s what kept that from happening, and what I’d change next time.

## Requirements first

The single most useful thing I did was keep a written requirements list in the repo, at `docs/requirements.md`. Not a vague wish list. Every requirement gets a short ID, one sentence and a status:

{% raw %}
```markdown
- SRC-2: Match films to TMDB by Letterboxd's TMDB id, then IMDb id,
  then title and year; record the method. Done
- SRC-7: Scrape Angelika's own "now playing" page.
  Deferred (it renders listings with JavaScript)
- COL-3: Scope presets and feeds per collection. Deferred,
  needed before a second collection
```
{% endraw %}

There are about 60 of them across groups like Sources, Data, TMDB terms, Build, Feeds and Hosting. Here’s why that list did so much work:

**It gives every change a name.** Instead of “make the matching better,” I ask for SRC-2. Then I can check the result against one sentence instead of a feeling.

**It holds the decisions the AI can’t make.** An AI doesn’t know that TMDB’s terms keep ratings and posters out of my feeds, or that I never want the database public. Those are written down as TMDB-4 and TMDB-5, so they don’t get lost between sessions.

**It says what not to build.** The list has a short set of exclusions: no long-running server, no stored user input, no scraping past bot protection. An AI likes to add things. A written “no” is the easiest way to stop it.

**It tracks what’s left.** Deferred is a real status. When the Angelika’s own site turned out to need JavaScript to show its listings, SRC-7 went to Deferred with the reason, instead of turning into a pile of half-working scraper code.

**It catches conflicts.** Before a new requirement goes in, I check it against the ones already there. If it fights with one, I sort that out on paper, not in code.

> &#91;Your story: an example of a requirement that saved you, or one you had to rewrite after the AI took it too literally.\]

## CI as the guardrail

Requirements tell the AI what to build. CI tells me whether it actually did. I can’t read every line an AI writes with the same care, so I let the pipeline do the suspicious reading for me.

There are two GitHub Actions workflows. `ci.yml` runs on every push and pull request:

{% raw %}
```yaml
- run: ruff check .
- run: pytest
# on a matrix of Python 3.11 and 3.12
```
{% endraw %}

That setup does a few specific jobs:

**Ruff catches the sloppy stuff.** Unused imports, dead variables, the leftovers of an AI changing its mind halfway through a file.

**Two Python versions catch a real trap.** The build runs on 3.12, but Azure’s managed Function only runs 3.11. An AI will reach for newer syntax without a second thought. Testing on both means the Function code that breaks on 3.11 never makes it to Azure.

**No live network calls in tests.** The tests never hit Letterboxd or TMDB. They run the same every time, so a red build means my code broke, not somebody’s website.

**The tests call the real Function code.** The Azure-specific part of the Function is about 20 lines. Everything else is plain Python the tests can call directly, so the API gets tested without Azure Functions Core Tools.

The second workflow, `build.yml`, rebuilds and deploys the site every morning. It has its own guardrail: deploy is the last step. If the sync or build fails, the job stops and the live site keeps its last good version. A bad change from the AI can make a build go red, but it can’t take the site down.

> &#91;Your story: a time CI caught something the AI was sure was fine.\]

## Other habits that helped

A few smaller rules did a lot of quiet work:

1. **I commit, not the AI.** The AI leaves its changes uncommitted, and I read the diff before anything goes in. It’s the cheapest code review there is.
2. **The pipeline only runs commands I can run.** The scheduled build calls `fetch-db`, `sync`, `build` and `deploy`, the same commands I run at my desk. No logic hides in YAML. When the AI breaks something, I can reproduce it locally in one line.
3. **Keep the platform code small.** The Azure part of the Function is one small file. The rest is plain Python. That gives the AI less platform magic to get wrong, and it means I could move hosts by swapping one file.
4. **Turn every gotcha into a guard.** Azure’s managed Function won’t install packages for you, so every API route returned a 500 until I bundled them myself. Now `deploy` refuses to run if the bundled packages are missing. A lesson the code enforces is one nobody, human or AI, has to remember.
5. **Write the docs as you go.** The repo has guides for usage, the API, hosting and development, next to the requirements. They’re for people, but they also give the AI the context it doesn’t carry from one session to the next.
6. **Keep fixes in data, not code.** When a film is matched to the wrong TMDB entry, the fix goes in `data/overrides.yaml` through a pull request. Nobody asks the AI to special-case a movie in the matching code.

## What I’d do differently

> &#91;Draft from the open items in the requirements list. Keep the ones that ring true, cut the rest, and add your own.\]

**Test against the real consumer sooner.** The whole point is feeding Radarr, yet the end-to-end test against a real Radarr instance (FEED-6) is still Deferred. I still have an open question about whether Radarr accepts JSON entries with no poster. That should have been answered on day one, not after the feeds were built.

**Design for the second collection from the start.** The plan was always more than the Angelika: Criterion, Cannes, Sundance. But scoping lists and feeds per collection (COL-3) got deferred, so adding a second one now means real work first. Asking for it up front would have cost very little.

**Read the data source’s terms before the first line of code.** TMDB’s terms ended up shaping the feeds, the open JSON and where the database lives. I got there, but deciding it first would have saved some back and forth.

**Measure the targets.** The requirements set goals like Function responses under a second and lists no more than a day old. They’re written down but not measured yet. A small check in the pipeline would turn them from hopes into facts.

**Write the guards before the gotchas.** Most of my guards came after something broke. Next time I’ll ask the AI, right at the start, what’s likely to break on the platform I’m deploying to, and put a check in for each answer.

## Verdict

Vibe coding worked for me, but not because the AI is clever. It worked because the AI was boxed in. The requirements list told it what to build and what not to. CI checked its work on every push, and the deploy step refused to ship anything that failed.

If you try this yourself, start with a requirements file with IDs and statuses, and a CI job that runs your tests on every version you deploy to. Spend an hour on those before you ask for a single feature. The AI does the typing. You still own the decisions.

The site is at [cinefeedarr.app](https://cinefeedarr.app), and the code, requirements list and workflows are all at [t3knoid/CineFeedarr](https://github.com/t3knoid/CineFeedarr).
