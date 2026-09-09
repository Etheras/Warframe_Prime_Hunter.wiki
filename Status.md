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

### Cannot be finished today — and why


**Two of those three now have a date, given by the owner on 2026-09-02 from DE's
own announcement: Operation Plague Star runs 2026-09-09 to 2026-09-23, all
platforms.** That is the first time anything in this table has had one.

**What it is worth doing before the 9th, rather than during it.** The window is
two weeks and the observation itself is a few minutes, but it can only be made
while the event is live, and the thing being observed is *what the worldstate
looks like* — which cannot be reconstructed afterwards from a memory of having
looked. So the preparation is the part with a deadline:

- ~~**Land the `tag` half first.**~~ **Done 2026-09-04, five days early.** The
  matching it asked for already existed; what was missing was coverage, and
  writing it found two untested things — DE's `Desc` is an internal path where
  every test fed prose, and the tag branch had never been exercised at all
  because `EVENT_TAGS` is empty until something is seen. Both are tested now,
  and the entry below records a third finding that is **not** fixed: the
  syndicate half of the detector cannot fire when DE answer.
- ~~**Capture the tag itself when it appears.**~~ **Nothing to do — it captures
  itself.** Checked 2026-09-08 by putting a synthetic live entry through the
  real `find_live_events` and `build_bounty_meta`: the row that reaches the
  payload is `{event, activation, expiry, tag, node}`, spread into
  `meta.bounties.events[<bounty node>]` at `build_data.py:1075`. So the tag is
  **published**, not merely logged, and the first build after the event opens
  carries it. That matters because the build log this entry planned to read goes
  to `conhost --headless` 144 times a day and nobody sees it. One command gets
  it, and it works against the deployed site rather than needing a local build:

  ```bash
  curl -s https://etheras.github.io/Warframe_Prime_Hunter/data/prime-data.json | python -c "import json,sys;print(json.dumps(json.load(sys.stdin)['meta']['bounties']['events'],indent=2))"
  ```

  Then put the real tag into `EVENT_TAGS` as a fact. **Do not guess it now** — a
  wrong tag matches nothing and reads as "not running", which is the exact
  failure the empty map exists to avoid.
- **Capture the whole entry, not the answer — done for a Ghoul Purge on
  2026-09-09, still open for Plague Star.** A Ghoul Purge was live and both
  shapes are pasted into `PROJECT.md §7`, along with what they settled: there
  are **two** event shapes rather than one (`maximumScore` is `null` and
  `interimSteps` is `[]` on a recurring alert — those belong to the scored
  *Operation* shape), and DE's real `Desc` path is
  `/Lotus/Language/GameModes/RecurringGhoulAlert`, which is **not** what the
  invented fixture guessed. That value is now pinned in `test_build.py`.

  Plague Star is the one still to take, and it is likely to be the shape that
  carries *both* — a scored operation delivered through bounties — so it is not
  a duplicate of the capture already made. Run both while it is live and paste
  into `PROJECT.md`:

  ```bash
  curl -s https://api.warframe.com/cdn/worldState.php | python -c "import json,sys;d=json.load(sys.stdin);print(json.dumps([g for g in d.get('Goals',[]) if 'plague' in json.dumps(g).lower()],indent=2))"
  ```
  ```bash
  curl -s https://api.warframestat.us/pc/events | python -c "import json,sys;print(json.dumps([e for e in json.load(sys.stdin) if 'plague' in json.dumps(e).lower()],indent=2))"
  ```

  Both, not one: DE's `Goals` is the source `from_chain` asks first and its
  `Desc` is an internal path, while WFCD's is prose — the two shapes are the
  thing worth having side by side.

  **And `Goals` is the field, not `Events`.** Searching the worldstate for
  "plague" on 2026-09-09 returned five hits and not one was an event: they are
  `Events[20].Messages[*]`, a news item titled *"Operation: Plague Star
  Returns!"* posted 09-02. Its `EventEndDate` is 2026-09-23T00:00:00Z, so DE
  publish the end date in the news feed days before the Goal exists — useful as
  an early warning, and a trap for anyone grepping.
- ~~**Check the detection actually fires.**~~ **Our half is verified, 2026-09-08,
  a day early and by staging.** A live window planted on `meta.bounties.events`
  put **both** gated rows into the ranking with *Include event nodes* still
  **off** — `Level 15 - 25 Plague Star` (Bounty, Cetus) and `Hemocyte` (Enemy) —
  and reverting the window removed exactly those two and nothing else: 234
  places to run became 232, 115 genuinely different became 113. The two rows are
  gated by different mechanisms and both were exercised: the bounty through
  `bountyEvent(s)`, the Hemocyte through `access: "event:Plague Star"` →
  `eventWindow("Plague Star")`, which resolves by scanning for `e.event === name`
  because the payload is keyed by bounty node rather than by event name. Neither
  carries an `Event:` planet prefix, which would have gated them permanently
  through `isEventNode`'s first clause whatever the event was doing.

  **What that does not prove is the half only DE can answer**: the shape of the
  real entry. The staged tag was invented. If the detection does *not* fire
  tomorrow, capture the raw entry with the commands above — that is the fixture
  this could never be written against.

**The second date on this page was Baro, 2026-09-04 to 09-06, and it has been
kept.** His manifest was read at 13:24Z on the 04th, 24 minutes into the window:
41 rows, one of them a relic, resolved first-party to `Axi M5`. Both Baro entries
carry the measurement and neither is waiting on a window any more. He empties
again at 2026-09-06T13:00Z and returns around 09-18, so **anything that wants a
live manifest as a test fixture has to be committed before the 6th** — the raw
captures are in a session scratchpad, not the repo.

*Seven rotation-bearing mission types* used to sit in this table waiting on "wiki
checking; tedious, not blocked". **The wiki checking was done on 2026-08-26** and
the entry moved up to *Model and ranking*, because what it is waiting on now is the
owner, not the wiki. Seven mission types that carry no rotation confirmation at all
are still unverified and are still tedious, but they are no longer what blocks it.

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

