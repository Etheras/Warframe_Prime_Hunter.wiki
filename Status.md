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

**Nothing is currently wrong on screen.** This list opened with seven entries that
were; they shipped later the same day and have been deleted rather than ticked,
with the reasoning in `PROJECT.md §7` — *A part can be a whole Prime*,
*Availability buckets*, *Profit-Taker is four places*, *Nodes that are the same bet
are one row*, the run-mode table and the fissure section — plus a new focus rule in
`STYLE.md §6`. What is left below is work that makes the app better rather than
work that makes it correct.

### Sentences that are no longer true

| Entry | Where | Size |
|---|---|---|
| Three comments describe things that no longer exist | `schedule.ps1`, `index.html`, `build_data.py` | small |

### The worldstate is already cached, and barely read

| Entry | What it unlocks | Size |
|---|---|---|
| The worldstate publishes far more than the two fields we read | stage counts, bounty levels, `minMR`, real bounty names | large — parent of the two below |
| Read each bounty's rotation letter directly — the worldstate already says it | one node's Aya today, correctness always | session |
| Baro's actual stock is published, and never read | *back in 6 days* on the label; what he is really selling | session |

One more sits under **Settled** and should not be read as closed: *Enemy levels are
missing for 31% of live-relic nodes* is marked **[partly reopened]**, and the
reopened half is free — all 13 bounty nodes still carry `lvl: null` (verified
2026-08-24) while both the worldstate and our own node names give the numbers, so
bounties lose every level tie-break by default. Same sweep, same sitting.

### Model and ranking

| Entry | Size |
|---|---|
| Several of those modes are not round-based at all | session |
| Our four invented "mission types" leak into the ranking | session |
| What the misses are worth, in Ducats | session |
| A concentrated farm finishes a relic sooner than a diluted one | session — needs a size chosen by hand |

### Interface

| Entry | Size |
|---|---|
| The planner can only be ranked one way | session |
| A Mastery Rank field in the header | session |
| A priority flag on the farm list | session |
| A part you cannot reach still reads as one you can | session — hypothetical on today's data |
| The endless-fissure bonus is only stated on the collecting side | small |
| The Railjack opt-in gate stands in front of your only option | small |
| The node list is the top eight and a hover, not a table | small |
| The meta line is now 6.68:1, and the floor is 7:1 | small — a decision, not a fix |

### One refactor

| Entry | Size |
|---|---|
| The two pages own the same state, and have already drifted twice | large |

### Cannot be finished today — and why

| Entry | Waiting on |
|---|---|
| Plague Star and Profit-Taker are the same shape, modelled two ways | Plague Star to run |
| The Ghoul and Plague Star detection has never seen a live event | either event to run — the `tag` half can be done now |
| Void Traces: the exchange rate that would let them be scored | one answer from the player: *are you trace-limited?* |
| Expected openings for everything, not for the worst one | the line above — the same trade decides its sign |
| Radiant or Intact is all a recruiting-chat squad can agree on | a decision about a third sidebar option |
| Nine rotation-bearing mission types are still unverified | wiki checking; tedious, not blocked |

### Not work

The availability precedence asks for something that is **already true** — see its
entry. *Conditioning the fissure bonus on a live fissure* is **[settled]** against.
Six answered questions sit under **Settled**, five of them closed and the sixth
partly reopened as noted above. Four wiki edits sit under **Should be fixed on the
wiki, not here** — those are edits to `wiki.warframe.com`, not to this repository.

---

---

Each row above is a heading in [`TODO.md`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/TODO.md), where the reasoning, the measurements and the arguments against live. This page carries the index only.

