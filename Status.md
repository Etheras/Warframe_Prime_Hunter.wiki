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

### Two availability oddities left by Citrine day

**Seen on 2026-09-23 and 24, on the first builds with Citrine's drop table.**
The rest of what that release taught is in `PROJECT.md §7`, from *A freshness
window belongs to the URL it was declared for* onwards.

- **Akbronco Prime is marked never vaulted, but has no relic route.** Its
  `permanent` flag is the wiki's `(P)`, *Never Vaulted*, and that did not
  change. What changed is that DE's drop table of 15:13:21Z stopped dropping
  every relic carrying its Blueprint or its Link (Lith A12 was among the fifteen
  that went). So `farmable` went false, and the changelog listed it as vaulted.
  Bronco Prime, its other ingredient, is still farmable. Check in game whether
  those two parts moved to relics not yet in DE's table, or whether the wiki's
  marker is now wrong. If it is the marker, it belongs under *Should be fixed on
  the wiki, not here*.
- **Xaku, Trumna and Quassus Prime read `farmable: false` and `vaulted:
  false`.** `vaulted` comes from WFCD's item record, which lags DE. Check what
  the page shows for that combination, since neither the vaulted badge nor a
  farm route applies to it.

### Confirm DE's GET and HEAD agree on the drop table's `Last-Modified`

**Left over from the Citrine-day fixes** (`PROJECT.md §7`, *A body is not fresh
once its HEAD has seen a newer version*). Only a HEAD whose date is *later* than
the body's refuses the body's window, so a lagging HEAD is harmless. But a HEAD
persistently ahead of what the GET returns would re-download the body on every
network build. Check once this machine next asks the HEAD, at 09:12Z on
2026-09-24 or on the first network build after it: compare
`official_droptables.gz.lastmod` (15:13:21Z) with the `last-modified` in
`head_droptables`.

### Retire three planner checkboxes, and generalise Railjack into "don't count caches"

**Owner's request, 2026-09-24:** *"Try to get rid of Count Aya Drops, Include
event nodes and Include Railjack checkboxes. For Railjack (and a more
generalized checkbox) would be to not calculate caches."*

What each does today, from `plan.html`'s tooltips and `PLAN_OPTIONS` in
`model.js`:

- **Count Aya drops** (`p-aya`, on by default): Aya is counted in full when
  Varzia stocks a relic on the list, and at 30% otherwise.
- **Include event nodes** (`p-event`, off): event nodes whose event DE's drop
  table does not name. A running event bounty the build can see already appears
  without it.
- **Include Railjack** (`p-railjack`, off): Railjack is its own activity. A
  relic that drops nowhere else is shown anyway.

**Questions to settle before building:**

1. With each switch gone, which fixed behaviour does it become? For example,
   Aya always counted, event nodes only when the build can see them running.
2. **"Not calculate caches"**: in the model, `Caches` is the Railjack mission
   type (`FIXED_LENGTH` in `rotation.js`: 38 live nodes, all Proxima, paying two
   cache rewards). Does the new switch mean exactly those, or cache-style
   objectives more broadly?
3. Stored planner state (`wfprimes.plan.v1`) carries these keys, so a removed
   option needs a migration rather than a silent leftover.

### Every checkbox a pill switch, with short words at each end instead of a label above

**Owner's request, 2026-09-24:** make all the checkboxes pill switches, and
change the pill switch itself so that it has no text above it, only more
accurate, minimal text to the left and right. The one existing switch,
*Capped Void Traces* (`check-switch` in `plan.html`), already has ends, *room to
spare* and *at the cap*, but keeps a label above them. **Read `STYLE.md` first**,
§6 for the controls and §8 before debugging. The collection page's `.check`
boxes and the planner's are the same component, so this is both pages. Each
switch needs its two end words chosen, and those should be put to the owner as
a list before anything is restyled.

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

