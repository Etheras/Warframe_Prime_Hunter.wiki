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

**Then:** write each real flaw up as its own `###` entry, with its evidence, and
the owner decides which get fixed. Delete this entry once that is done: the
observation belongs in those entries, not here.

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

