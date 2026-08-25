# Status

> **This page is generated.** It is assembled from [`TODO.md`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/TODO.md) in the repository by [`tools/wiki.py`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/tools/wiki.py) and rewritten on every full build.
>
> **Edits made here are overwritten.** Change the source file and open a
> pull request instead — that way one fact has one home.

## What is open, at a glance

**Swept against the code on 2026-08-24.** Every row below was checked to still be
true; two entries had shipped and were rewritten to what is actually left of them.
Titles are given verbatim so they can be grepped — each one is a `###` heading
further down, where the reasoning lives.

*Size* is honest rather than optimistic: **small** is a few lines and one file,
**session** is an afternoon including the test, **large** touches the pipeline, the
payload and both pages.

**Two things are currently wrong on screen**, both found on 2026-08-25 and both
measured against that day's build or the one before. This paragraph said *"Nothing
is currently wrong on screen"* until they were checked. A third — both Onslaught
nodes ranked at exactly twice their true rate — was found and **fixed** the same
day; `PROJECT.md §7` has the reasoning.

- The planner runs an **endless-mission optimiser over missions that are not
  endless**: 28 of the 38 live `Caches` nodes are costed at six caches and 6 of the
  21 live `Spy` nodes at four vaults, against three of each. The row then prints
  *"Worth staying six rounds"* for a run that ends after three. Entry: *Several of
  those modes are not round-based at all*.
- The *Still needed* panel counts relics the reader's own switches have turned off.
  Live today on all three **Lex Prime** parts. Entry: *A part you cannot reach
  still reads as one you can*, whose own correction claimed the opposite.

All three were the same family: **a round is not a universal unit of effort**, the
heading two of them sit under. The unit the ranking divides by was assumed in three
different ways and checked in none — one is now checked, and the two below are the
rest of it.

The seven entries this list opened with were genuinely wrong on screen; they
shipped later the same day and have been deleted rather than ticked, with the
reasoning in `PROJECT.md §7` — *A part can be a whole Prime*, *Availability
buckets*, *Profit-Taker is four places*, *Nodes that are the same bet are one row*,
the run-mode table and the fissure section — plus a new focus rule in `STYLE.md §6`.

### Sentences that are no longer true

| Entry | Where | Size |
|---|---|---|
| Two comments describe things that no longer exist | `index.html`, `build_data.py` | small |
| The mockup mechanism is documented but cannot run under its own server | `serve.py`, `README.md` | small — a decision, not a fix |
| `npm test` silently drops a whole suite | `package.json` | small |

### The worldstate is already cached, and barely read

**Mostly read now.** The sweep of 2026-08-24 took the rotation letter per tier, the
stage counts and the bounty levels; `PROJECT.md §7` records what that corrected.
What is left of the entry is two fields and a warning about one of them.

| Entry | What is left | Size |
|---|---|---|
| The worldstate publishes far more than the two fields we read | `type` (with a trap in it) and `rewardPoolDrops` as a cross-check | session |
| Baro's actual stock is published, and never read | *back in 6 days* on the label; what he is really selling | session |

### Model and ranking

| Entry | Size |
|---|---|
| A run's fixed cost is not priced, so Capture wins everything | session — measured, and the largest known distortion |
| `RUN_OVERHEAD` is two *rewards* on a node where a reward is two zones | small — no effect today, left open on purpose |
| Our four invented "mission types" leak into the ranking | session |
| What the misses are worth, in Ducats | session |
| A concentrated farm finishes a relic sooner than a diluted one | session — needs a size chosen by hand |

### Interface

| Entry | Size |
|---|---|
| A Mastery Rank field in the header | session |
| A priority flag on the farm list | session |
| A part you cannot reach still reads as one you can | session — **live on three Lex Prime parts today**, not hypothetical |
| The endless-fissure bonus is only stated on the collecting side | small |
| The Railjack opt-in gate stands in front of your only option | small |
| The node list is the top eight and a hover, not a table | small |
| The meta line is now 6.68:1, and the floor is 7:1 | small — a decision, not a fix |

### One refactor

Done on 2026-08-24 — the three slices of state moved into `shared.js` and both
drifts it had cost went with them (`PROJECT.md §7`). One residue, deliberately
left: the planner's wishlist lists only the parts you are missing, so a completed
part's button leaves the list and the counter has nowhere to wrap. Correcting a
mis-click there still means opening the item on the collection page — a property
of a worklist, not of the click, and worth deciding on its own merits.

### Cannot be finished today — and why

| Entry | Waiting on |
|---|---|
| Plague Star and Profit-Taker are the same shape, modelled two ways | Plague Star to run |
| The Ghoul and Plague Star detection has never seen a live event | either event to run — the `tag` half can be done now |
| Void Traces: the exchange rate that would let them be scored | one answer from the player: *are you trace-limited?* |
| Expected openings for everything, not for the worst one | the line above — the same trade decides its sign |
| Radiant or Intact is all a recruiting-chat squad can agree on | a decision about a third sidebar option |
| Nine rotation-bearing mission types are still unverified | wiki checking; tedious, not blocked |
| Several of those modes are not round-based at all | the two mapping questions in the row above — **measured, and wrong on screen** in the meantime: 59 of 242 live nodes |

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

Each row above is a heading in [`TODO.md`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/TODO.md), where the reasoning, the measurements and the arguments against live. This page carries the index only.

