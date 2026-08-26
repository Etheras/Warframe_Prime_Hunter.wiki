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

**Nothing is currently wrong on screen**, as of 2026-08-25 — but treat that as a
claim to re-check rather than one to trust. It read exactly this on 2026-08-24 and
a sweep the next day found two things that were, one of them live on three parts.

Four defects shipped that day and their entries are gone, with the reasoning in
`PROJECT.md §7`: both Onslaught nodes ranked at twice their true rate; 38 live
nodes costed as endless when they are not; the *Still needed* panel counting
relics the reader's own switches had turned off; and an opt-in gate standing in
front of the only route six Primes have.

That family is closed. The last of it was not a wrong number but an unreachable
one: **Spy nodes and the eleven pre-refined nodes never appeared in the rows
either page rendered**. The planner's ranking can now be expanded in place, which
puts all 92 places on screen — Elite Sanctuary Onslaught at #38, and Pago and Bode
the first Spy nodes either page has ever shown.

**The collection drawer still caps at eight with no way out**, which is the same
defect one page over. Entry: *The collection drawer has no way past its eight
spots*.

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
| The endless-fissure bonus is only stated on the collecting side | small |
| The collection drawer has no way past its eight spots | small — the planner's half shipped 2026-08-25 |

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
| Expected openings for everything, not for the worst one | nothing — *are you trace-limited?* was answered at 500 on 2026-08-25; this is now ordinary work |
| Nine rotation-bearing mission types are still unverified | wiki checking; tedious, not blocked |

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

