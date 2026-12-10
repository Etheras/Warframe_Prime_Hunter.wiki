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

### The errand switches on *How to crack them* do not sit well as pills

**Owner, 2026-09-24**, on seeing the pills shipped: *Varzia* and *Trade* (and
*Baro*, the same control while he is on a relay) do not look good as pill
switches. Kept as they are for now; the owner means to rework that part of the
UI later. They share the heading's line with the tier tabs (`.tier-tabs
.mini-check` in `styles.css`), so a label, its count and a pill all compete
with the tabs for one row. **Ask the owner what they want before restyling** —
this is a look that was judged on screen, not a defect with one right answer.

### Confirm WFCD's component shape when `warframe-status` next releases

**Found 2026-09-24.** `warframe-items` v1.1276.0 moved every item's `components`
to bare references into a separate catalog (PR #992). `api.warframestat.us` is
expected to keep serving the expanded shape: the package expands references by
default, and `warframe-status` keeps that default. Nothing has been served in
the new version yet, because `warframe-status` has not released since 13:23Z on
2026-09-22. On its first release, read one item's `components` from the API and
check they still carry `name` and `drops`.

**v3.2.28 (2026-09-27) does not count.** Its `package-lock.json` still locks
`@wfcd/items` 1.1275.85, before the change, so this waits on a release that
locks 1.1276.0 or later. Read on 2026-10-01, when the API's components did
still carry `name` and `drops`.

**What is at stake is small now.** The relic link takes DE's drop table for
every part, and any part WFCD do not name gets DE's relics alone (`PROJECT.md
§7`, *A part's relics are DE's drop table and WFCD's record together*; the
refs-only input was checked under the rule before it). What
would still break is **Kavasa Prime Collar**, the one item with no DE recipe,
which reads WFCD's component names directly.

### CI's copy of DE's export index can trail DE's own after an update

**Found 2026-12-10**, when the two site builds after DE's 2026-12-09 update
failed the payload gate and the site stayed at its 2026-12-09 11:40Z build.

**What happens.** `origin.warframe.com` 403s the runner, so CI reads the export
index from `content.warframe.com` (`EXPORT_INDEX_HOSTS`; `PROJECT.md §7`, *The
403 is not routed around*). Origin's index moved at 2026-12-09 22:06:31Z.
Content's still served its copy dated 2026-10-28 at 09:35Z on the 10th, so the
CI builds in between read pre-update manifests: Kullervo Prime had no DE recipe,
and Rauta and Vitrica Prime's parts had no Ducats (DE shipped both in the export
before release, without `primeSellingPrice`). Two checks failed and, by *The
payload gate blocks* (2026-09-24), nothing was deployed.

**Probably not stuck.** After Citrine Prime's release (2026-09-23) CI had the new
recipes by the next morning: 161 of 172 Primes with a recipe, then 164 of 175.
Every CI build from 09-24 to 12-09 read the same 164 of 175, so the October date
is a minor refresh rather than a copy frozen for six weeks.

**What to do.** Read the first CI build after content's `Last-Modified` moves
(the build log prints *DE publish a recipe for N of M Primes*). If content has
not caught up within a day or two, the owner decides between keeping the block
and deploying with the export flagged as older than the drop table, the two
exact-name checks warning while it is. Relaying the index from the owner's PC is
ruled out by the 2026-09-16 decision.

### `node_modules` lost files on 2026-11-30, so every page test skips

**Found 2026-12-10.** At 19:11 local on 2026-11-30, something outside the project
deleted files from `node_modules` in the same minute as it deleted `.git/HEAD`,
`description`, `info/exclude` and git's sample hooks. `playwright-core` lost
`index.mjs`, `index.d.ts`, `README.md`, `LICENSE` and `NOTICE`, and `playwright`
lost `LICENSE` and `NOTICE`. Without `playwright-core/index.mjs` the ES-module
import fails, and `tests/test_pages.mjs` reports every test as skipped with
*"Playwright is not installed"*. That reads like a missing tool, not a broken one,
and the full run still exits 0.

**To do:** `npm ci` from `package-lock.json`, which downloads the packages again,
so it needs the owner's OK. Then run `node --test tests/test_pages.mjs`. The
Chromium build lives outside the project and was not checked. The git side was
repaired on 2026-12-10. What did the deleting was never found.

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

