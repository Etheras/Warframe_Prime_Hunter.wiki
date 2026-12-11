> **This page is generated.** It is assembled from [`README.md`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/README.md) in the repository by [`tools/wiki.py`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/tools/wiki.py) and rewritten on every full build.
>
> **Edits made here are overwritten.** Change the source file and open a
> pull request instead — that way one fact has one home.

**[Open the live site →](https://etheras.github.io/Warframe_Prime_Hunter/)**
· [Source](https://github.com/Etheras/Warframe_Prime_Hunter)

Two local tools over one dataset:

- a **collection tracker** for the WARFRAME Primes you own, down to individual parts, and
- a **farm planner** for deciding what to run next.

They share your progress, so ticking off a part in one updates the other.

Everything runs on your own machine. Your collection never leaves it, and there's
no account.

**[Open the live site](https://etheras.github.io/Warframe_Prime_Hunter/)** · **[Browse the code](https://github.com/Etheras/Warframe_Prime_Hunter)**

---

## Where to go

- **[Getting started](Getting-started)**
- **[Using it](Using-it)**
- **[Keeping it current](Keeping-it-current)**
- **[Where the data comes from](Where-the-data-comes-from)**
- **[How the ranking works](How-the-ranking-works)**
- **[Status](Status)**

---

## Your collection stays on your machine

**One thing can reach the internet: the item artwork.** Whether it does depends
on how you built the data, and the setup step below gets this right on its own —
`refresh-data.cmd` / `.sh` pass `--with-images`, which pulls the pictures down
once, so the app then fetches nothing from anywhere.

Artwork loads from `cdn.warframestat.us` instead when you have no local copy: if
you ran `python tools/build_data.py` yourself without the flag, if you deleted
`assets/img/`, or if you are reading the published GitHub Pages copy or the
single-file build, neither of which can carry local image files. That CDN then
sees your IP address and which item images your browser asked for. If your
browser reports *"Cookie has been rejected as third-party"* against files like
`LavosPrime.png`, that is this — your browser refusing the CDN a cookie, which is
the outcome you want.

**No collection data, ticks or farm list is ever sent anywhere, in any of those
cases.** See [Downloading the artwork](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/README.md#downloading-the-artwork) below.

---

## Not affiliated with Digital Extremes

Warframe Prime Hunter is an unofficial fan project. It is not affiliated with, endorsed,
sponsored, or approved by Digital Extremes Ltd.

---

## Written by a generative AI

**Effectively all of this project — code, tests and documentation — was written
by [Claude](https://www.anthropic.com/claude) (Anthropic), working from a human
owner's direction, review and decisions.** It is not a human-authored codebase
that an assistant helped with; it is the other way round.

Read it with that in mind. What follows is what the project actually does about
it, rather than a disclaimer that ends the sentence:

- **Everything is checked by running it.** An automated suite, including
  browser tests against the real pages, and the reasoning behind each design
  decision is written down in [`PROJECT.md`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/PROJECT.md) rather than left in a
  chat log. Where a rule exists, the incident that caused it is recorded.
- **No language model is in the data pipeline.** Nothing you see is generated,
  guessed or summarised at runtime. Every number comes from Digital Extremes'
  published drop tables and item manifest, parsed deterministically — see
  [`PROJECT.md §2`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/PROJECT.md). An AI wrote the parser; it does not run inside
  it.
- **It has been wrong.** Real bugs shipped and were caught later: a regex that
  silently matched nothing, a badge that told six Primes they were "never
  vaulted" when they need a Railjack, a farm list that came back empty with no
  explanation. Each is written up in the git history and in
  [`TODO.md`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/TODO.md). Assume more remain.
- **Nothing here is authoritative.** Cross-check anything that matters against
  the game or the [wiki](https://wiki.warframe.com/w/Prime) before spending
  hours or Void Traces on it. Known disagreements with the wiki are listed in
  [`TODO.md`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/TODO.md) rather than quietly patched over.

Licensing is unaffected: the code is MIT (see [LICENSE](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/LICENSE)), and the
game data belongs to Digital Extremes under the terms in
[`NOTICE.md`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/NOTICE.md). **This is an unofficial fan project**, not affiliated
with or endorsed by Digital Extremes.

---

## The dataset, as last built

| | |
|---|---|
| Primes catalogued | 173 (53 Warframes) |
| Farmable right now | 61 |
| In Prime Resurgence | 6 |
| Relics known | 830 (57 currently dropping) |
| Drop data from | official |

Read from Digital Extremes' published drop tables, and rewritten here
whenever they move. Live Void Fissures are deliberately not among these
figures: they turn over every hour or two, so a number on a wiki page
would be wrong before it was read. The site shows them live.
