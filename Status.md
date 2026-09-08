# Status

> **This page is generated.** It is assembled from [`TODO.md`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/TODO.md) in the repository by [`tools/wiki.py`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/tools/wiki.py) and rewritten on every full build.
>
> **Edits made here are overwritten.** Change the source file and open a
> pull request instead — that way one fact has one home.

## What is open, at a glance

**Swept against the code on 2026-08-26.** Every row below was checked to still be
true; the cadence row changed shape and the Mastery Rank row shipped.
Titles are given verbatim so they can be grepped — each one is a `###` heading
further down, where the reasoning lives.

**Five rows added 2026-09-04**, under *Findings of 2026-09-04*. Three came from
the owner watching the thing run for two days, which found what no local suite
was ever going to:

| Entry | What it is | Size |
|---|---|---|
| ~~The freshness fingerprint asks DE directly~~ | **fixed 2026-09-04**, same day it was reported; reasoning in `PROJECT.md §7` | done |
| ~~The scheduled task steals focus every ten minutes~~ | **fixed 2026-09-04** with `conhost --headless`; reasoning in `PROJECT.md §6` | done |
| ~~An anchor for the ten-minute refresh, from the data rather than a grid~~ | **decided and shipped 2026-09-05**: no derived schedule, but the grid moved two minutes off the hour; reasoning in `PROJECT.md §7` | done |
| ~~The daily FULL build's anchor is not being delivered~~ | found and **fixed 2026-09-05** on the owner's direction: `-DispatchRemote` installs a second daily job for it; reasoning in `PROJECT.md §7` | done |
| Does a missed daily task really run on the next boot? | the `-StartWhenAvailable` fallback is documented and set, not measured — one field to read the first morning the machine was off at 18:07 | nil |
| Two battery defaults were never examined | `DisallowStartIfOnBatteries`/`StopIfGoingOnBatteries` shipped True since the script was written; **overridden 2026-09-05**. Invisible here — this machine is a desktop | done |
| Baro's relic should live only while he is on the relay | **decided and shipped 2026-09-04**; reasoning moved to `PROJECT.md §7` | done |
| Vendor `ItemType` paths have a general rule, and we found one case of it | reference read from two MIT repos; nothing copied, pending approval | note |

**A row was added on 2026-08-26 and deleted on 2026-08-27**, in the same two days
that produced it: *The standalone runs both pages' wiring twice, and it shows*
came from the first session that ever drove the built single file in a browser
rather than reading it as text, and it named seven defects confined to `dist/`.
All seven shipped, the reasoning is in `PROJECT.md §7`, and the page tests now
open `dist/warframe-prime-hunter.html` and press its buttons — which is the part
worth keeping, because the gap was never any one of the seven.

**A row added in its place lasted a few hours**: the two pages restored a
self-contradictory backup differently from each other, found while proving that
fix. It is settled and gone too — neither page corrects such a file now, both
report it in the same words, and `PROJECT.md §7` has why the reasoning behind the
old behaviour was wrong about its own cause.

**Neither is what those two days left behind.** That is a cadence rather than a
backlog row: a security audit and a feature-usability audit, monthly, both
baselined 2026-08-27 and both next due 2026-09-27, postponed a month whenever no
commits have landed. It lives in `PROJECT.md §2` and has no entry here, because a
recurring obligation is not outstanding work — it is due on a date, and that date
is written where the rule is.

*Size* is honest rather than optimistic: **small** is a few lines and one file,
**session** is an afternoon including the test, **large** touches the pipeline, the
payload and both pages.

**This file no longer claims that nothing is wrong on screen.** It said so on
2026-08-24 and a sweep the next day found two things that were; it said so again on
2026-08-25 and the cadence sweep of 2026-08-26 found six mission types costed at a
third to a fifth of what the wiki says they cost, two of them the largest modes in
the dataset. The claim has now been wrong twice running, which is enough. **What is
true is narrower and worth stating instead:** every defect anyone has actually
identified is either fixed or has an entry below. Whether the ranking is *right*
turns on the open question in *A round is not a universal unit of effort*, and
until that is settled nobody should write the reassuring sentence again.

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

**Both lists can now be seen whole** — the drawer got the same treatment the same
day, so Spy nodes and the pre-refined eleven are reachable on either page.

### Security

Nine findings from the re-review of 2026-08-28. **No Critical and no High** —
both Highs from the previous review were re-tested and are fixed. These come
first in this file because they are security work, not because any of them is on
fire.

**Two of the nine were already asked and answered**, by the owner on 2026-08-26,
and are marked below rather than re-opened — the second review re-filed them
without knowing they had been declined. **A tenth entry was here that neither
review filed**, found while checking one of those two against the code, which is
the same way four of the first review's twelve outcomes arrived.

**Seven shipped on 2026-09-01** and their entries are gone, with the reasoning
in `PROJECT.md §7`: the mutable action tags, the non-atomic feed-log write, the
privacy footer naming a host the site never contacts, the unvalidated `filters`
section of a backup, **the wiki job's repo-writing token, now held by a job that
runs no build**, **the unbounded downloads and decompression, now a ceiling per
source at twice what it measures**, and **LAN mode, which was removed rather
than documented** — the review offered "say so" or "add HTTPS" and the owner
took neither, so `serve.py` is loopback-only and refuses to bind anything else.

**An eighth shipped in half.** The freshness stampede is gone —
serve-then-refresh, one background check, the page polling until it settles —
and what the fix *guards rather than removes* keeps the entry: page serving
still writes the builder's cache. The entry was renarrowed rather than deleted,
which is the honest shape when a finding had two bullets and one of them
shipped.

Five things worth carrying forward, because none was in the findings:

- **The footer could not have been fixed by correcting the footer.** The payload
  field it read was a single string chosen by whether artwork is local, and a
  build can use both hosts. The field had to be able to say so first.
- **The `filters` gap was narrower than filed.** The collection page already
  validated every one of those keys where it read them, `sort` included. What
  shipped is consistency inside `parseBackup` and defence in depth, not a hole
  being closed — see the note in `PROJECT.md §7`, which says so rather than
  claiming the larger win.
- **Removing a feature was on the table and nobody had offered it.** Both
  reviews and this file framed LAN mode as a documentation-or-encryption choice.
  It was neither: the mode bought a convenience and cost a paragraph the reader
  had to weigh correctly at the wrong moment, so it went. Worth remembering the
  next time a finding arrives with two options in it.
- **The wiki fix was not the fix that was asked for.** Both the review and this
  file said "confine `contents: write` to the step that pushes", and GitHub has
  no per-step permissions — the scope is per job and per workflow, nothing
  finer. The available fix was a second job, which is a bigger edit than the
  wording implied and buys the same thing. A finding phrased as a small change
  is not evidence that a small change exists.
- **The ceilings are tight because refusing is cheap, not because the numbers
  are confident.** The owner chose twice each measured figure where this file
  had proposed three times. That is only safe because an oversized response
  takes the path a failed fetch already takes — next host, then the cached copy,
  then `meta.stale` — so a ceiling set too low costs a stale build and a named
  log line rather than a broken one. **Read a "source over its ceiling" line as
  "raise the number", not as an attack.** `de_worldstate` is the one most likely
  to say it, because it carries whatever events are running.

| Entry | Size |
|---|---|
| A backup import will read a file of any size **[settled — declined 2026-08-26]** | not open — re-filed unchanged by the second review; the answer is in `PROJECT.md §7` |
| ~~`gunzip_capped` turns a refused download into a short one~~ | **code fixed 2026-09-02, pinned 2026-09-05** — it was repaired the day it was found and nothing asserted it; four cases now do |
| ~~The wiki-permissions test matches spellings, not the property it names~~ | **fixed 2026-09-04**, recorded below the same day; this row outlived it |
| ~~The pin count in `dependabot.yml` was stale the day it was written~~ | **fixed 2026-09-05** — eleven lines, all pinned, seven distinct actions |

### The worldstate is already cached, and barely read

**Mostly read now.** The sweep of 2026-08-24 took the rotation letter per tier, the
stage counts and the bounty levels; `PROJECT.md §7` records what that corrected.
What is left of the entry is two fields and a warning about one of them.

| Entry | What is left | Size |
|---|---|---|
| The worldstate publishes far more than the two fields we read | `type` (with a trap in it) and `rewardPoolDrops` as a cross-check | session |
| ~~Varzia's shelf is published outright, and we infer it instead~~ | **found and shipped 2026-09-05** — the rows are read first, the convention is the fallback; `PROJECT.md §7` | done |
| ~~`flags.resurgence` misses a Prime whose path is a codename~~ | **found and shipped 2026-09-05** — resolving the manifest recovers Euphona Prime, live now, and Cobra & Crane on the previous rotation | done |
| Baro's actual stock is published, and never read | **read 2026-09-04: 41 rows, one relic — `Axi M5`, resolved first-party.** No longer blocked on a window; what is left is whether to build it | session |

### Model and ranking

| Entry | Size |
|---|---|
| Seven rotation-bearing mission types are still unverified | **five now** — `Legacyte Harvest` verified AABC, `Skirmish` undocumented, `The Circuit` disputed; checked 2026-09-02 |
| `The Circuit` may be two different modes wearing one name | **the owner's, to settle in game** — the wiki and DE's tables describe different things |
| `The Perita Rebellion` is a time box, and the model has no clock for it | **tried and reverted** — the obvious fix halves the default case; left as it is on purpose |
| `RUN_OVERHEAD` is two *rewards* on a node where a reward is two zones | small — no effect today, left open on purpose |
| Our four invented "mission types" leak into the ranking | **checked 2026-09-02** — every consequence is already handled and now guarded by a test; what is left is the architecture, not a defect |
| ~~Baro's item-level marker still over-claims, and now there is a number for it~~ | **settled and shipped 2026-09-05** — the marker is a badge, the bucket is his live shelf, and the seven he is not selling are vaulted; `PROJECT.md §7` |
| What the misses are worth, in Ducats | session |
| What the misses are worth in Platinum, from warframe.market | session — the owner's, 2026-08-27; a new source tier, and the percentile needs settling |
| A concentrated farm finishes a relic sooner than a diluted one | session — needs a size chosen by hand |

**Two of this table's rows shipped on 2026-08-27** and their reasoning is in
`PROJECT.md §7`: the unit question — *an objective is one reward draw* — and the
fixed cost of a run, which was gated by it. What is left is no longer gated by
anything.

**The one live defect in this table shipped on 2026-09-01** — *Two relics that pay
the same part are counted as two*, the double-count that put Apollo (Lua) at the
top of a farm list where one of its two relics paid nothing the other did not.
`PROJECT.md §7` has the reasoning, the two claims that entry had wrong, and why
the union fix it named first would have made the ranking worse rather than
better. **Everything left in this table adds something rather than correcting
something**, which is a different kind of choice. That is not the reassuring
sentence: this file has twice claimed nothing was wrong on screen and been wrong
both times, and the entry that just shipped was found by the owner reading the
app rather than by anything written here.

*Seven rotation-bearing mission types* is what remains of the entry that gated the
unit question — tedious rather than hard, and blocking nothing.

**One measurement in this family stopped reproducing** and was **settled
2026-09-05** — reasoning in `PROJECT.md §7`. Short version: the four-round column
has read 43/49 on every re-run since 2026-09-02, across a Resurgence rotation
flip, so the missing row was one event rather than drift. The useful finding was
elsewhere — the table's real omission was not the build stamp but the **state of
the fissure feed**, which changes every figure in it and was recorded as an
observation rather than a precondition.

### Interface

| Entry | Size |
|---|---|
| Digital Extremes 403 the GitHub runner | **watching** — the defect is fixed and verified on CI; the 403 is frequent, so the deployed site's live feeds now lean on WFCD |
| One Cambion Drift tier labels a different letter from the rest of its family | **checked 2026-09-02** — not a misfile; the letter is per tier and the family split is an approximation. Costs nothing today: that tier carries no relic |
| The page tests flake in a full run and pass on their own | watching — a third occurrence 2026-09-04 named `ERR_NO_BUFFER_SPACE`, the first evidence pointing at socket exhaustion rather than timing |
| A backend refresh finds new fissures and the ranking does not move | session — the deliberate half of this is the hard half |
| A vaulted relic on a Prime you *can* farm another way is still hidden | **half shipped 2026-09-02** — the list now says how many it is hiding; the *"I have vaulted relics"* switch is still undecided |
| The rest of the player facts the header could hold | session — the rank itself shipped 2026-08-26 |
| ~~Targeted Aya is worth 100% and still cannot be a reason to go anywhere~~ | **shipped 2026-09-06**, the day it was reported — the guard is conditional on `ayaTargeting` now, and the reported screen went from 0 places to run to 46; `PROJECT.md §7` | done |
| ~~One Baro relic sends the stranded message to the trade-only branch~~ | **fixed 2026-09-06** — the branch asks `resurgence \|\| isBaro` and there are three wordings; `PROJECT.md §7` | done |
| ~~When Baro leaves, the same list claims its relics drop~~ | **fixed 2026-09-08** — `flags.baro` is out of the `stranded` condition; `buyable` already asked the live question. Seven Primes get their crack list back for the twelve days a fortnight he is away; `PROJECT.md §7` | done |
| A priority flag on the farm list | session |
| The deployed site shows no fissures for hours at a time | **decided 2026-09-05 — the page reads a live feed.** The owner is opting out of the dispatch as an architecture, though it measured well. WFCD is CORS-open at `max-age=120` and DE is not open to a browser at all, so the source and the poll rate are both settled. Size: session; the dispatch stays until the feed runs |
| ~~Kavasa Prime Collar's search rows stutter its name~~ | **finished 2026-09-05** — the search rows already used `partLabel`; the *Still needed* rows did not, and now do |
| ~~The server's own 404 page violates the CSP it sends~~ | **fixed 2026-09-04**, recorded below the same day; this row outlived it |
| ~~*Short on Void Traces?* becomes *Capped Void Traces*, and the logic with it~~ | **shipped 2026-09-05** — on means capped, default off, bonus lives on the off side; `PROJECT.md §7` |
| ~~The two Baro badges should filter differently from each other~~ | **shipped 2026-09-05** — the Baro box answers for what he holds now, the rest need *Vaulted* too; `PROJECT.md §7` |
| The forms are too wordy, and *Effort (optional)* changes its rows | **wording done 2026-09-05**, visible prose down 89%. What is left is **decided and unbuilt**: a saved value for an unranked type must stop counting — measured to flip the whole list to per-minute ranking from a row nobody can see. Size: small |
| ~~The *Vaulted* count includes eight Primes it cannot reveal on its own~~ | **withdrawn 2026-09-05 — it never did.** `vaulted` is a fallback bucket, not a flag-driven one, so those eight carry `["baro"]` alone; `PROJECT.md §7` |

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
| Plague Star and Profit-Taker are the same shape, modelled two ways | **Plague Star, and it has a date: 2026-09-09 to 2026-09-23** |
| The Ghoul and Plague Star detection has never seen a live event | **2026-09-09 to 09-23.** The `tag` half is **done, 2026-09-04** — it was coverage rather than code, and it found that DE's path form was untested and the tag branch untested. What is left needs the event |
| Expected openings for everything, not for the worst one — measured, and it costs traces | nothing — *are you trace-limited?* has an answer on screen, and since 2026-09-05 it is the reader's own Mastery Rank cap rather than a flat 500; this is ordinary work |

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
- **Capture the whole entry, not the answer. — the one thing still to do, and
  it is not automatic.** `maximumScore`, `interimSteps` and `rewards[]` are read
  and dropped; nothing keeps them. Run both of these while the event is live and
  paste the output into `PROJECT.md`:

  ```bash
  curl -s https://api.warframe.com/cdn/worldState.php | python -c "import json,sys;d=json.load(sys.stdin);print(json.dumps([g for g in d.get('Goals',[]) if 'plague' in json.dumps(g).lower()],indent=2))"
  ```
  ```bash
  curl -s https://api.warframestat.us/pc/events | python -c "import json,sys;print(json.dumps([e for e in json.load(sys.stdin) if 'plague' in json.dumps(e).lower()],indent=2))"
  ```

  Both, not one: DE's `Goals` is the source `from_chain` asks first and its
  `Desc` is an internal path, while WFCD's is prose — the two shapes are the
  thing worth having side by side, and the first is the one no test has ever
  seen for this event.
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

Each row above is a heading in [`TODO.md`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/TODO.md), where the reasoning, the measurements and the arguments against live. This page carries the index only.

