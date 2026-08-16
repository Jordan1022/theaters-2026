# theaters-2026

A single-page theatrical release calendar. It shows every scheduled North American
cinema release in a rolling three-month window starting from today, with posters,
plot summaries, and links out to Wikipedia, IMDb, and Letterboxd.

**Live:** https://theaters-2026.vercel.app

## How it works

One static HTML file. No build step, no framework, no dependencies.

Two data layers feed the listing:

1. **A built-in schedule** of 163 titles compiled from The Numbers, covering
   August through November 2026. Each row carries its release date, distributor,
   and whether the opening is wide, limited, or a re-release.
2. **A live TMDB feed**, used when an API key is supplied. It queries TMDB's
   discover endpoint for US theatrical releases inside the current window and
   merges anything the built-in list doesn't already have.

Posters and synopses load from the Wikipedia API as you scroll, which needs no key
and no account. Rows are hydrated lazily through an IntersectionObserver, four
requests at a time.

## The API key

Entirely optional, and the page works without it. What it adds:

- billed cast for each title
- coverage for smaller films that have no Wikipedia article yet
- new releases once the window moves past the built-in schedule

Get a free v3 key from [TMDB](https://www.themoviedb.org/settings/api) and paste it
into the field at the top of the page. Tick *Remember on this device* to store it in
`localStorage`.

The key is never committed, never baked into the deployed file, and never sent
anywhere except TMDB. Vercel environment variables would not work here — this is a
static page with no build step and no serverless function to read them.

## Known limits

- The built-in schedule ends November 30, 2026. Past that date the window depends
  entirely on the TMDB feed.
- TMDB's discover endpoint returns no distributor and no wide-vs-limited flag, so
  rows from the live feed are tagged `SCHEDULED` rather than guessing.
- Merging is by normalized title, so a film the feed spells differently than the
  built-in list may appear twice.
- Limited releases usually open in LA and New York first and reach other markets
  one to three weeks later.

## Local use

Open `index.html` in a browser. That's the whole thing.

## Deploying

```bash
vercel --prod
```
