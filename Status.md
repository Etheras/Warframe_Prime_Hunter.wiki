# Status

> **This page is generated.** It is assembled from [`TODO.md`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/TODO.md) in the repository by [`tools/wiki.py`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/tools/wiki.py) and rewritten on every full build.
>
> **Edits made here are overwritten.** Change the source file and open a
> pull request instead — that way one fact has one home.

## How to read this file

**Every open item is a `###` heading.** Grep for one, or scan the headings — that
is the index, and it is the only one.

**There used to be a summary table above each family**, one row per entry with a
size and a status. It was deleted on 2026-09-08 at the owner's direction, and the
reason is worth keeping because it took three separate incidents to see:

> A backlog with two places to say "done" will disagree with itself.

It did, repeatedly. Rows outlived their own entries by days — the wiki-permissions
test, the 404 page and `gunzip_capped` all sat "open" in a table for a week after
being fixed in the prose below. A sweep on the morning of 2026-09-08 removed
twenty such rows; **by that afternoon a fresh one had already appeared**, saying
the vault-filter switch was undecided after it had been declined and its entry
closed. The index was not failing to keep up — it was structurally unable to,
because closing an entry and closing its row are two acts and only one of them
is where the reader is looking.

So there is no index. The reasoning for anything shipped lives in `PROJECT.md §7`;
what is still open lives here, once.

**Two standing cautions, kept from that section because they are about this file
rather than about any entry.**

- **A `TODO.md` entry is not evidence.** Check it against the code before
  planning around it. Three entries have described work that had already
  shipped, and on 2026-09-08 one nearly cost a re-implementation of a working
  feature — the ranking already re-ranked on a fissure refresh, and both this
  file and the comment beside the code said it did not.
- **This file no longer claims that nothing is wrong on screen.** It said so on
  2026-08-24 and a sweep the next day found two things that were; it said so
  again on 2026-08-25 and the cadence sweep found six mission types costed at a
  third to a fifth of what the wiki says. Twice wrong is enough. What is true is
  narrower: every defect anyone has actually identified is either fixed or has an
  entry below.

### One refactor

Done on 2026-08-24 — the three slices of state moved into `shared.js` and both
drifts it had cost went with them (`PROJECT.md §7`). One residue, deliberately
left: the planner's wishlist lists only the parts you are missing, so a completed
part's button leaves the list and the counter has nowhere to wrap. Correcting a
mis-click there still means opening the item on the collection page — a property
of a worklist, not of the click, and worth deciding on its own merits.

### Citrine Prime ships unattended on 2026-09-23 — on the 24th, find what the pipeline missed

**Set by the owner on 2026-09-10.** The pipeline has never been watched meeting
a brand-new Prime, and the owner wants the first time to be unaided, so that
every flaw surfaces on its own instead of being papered over by hand. The goal
behind it: **the next Prime Access should need nobody's hand at all.** Citrine
Prime Access opens on **2026-09-23**
([DE's announcement](https://www.warframe.com/en/news/citrine-prime-access)).

**Do nothing on the 23rd.** No hand-dispatched run, no local build, no alias
added in advance. If a push lands that day for unrelated reasons, write down its
time — a push is a full build, and it blurs which mechanism delivered the items.

**What should appear, and what should not:**

| Item | Expected |
|---|---|
| Citrine Prime | Warframe |
| Steflos Prime | Primary — announced as a shotgun |
| Corufell Prime | announced only as a "heavy weapon": Melee if a heavy blade, Archgun if an arch-gun. Both are already mapped on both routes |
| Sphatika Prime Syandana, Alumeti Prime Sugatra, Prismatic Gem Prime Decoration, Spinele Prime Facial Accessory / Earpiece / Oculus | **absent** — Prime Access only, so bought rather than earned (hard rule 10), and cut by `NON_RELIC_CATEGORIES` |

**What runs unattended**, read from Task Scheduler on 2026-09-10. The first two
need this PC switched on, so record whether it was:

- *Warframe Prime Hunter data refresh*, every ten minutes: a local
  `build_data.py --if-changed`, then `gh workflow run publish.yml -f full=false`.
- *… (daily full rebuild)*, 18:07 local: `gh workflow run publish.yml -f full=true`.
- GitHub's own crons in `publish.yml`, which delivered about one tick in fifteen
  when measured — the comment in `tools/schedule.ps1` has the figures.

**Baselines, from the local build of 2026-09-10 18:02Z**, so a change on the 24th
can be attributed:

- `vaultSoon` flags the two oldest farmable releases: **Xaku Prime, Trumna Prime,
  Quassus Prime** (2024-11-13) and **Lavos Prime, Cedo Prime, Dual Zoren Prime**
  (2025-02-12). If the cadence comment beside `vaultSoon` in `build_data.py` is right — each
  Prime Access vaults the release from seven earlier — the first three go on the
  23rd.
- No item has `isNew`. Every part has an `itemCount`. Four parts have no `ducats`.
- **Plague Star also ends on the 23rd**, at 14:00Z — so rows that vanish that day
  have two possible causes. What separates them: **the event leaving changes
  nothing in the payload's items or relics at all.** DE list all three event
  bounties in their drop table year-round, so `relic_sources` keeps the Plague
  Star rows and no `farmableRelics`, `flags.farmable` or relic `sources` list
  moves. **The Ghoul Purge is the proof rather than the prediction**: it is not
  running now, and both Ghoul bounties still carry their relics in today's build.
  The whole expected delta is two things — `meta.bounties.events` **keeps** its
  `Level 55 - 65 Plague Star` key and loses `activation`, `expiry`, `tag` and
  `fee`, ending up the shape the Ghoul rows have today (it is built from
  `EVENT_BOUNTIES`, so the key cannot disappear); and the node leaves the ranked
  list unless *include event nodes* is ticked. **So an item that loses a farmable
  relic on the 24th is Citrine-day vaulting, and never the event.** For scale,
  measured 2026-09-17: 27 relics carry a Plague Star source, none exclusively —
  DE's 26 plus `Meso K8`, which reaches the node only through the Hemocyte fold.

**On the 24th, answer these — the deployed site first, because it is the one the
owner uses:**

```bash
curl -s https://etheras.github.io/Warframe_Prime_Hunter/data/prime-data.js | python -c "import json,sys;r=sys.stdin.read();d=json.loads(r[r.index('{'):r.rindex('}')+1]);[print(i['name'],i['category'],i['isNew'],bool(i.get('image')),i['farmableRelics'],[(p['name'],p['itemCount'],p.get('ducats'),p.get('plat')) for p in i['parts']]) for i in d['items'] if any(w in i['name'] for w in ('Citrine','Steflos','Corufell','Sphatika','Alumeti','Prismatic','Spinele'))]"
```

1. **Did all three arrive, in the right category, with none of the six
   accessories — and when?** `gh run list` and `data/feed-log.json` say which run
   carried them first (light or full; dispatch, cron or push) and how long after
   release.
2. **By which route?** `isNew: true` means DE's Public Export listed the item
   before the wiki page did — it is `fromExport`, in `build_data.py`. Did the wiki route take over
   later, and after how long?
3. **Are the parts right?** Names, quantities and Ducats against the wiki, and
   against the baseline above.
4. **Relics.** Are the new relics in `relics` with sources, is `farmableRelics`
   non-empty, and did the Primes vaulted that day go vaulted in the same build?
   Check against the `vaultSoon` baseline.
5. **Artwork and Platinum.** A picture, or the glyph fallback? When did `plat`
   appear? A missing `plat` is a supported state, so record the delay, not a
   defect.
6. **Local against deployed.** This machine reaches DE and the runner often does
   not — *Digital Extremes 403 the GitHub runner*, below. If the local
   `data/prime-data.json` carried them hours before the deployed one, that gap is
   the measurement.
7. **Run `python tests/test_build.py`** and record every red check. The likely
   candidates are `parts: only the items DE do not publish fall back` and the two
   `wiki coverage:` checks. Those fire if the wiki files Corufell under a section
   we do not know, or if a name needs `NAME_ALIASES`.
   **Read CI's own answer first.** Since 2026-09-11 every run ends with *Check the
   payload about to be published* — the same checks, against the payload that
   actually shipped — and it only warns until this entry has been read. Its
   `::warning::` on the runs of the 23rd is the deployed half of this question,
   and *The payload gate only warns* (below) is waiting on the answer.

**Suspected weak spots, from reading the code on 2026-09-10 — none of them seen
to fail yet:**

- **Delivery depends on DE answering the runner.** A light remote build only
  downloads when its fingerprint moves, and the fingerprint is DE's export hash
  plus the drop-table headers. If DE refuse the runner, the release may wait for
  the 18:07 full dispatch, or for the routes that do not depend on DE (the wiki
  page, WFCD's item data, the drop-table mirror) to catch up. If the lag turns
  out real, one candidate is to have the local `--if-changed` run, which does
  reach DE, dispatch `full=true` when it sees the export hash move. Not designed.
- **Parts from the drop-table fallback carry no quantity and no Ducats.**
  `catalogue.parts_from_droptables` builds `itemCount: None` with no `ducats`
  key, and `needOf` in `model.js` reads a missing quantity
  as 1, so a part that needs two would read as needing one. This only bites if
  DE's recipes and WFCD's list both miss the item.
- **A new weapon class disappears from the export route without a word.**
  `collect_prime_items` (in `official.py`) skips any `productCategory` missing
  from `PRODUCT_CATEGORY`, with no log line. Only the wiki route's category check
  would notice.
- **The Kavasa pin cannot tell "too new" from "broken".** The check `parts: only
  the items DE do not publish fall back` expects exactly `["Kavasa Prime Collar"]`,
  so a build that catches a Prime before DE's recipes arrive fails it. The owner
  chose on 2026-09-11 to exempt new Primes once the payload gate blocks; what
  "new" means is that entry's open question (*The payload gate only warns*).

**Read early, read-only, on 2026-09-23 at about 15:15Z, at the owner's request.**
This does not replace the 24th. It records a measurement that would not have kept
until then. Nothing had arrived on either side, and question 2 already has half
its answer: the export route could not deliver at all. That is now fixed on
this machine only, owner's decision, together with the related defects found
that afternoon and the next morning. See *The Citrine-day fixes run locally
only — push them once the Citrine test is read and the light build's cost is
settled*, below, and
`PROJECT.md §7` for the measurements. So from 2026-09-23 the local build is
**not** unaided and the deployed one still is: question 6 compares a fixed
pipeline with an unfixed one. The deployed side still ignores a CDN's `Age`, so
to learn when **DE** updated the drop table, read its `Last-Modified` directly:
it was 15:13:21Z. Plague Star left as predicted in both payloads:
`bounties.events` kept its key and lost `activation`, `expiry`, `tag` and `fee`.

**What the fixed local build showed at 16:03Z on the 23rd**, after one network
build run by hand at the owner's request. The deployed site had none of this at
the time.

- **Questions 1 and 2:** all three arrived by the export route, `isNew: true`, in
  the expected categories, with none of the accessories. The wiki's Prime page
  still did not list them.
- **When DE's sources moved:** export files at 14:13:57Z, export index at
  15:03:01Z, drop table at 15:13:21Z. That is 76 seconds after the 15:12Z local
  build had fetched the old table.
- **Question 4:** eleven new relics dropping, so all three items are farmable
  with four relics each. Fifteen relics stopped dropping. The changelog reads
  *Vaulted (4): Akbronco Prime, Quassus Prime, Trumna Prime, Xaku Prime*. So the
  cadence comment's three went, plus **Akbronco Prime, which nobody predicted**
  and whose flags now read `permanent` rather than vaulted.
- **Xaku, Trumna and Quassus read `farmable: false` with `vaulted: false`.** The
  `vaulted` flag comes from sources that have not caught up. How the page
  presents that combination is worth a look on the 24th.
- **Question 3:** all twelve parts had no quantity and no Ducats, because the
  relic link came only from WFCD's item record, which did not list them.
  **Fixed locally on the 24th**: the local payload now carries DE's counts and
  Ducats. See `PROJECT.md §7`, *A part's relics come from DE's drop table when
  WFCD have not indexed it*.
- **Question 5:** no artwork on any of the three, for the same reason and fixed
  in the same change. No `plat` either, which is a supported state.
- **Question 6, read at 06:52Z on the 24th:** the deployed payload still had
  167 items and 763 relics, no Citrine, and Xaku, Trumna and Quassus Prime still
  farmable. That is the pre-Citrine drop table, 15.5 hours after DE changed it.
  **WFCD are not the cause.** The runner reaches `www.warframe.com` and
  `content.warframe.com` (both 200 in CI's own probe), and the deployed build
  reads items and relics from DE exactly as the local one does. What holds it
  back is the cache windows, which are fixed locally only. From WFCD the
  deployed side takes the live feeds (the worldstate, because DE 403 the runner)
  and each part's relic link. The local side has taken the relic link from DE's
  table since the 24th whenever WFCD lack it.
- **Question 7:** against this local payload, three built-payload checks were
  red and every code test passed.
  - `parts: every one agrees with DE's own manifests` and `platinum: every
    Prime-part reward row carries ducats` were both the parts flaw in question
    3. Both have been green against the local payload since that fix on the
    24th, which leaves the next check as the only red one.
  - `platinum: every Prime-part reward row carries plat` failed because
    warframe.market has not listed the parts yet. The docs call a missing `plat`
    a supported state, so **this check cannot pass on release day for any new
    Prime**. It is the same shape as the Kavasa pin, and the payload gate will
    need the same exemption.
  - The Kavasa pin itself, `parts: only the items DE do not publish fall back`,
    stayed green, because these parts fell back to the drop table and not to
    WFCD's list.

**Then:** write each real flaw up as its own `###` entry, with its evidence, and
the owner decides which get fixed. Delete this entry once that is done: the
observation belongs in those entries, not here.

### The Citrine-day fixes run locally only — push them once the Citrine test is read and the light build's cost is settled

**Made 2026-09-23 and 24, and deliberately not pushed — owner's decision.** Each
has its own `PROJECT.md §7` entry:

- **DE's export manifests had been frozen since 27 August.** The cache checked a
  year-long window against the file name, when that window belongs to a hashed
  URL. See *A freshness window belongs to the URL it was declared for*.
- **A drop-table change the fingerprint saw could be built from the old body**
  and then not fetched again for days. See *A body is not fresh once its HEAD
  has seen a newer version*.
- **A CDN's `Age` was never counted**, which held the drop table's HEAD 17.7
  hours past DE's window on release day. See *A CDN's `Age` counts against
  `max-age`*.
- **WFCD's item data was not fingerprinted**, so nothing noticed WFCD catching
  up after a patch. See *WFCD's item data is part of the fingerprint*. This one
  and the `Age` fix were chosen instead of moving the build time, which the
  owner had asked about.
- **A part's relic link and an item's artwork came only from WFCD's item
  record**, which lagged DE by fourteen hours and more, so a new Prime shipped
  with no quantities, no Ducats and no picture. See *A part's relics come from
  DE's drop table when WFCD have not indexed it*.

The local scheduled build runs all of them from this working tree. CI builds
`main` from GitHub and has none of them, so the two sides can be compared.

**Two things will look odd locally and are expected.** The `Age` fix only
applies to windows written after it, so the drop-table HEAD fetched at 09:12Z on
the 23rd keeps its full day and is next asked at 09:12Z on the 24th. And the
first ten-minute run after the WFCD fix is a network build, because the saved
signature has no `itemsApi` key yet. How promptly WFCD are caught also depends
on the cadence: ten minutes today, 150 if *The refresh task still runs every ten
minutes* is settled towards the default.

**Before it is pushed:**

1. **The Citrine reading on the 24th**, which is the comparison this split
   exists for.
2. **The light CI build would re-download changed manifests on every run.** It
   restores the cache read-only and never saves one. So once DE's index moves,
   every light run until the next full build finds the new hashes missing and
   asks for them again. With a light run every ten minutes, that could be a
   hundred-odd downloads of files DE said to keep for a year. The seven
   manifests' compressed size has not been measured. Options include a light
   build saving the cache when a manifest changed, or leaving manifests to the
   full build. Not designed.
3. **The first network build after the fixes asks every windowed source once**,
   because a cache from before them has no `.url` recorded. On CI that is the
   first full build after the push. Expected and harmless, but it shows up in
   the logs as a burst.
4. **Check that DE's GET and HEAD agree on `Last-Modified`** once the HEAD is
   next asked, at 09:12Z on the 24th. Compare `official_droptables.gz.lastmod`
   (15:13:21Z) with `head_droptables`. Only a HEAD *later* than the body refuses
   the window, so a HEAD that lags is harmless. A HEAD that is persistently
   ahead of what the GET returns would still re-download the body on every
   network build.

**On the deployed side, still unfixed, predicted and not yet seen:** when the
wiki route brings Citrine in, its parts will come from WFCD's list or the
drop-table fallback instead of DE's recipes. That turns `parts: only the items
DE do not publish fall back` red, for a reason the Kavasa pin was never meant to
catch.

### WFCD's worldstate can go stale behind a 200, and the deployed site takes it as fresh

**Found 2026-09-24 at 07:13Z**, while looking at the owner's idea of watching
WFCD's `/heartbeat` and `/pc` for outages when the data does not refresh.
Measured between 07:13Z and 07:15Z:

- **DE's worldstate:** `Time` 47 seconds old, current.
- **WFCD's `/pc`:** `timestamp` 05:43:48Z, about 90 minutes old, served as a
  Cloudflare `HIT` under `max-age=120`.
- **WFCD's `/pc/fissures`, the build's `FISSURES`:** 33 fissures, **every one
  already expired**. The earliest had expired at 05:49Z.
- **WFCD's `/heartbeat`:** `200 {"message":"Success"}` throughout.
- **The deployed payload built at 07:12Z:** `meta.feeds` says `proxy` for all
  four feeds, `meta.stale` is empty, and there are no fissures at all. Nothing
  told the reader.

**Why.** `from_chain` in `build_data.py` takes any non-empty answer from WFCD as
good. The content-age judgement, `WORLDSTATE_MAX_AGE` against DE's `Time`,
exists only on DE's side. The deployed build takes all four live feeds from WFCD
because DE 403 the runner, so the site the owner uses depends entirely on WFCD's
freshness, and nothing checks it. *Zero fissures is normal* is exactly what
hides it. The page's own live poll reads WFCD's fissures directly, so it gets
the same stale list.

**`/heartbeat` is not the signal.** It says the app answers, not that its data
moves: it said *Success* through this whole outage. The signal is `/pc`'s
`timestamp`. That is the same content-age question the build already asks of DE,
with the same 15-minute ceiling, and it costs one request of about 28 KB
compressed, inside WFCD's own `max-age=120`.

**Shape, not designed:** judge WFCD's answer by `/pc`'s `timestamp`. Past the
ceiling, treat it as a miss and fall through to our own cached copy, and flag it
stale with a reason the banner can state, for example *"WFCD's copy is 90
minutes old"*. The feed log could record WFCD's age per build, to measure how
often this happens. Not yet known: how long this outage lasted.

### Confirm WFCD's component shape when `warframe-status` next releases

**Found 2026-09-24.** `warframe-items` v1.1276.0 moved every item's `components`
to bare references into a separate catalog (PR #992). `api.warframestat.us` is
expected to keep serving the expanded shape: the package expands references by
default, and `warframe-status` keeps that default. Nothing has been served in
the new version yet, because `warframe-status` has not released since 13:23Z on
2026-09-22. On its first release, read one item's `components` from the API and
check they still carry `name` and `drops`.

**What is at stake is small now.** The relic link falls back to DE's drop table
for any part WFCD do not name (`PROJECT.md §7`, *A part's relics come from DE's
drop table when WFCD have not indexed it*, checked with a refs-only input). What
would still break is **Kavasa Prime Collar**, the one item with no DE recipe,
which reads WFCD's component names directly.

### The refresh task still runs every ten minutes, and `PROJECT.md §4` still argues for it

**Found 2026-09-15, preparing to clear.** Two things disagree with the 150-minute
cadence `tools/schedule.ps1` has defaulted to since 2026-09-09
(`$EveryMinutes = 150`, the bounty rotation — `PROJECT.md §7`, *The cadence is
the bounty rotation*; `README.md` says 150 too):

- **The registered task.** `Get-ScheduledTask` on this machine reads *Warframe
  Prime Hunter data refresh* as repeating every **PT10M**, from a start boundary
  of 2026-09-04T18:32. A new default reaches only a task registered after it,
  and this one predates it. So `gh run list` shows a dispatched light build
  every ten minutes — 144 a day where the default makes 9.6, each a local build
  asking DE and a CI build asking WFCD — and the deployed `data/feed-log.json`
  held 105 light builds in the 24 hours to 2026-09-15T19:22Z.
- **`PROJECT.md §4`**, *Install the ten-minute task*, still says the task runs
  `--if-changed` "every ten minutes", and keeps a *Why ten minutes* argument
  whose one reason, the fissure badges, `§7` records as expired on 2026-09-08.

**Leave the task alone until the Citrine test has been read on the 24th** — that
entry lists the ten-minute task among what runs unattended, so changing the
cadence first changes the experiment. Then it is the owner's call which side
moves: re-register at the default and rewrite `§4`, or keep ten minutes and say
so in `§7`.

### Not work

The availability precedence asks for something that is **already true** — see its
entry. *Conditioning the fissure bonus on a live fissure* was **[settled] against**
and then done anyway on 2026-08-24, at the owner's direction — the entry is gone
and `PROJECT.md §7` records both the reversal and what it cost.
Six answered questions sit under **Settled**; the one that was partly reopened had
its open half closed on 2026-08-24, and what remains of it is a note explaining why
Railjack levels are absent on purpose. Four wiki edits sit under **Should be fixed
on the wiki, not here** — those are edits to `wiki.warframe.com`, not to this
repository.

---

---

The open items themselves are the headings of [`TODO.md`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/TODO.md), where the reasoning, the measurements and the arguments against live. This page carries the orientation only — there is deliberately no summary list, here or there.

