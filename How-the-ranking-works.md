# How the ranking works

> **This page is generated.** It is assembled from [`PROJECT.md`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/PROJECT.md) in the repository by [`tools/wiki.py`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/tools/wiki.py) and rewritten on every full build.
>
> **Edits made here are overwritten.** Change the source file and open a
> pull request instead — that way one fact has one home.

## Two lists, two questions, never one score

**Split on 2026-08-14.** Collecting relics and cracking them are different
activities with different bottlenecks, and a single number covering both answered
neither — which is why *"about N runs to finish"* could never be given an honest
label. The owner's own pattern makes it concrete: relics get stacked on weekdays
when there is no time, and cracked in bulk at the weekend.

| | Ranks on | Knows nothing about |
|---|---|---|
| **Where to go** | wanted relics per reward | what a relic turns into once opened |
| **How to crack them** | openings to finish the relic | where the relic came from |

Each heading says which quantity it ranks on, because two lists side by side with
one unexplained big number each is the confusion the split was meant to end.

**Where to go** now leads with a **count**, not a percentage. The percentage is
still on the row, one line down, because the two disagree often enough to be
worth both: Mithra is worth 63.85% a run while dropping 0.83 wanted relics;
Taranis drops 1.47 and is worth 51.25%. More relics, less progress, because what
Taranis hands you is the easy part. Which of those you want depends on whether
you are short of relics or short of the right ones — and that is precisely the
question one score could not answer.

Two consequences worth knowing:

- **Aya counts as one relic here.** It is not a relic, but it is the only thing
  in the game that becomes exactly one relic of your choosing, so for "how fast
  does the stack fill" it fills it. Forma does not: it is a reward *inside* a
  relic, not a relic.
- **The cache penalty moved to the ranked figure**, not to the count. `perRun`
  stays the raw number DE's chances imply; the headline is adjusted and the row
  says `halved`. A judgement may move the ranking, never the fact.

**Which of the two you are ranked on is now a control**, added 2026-08-24. Both
count wanted relics and differ only in what they divide by — per reward (or per
minute once effort weights are given) against per run, cost ignored. They disagree
whenever a long run is worth going on with, and the reordering is not subtle: on a
four-Prime list, Stribog and Tiwaz top the per-objective list at 0.63 and leave the
top five entirely per run, while Ani goes from fourth to first at 2.25.

Three rules the toggle has to keep, all of them `STYLE.md §5`. The number it ranks
on becomes the **big** one and the other drops to the faint line beneath — a sort
that changed the order without moving the numbers would leave every row claiming an
order it is not in. The **heading follows**, which also fixed a older lapse: it read
*ranked on relics per reward* even after minutes were given and the rows had
switched to per minute. And the `+N more` tooltip follows too — it had been
rendering the ranked count through the percentage formatter since the split, so the
hidden rows showed `38%` where the visible ones showed `0.38`.

**The control sits on the heading's own line**, right-aligned, not in the sidebar
where it started. Everything in that sidebar is something the model needs to be
told — how far you run, whether you have a squad, what an objective costs you —
while this one only reorders the list in front of you, and a control belongs within
sight of what it changes. Its options carry the unit rather than a label of their
own (*per reward* becomes *per minute* with the heading), because on that line
there is no room for a label and no need for one.

**What is deliberately not offered is a sort on value.** `score` is on the row and
in the hover, and ranking the left list by it would answer the right list's
question — which is the thing this whole section exists to prevent. A unit is a
change of scale; value is a change of subject.

**How to crack them** used to sort on hit rate, which answered neither question:
a relic you are one common away from finishing sat above one holding a rare you
are blocked on, because the common is likelier. Openings put the blocked one
first. The live data makes the difference visible — Meso V15 pays out **37% per
opening** and still needs **5.9 openings** to finish, while three relics at 20%
per opening finish in 5.0, because what is left in V15 is scarcer than what is
left in them.

Infinite openings sort **last**, not first: a relic whose wanted reward cannot
drop at any refinement is not urgent, it is impossible.

## A bounty's rotation is a wall clock, not a depth

Every other rotation-bearing mission advances A → A → B → C as you play. A bounty
does not advance at all. **One letter is live for everyone at once**, it changes when
the bounty board refreshes — every 150 minutes, a full day/night cycle of the
landscape — and it walks A → B → C → A. A run therefore pays the stages of *one*
letter, and the only way to reach another is to wait. DE's table says as much if you
read the nesting: the rotation is the outer heading and every stage sits inside it.

The planner used to cost a bounty as four rounds of Defense, which both invented
rewards you cannot collect in that run and hid the wait. What it misprices, in the
data as it stands, is Aya (the final stage of every standard Cetus, Orb Vallis and
Cambion Drift bounty, listed under all three letters) and the Isolation Vault relics
(six tiers, ten relics each, again split A/B/C). Relics otherwise barely touch
bounties — outside the vaults only the Ghoul tiers and Plague Star drop them, and all
three publish rotation A alone.

**The phase is derived, not observed.** The 150-minute period is documented; the
phase is not, and a countdown labelled with the wrong letter is worse than none — it
sends you to a bounty for loot that is not in the current pool. So the build matches
the reward pool of every bounty the worldstate says is on offer against what DE's
table says each letter pays. Exactly one rotation containing everything on offer
names the letter; anything ambiguous abstains. It re-anchors on every refresh rather
than trusting a constant to survive DE's updates, and the page walks the sequence
forward from there in UTC, so it stays right between builds and works offline.

**There are two clocks.** Read at 2026-08-11T21:00Z the standard bounties of Cetus,
Fortuna *and* the Cambion Drift were all on C while all three Isolation Vault
chambers were on B — offset by one step, same period, same changeover instant. The
wiki claims a single letter everywhere; our own reading says otherwise, so the two
families are derived separately and neither is inferred from the other.

The model was then checked across a real changeover rather than assumed. Two builds
either side of 2026-08-11T21:55:23Z:

| | before | after | window moved by |
|---|---|---|---|
| standard | C (16/16) | A (16/16) | 150 min exactly |
| vault | B (6/6) | C (6/6) | 150 min exactly |

Both families advanced exactly one step, in lockstep and unanimously, and the new
window ended 150 minutes after the old one. That is the sequence, the period and the
offset all confirmed against live data instead of the wiki — and it is precisely what
the page's own extrapolation would have predicted from the earlier anchor.

Two smaller consequences worth knowing:

- **Only a bounty publishing all three letters votes.** A couple of tiers publish
  two (Level 30–40 Cambion Drift is one), where a single match says nothing about
  which letter is up. Those are scored at the average of what they do publish.
- **The bounty window is deliberately kept out of `upstream_signature`.** It changes
  every 150 minutes, so including it would make `--if-changed` rebuild on every run.
  It does not need to: the page extrapolates the letter from the last anchor.

## Nodes that are the same bet are one row

**Digital Extremes do not write a relic table per node.** They write one per
tier and rotation shape and hang it on every node that fits — so eight low-level
Lith Defense nodes are a single choice listed eight times, and a list that shows
the best eight places could spend all eight rows on it.

Nodes fold together when **the relic table and the mission type both match**.
Both halves matter:

- The table is taken from what the planner *scored* — relic, chance and rotation
  — not from the raw drop rows. Two nodes are the same bet when what you would
  get for going there is the same, which is a statement about this plan.
- Identical tables across **different** modes are common (Survival and Excavation
  share several). Those are the same reward from a different activity, which is
  a choice worth keeping rather than a duplicate worth hiding. Thirteen of the
  thirty-six duplicate groups in the data span modes, and none of them folds.

**The surviving row is the node you would rather run**, not whichever sorted
first: `pickNode` uses the ranking's own tie-breaks in the same order — Aya, then
lowest enemy level, then name so it never wobbles. And it *becomes* the row
rather than being named beside it, so the level, planet and demand badges shown
are that node's too. Naming one node and showing another's level was the obvious
way to build this and would have been quietly wrong.

The count of what was folded is on the row (`+8 same`) with the full list on
hover, and the summary keeps both numbers: *233 places to run · 114 genuinely
different*. Nothing is hidden — a fold is not a filter.

Both pages do it, through the same two functions — `ROT.signature` and
`ROT.pickNode` — so they cannot disagree about what counts as a duplicate.

A live fissure goes ahead of every other tie-break. The members of a group are the
same bet by construction, so naming the one you can also crack a relic at cannot
cost anything — and naming any other would be recommending the identical node minus
a free relic.

**That held for the table and not for the fissure until 2026-08-24.** `pickNode`
takes the fissure test as an argument and only the planner passed it, so with a
fissure live at a member that was not the lowest-level one the planner named that
node and the collection view named another — and since the picked node *becomes*
the row, its level, planet and demand badges differed too. Both pages pass the
predicate now.

One difference between them survives and is deliberate: the collection view counts
**Void Storms** and the planner counts them only when *Include Railjack* is on
(**Superseded 2026-09-24**: the planner always counts them now. See *Three
planner switches retired, and cache hunting is the one left*).
That is not the two pages disagreeing about a group — this view never hides
Railjack, since some live relics drop nowhere else, so a Railjack node the planner
has excluded is not in its group to be named at all.

## The fissure marks the ranking; it is never a list of its own

**Built as a list on 2026-08-14, and moved the same day.** The first version was a
strip above the crack list: every open fissure for the tiers you hold, by node and
time remaining. The owner's objection killed it in one line — *the game already shows
you that*. It does, in the navigation console, more accurately and without a build
step. Reprinting it was the app being a worse copy of something the player already
has open.

What the game cannot show is the **intersection**. It knows every fissure; it knows
nothing about your farm list. The planner knows which places are worth running for
what you still need, so the useful sentence is not "here are the fissures" but
*"the place ranked third is a fissure for the next 40 minutes"* — go there and one
run earns the relic and cracks one. On a typical evening 18 of the ~25 live fissure
nodes are also relic sources, so this lands on real rows rather than being a
theoretical overlap.

**Shown, never scored.** A fissure lasts an hour or two; the ranking is built from
drop tables that move a few times a year. Letting it into the score would reshuffle
the list hourly for a reason that has already expired by the time it is read, and a
ranking that changes under you is one you stop trusting. It is a badge on a row the
ranking chose for its own reasons — with one exception, above, where the choice was
already a coin toss.

The badges are painted into slots and repainted on a one-minute timer rather than
rendered with the row, so a page left open stops claiming a closed fissure without
re-sorting the list under the reader. Every entry carries its own expiry, so the
error is only ever omission: it can fail to mark a node that is still a fissure, and
it cannot send anyone to one that closed at lunchtime.

**An interval is not a clock, though, and that gap was closed on 2026-08-24.** A
background tab has its timers throttled to about once a minute or worse, and the
bounty tick deliberately does nothing at all while `document.hidden` — so a tab left
open for an hour came back showing a countdown frozen where it was left and, worse,
a ranking built for a rotation letter that had turned over while nobody was looking.
Everything that reads the clock now runs once on `visibilitychange`, which is what
makes skipping the work while hidden safe rather than merely cheap: hidden work is
only safe to skip when something covers the gap it leaves.

**The list itself is re-read, and that was the other half.** The one-minute repaint
could only ever *lose* badges: it re-reads a list fixed at page load, so it retires
fissures as they close and never hears about one that opened since. `build_data.py`
now also writes **`data/fissures.json`** — the same list on its own, four kilobytes
beside a 1.9 MB payload — and `shared.js` re-reads it every ten minutes, on load, and
on `visibilitychange`. **Since 2026-09-08 that poll is the fallback rather than the
mechanism**, and it stands down while the live feed is answering; the entry below has
the precedence rule. The array is spliced in place because both pages took a
reference to it at load; `shared.js` normalises it to an array first, so a build old
enough to have no fissure list cannot leave a page holding a private empty one.

**Same origin, and that was the whole design — until it was not enough.** The
file is still written, still served and still read, and it fails silently on
`file://`, in the bundled single file, and on any server that does not carry it,
which is the same safe direction the list already fails in: it can go out of
date, it cannot invent a fissure. What changed on **2026-09-08** is that it
stopped being the *only* source, because re-reading a stale file more often
cannot make it younger. See *The page reads its own fissure feed* below.

**"Badges only, deliberately" until 2026-09-01, and this sentence outlived it by
a week.** It said the fold must not re-run on a refresh, because renaming rows
under a reader for a reason that expires within the hour was the same call as
never letting a fissure into the score. That was reversed: `tick` in `plan.js`
calls `render()` whenever `ROT.clockStamp` moves, so a refresh that finds a
fissure re-ranks, and a page test asserts the ranked figures move rather than
only the badge. What survived of the original worry is narrower and is still
enforced — the re-rank is **held while the reader is typing in a form**
(`typingInForm`), which is the case the objection was really about.

Recorded because of *how* it was found rather than that it was wrong. On
2026-09-08 three separate notes said this feature did not exist while the code
had shipped it a week earlier, and this is the fourth. **The backlog and the
source agreed with each other and both were wrong**, which is the one
configuration no check catches — a note written from the code is not
corroboration of the code. Check the code.

## Effort is the player's to give, and blank until they do

Ranking per run flatters anything long. Against one player's own timings, ranking per
minute moved Capture and Exterminate nodes up **over a hundred places** and dropped
Spy by a factor of ten — far too large to leave unmodelled, and far too personal to
ship a default for. A strong player trivialises a Capture while a Spy vault still
costs its fixed hacking time, so even the *ratios* between the numbers belong to
whoever is playing.

So the planner asks, under *Effort — optional* in the sidebar, and needs no answer:
**with no minutes set anywhere, every run is costed by its objective count.**

That default changed on 2026-08-14. It used to be per *run*, which is not a unit at
all — a run is whatever you decide to make it, and the option directly above lets you
decide differently. Against one player's own timings, costing per run is out by up to
**9.6×** across mission types; costing per reward is out by **2.4×**, because a
round, a vault and a bounty stage all take somewhere around 2.5 to 6 minutes. Four
times closer to the truth, for free, and nobody has to agree with a number we shipped
— an objective count is a fact about the mission, not an estimate of anybody's play.

The effect is large and is the whole point. On a two-Prime list the old top rows were
Mithra and Mot at 63.85% a run; the new ones are Stribog (Sabotage) and Tiwaz (Mobile
Defense) at 16.1% an objective, with Mithra third at 15.96% — because Mithra's 63.85%
took four rounds and Stribog's 16.1% took one mission. Capture and Exterminate nodes
rise for the same reason.

Three decisions inside it are worth keeping:

- **The unit is one reward draw, never one run.** A Defense round, a Spy vault, a
  bounty stage. How far you take an endless mission is your own choice — a question
  whose unit moves cannot be answered once. It was called *per objective* until
  2026-08-27, while the word meant two things at once; the entry below renamed it.
  Bounties are not on the round cycle at all and are costed at the stage count DE
  publish per tier — 3, 4 or 5 — with four surviving only as the fallback for a
  tier they did not. This bullet used to add that Spy and Caches
  need no special case, "their rotation *is* the count of vaults opened or caches
  found". That is true of the unit and false of the count, measured on 2026-08-25,
  and both are settled now — `FIXED_LENGTH` states each one's objectives and
  letters.
- **How many objectives buy one reward was tried as a second fact, and the answer
  turned out to be "always one".** Added 2026-08-25 as the fix for the worst
  mis-costing found that day, and **reversed by the owner on 2026-08-27** — *An
  objective is the thing that pays a reward, and nothing else*, below, is the
  decision that governs, and `PER_REWARD` ships empty. Kept because the wiki
  reading inside it is real, would otherwise be re-derived, and is what the sweep
  that overturned it was built on.
  `rounds` counts *rewards* — `scorePlan` takes exactly one per iteration — and
  for almost every mission that is also the objective count, because a Defense round
  pays a reward and a Spy vault pays a reward. Onslaught does not.
  `wiki.warframe.com/w/Sanctuary_Onslaught` states it outright: "Rewards are given
  per two successful zones in an AABC rotation in both Sanctuary Onslaught and Elite
  Sanctuary Onslaught", mapping zones 2 and 10 to rotation A, 4 and 12 to A, 6 and
  14 to B, 8 and 16 to C.

  The *letters* were already right, and that is what made this a divisor rather than
  a rewrite: rewards 1–6 come out `A,A,B,C,A,A`, which is exactly what zones 2, 4,
  6, 8, 10 and 12 pay — checked against the wiki's own mapping, not assumed. What
  was wrong was the price. That same reward count was republished by `objectivesOf`
  as the objective count, so a twelve-zone run was costed at six and **both
  Onslaught nodes ranked at exactly twice their true rate** — Elite at 0.6835 where
  it should be 0.3418, ordinary at 0.5344 where it should be 0.2672. Between them
  those two nodes carry 29 of the 34 live relics, so it was not a corner of the list.

  It lived in `PER_REWARD` in `rotation.js`, which now ships as `{}`;
  `OBJECTIVE_UNIT`, the table it sat beside, has since gone entirely. Measured on
  the shipped build 2026-09-16: an Onslaught run costs **6 rounds**, and the
  effort box asks for *min / round*. Both pages read the shared `objectivesOf`
  for that phrasing, which is the part of this that survived and is worth
  keeping — it is why the two cannot print different costs for one run.

  **The uncomfortable part is the part that outlasted the decision.** DE's table
  publishes three rotation headings per node and nothing else; the word *zone*
  does not appear anywhere in the whole 4.4 MB of it, so **the source the pipeline
  parses cannot express cadence at all**. Nothing machine-readable publishes the
  figure either. That is why the cadence had to be a hand-written constant in the
  same class as the Disruption conduit table — and it is still true, so anything
  that wants a per-objective cadence in future faces the same wall. What the
  owner's ruling settled is that the model does not need one: the unit is the
  reward draw, and work is measured in minutes.
- **A blank type is costed at the average of the ones you filled in**, not at zero,
  which would sort it straight to the top of a list it was never measured against.
  The borrowed number is drawn in `--odd` amber on the row so it is a guess you can
  see rather than one you cannot.
- **The big number follows the ranking.** The headline reads *per reward* by
  default and *per minute* the moment any minutes are given, because the largest
  number in a row must always be the one the list is sorted by (`STYLE.md §5`).
  The faint line beneath keeps the per-run figure and what it was divided by, so
  nothing is lost by the change of basis.

Only mission types the current plan actually ranks get a box — 27 of the 31 in the
data, for a two-Prime list — and they stay in alphabetical order rather than moving
to match the ranking they alter.

## One deliberate thumb on the scale, and only one

A Railjack `Caches` run is three hidden caches inside a boarded base, and it is the
worst relics-per-run in the list. Nobody runs Railjack for them — you run a Skirmish
and open what you pass. So they are **halved**: one named constant, `CACHE_PENALTY`
in `rotation.js`, applied by the planner and nowhere else.

This is a judgement, not a measurement, and it is the **only one of its kind in the
model** — everything else is arithmetic on DE's published numbers. It is one
constant in one place precisely so it can be argued with, and the row says `halved`
in amber with the reasoning on hover, because a score moved by an opinion that does
not admit to it is the thing this project keeps refusing to do.

**The relic count on the same row is untouched.** What a run hands you is a fact;
the penalty is only what we think it is worth going for, and a fact bent to suit an
opinion would be a lie. A Veil Proxima cache reads `3.65% per run` beside `0.32
relics · 28.93% of runs`, and the second pair is what DE's numbers say.

All 38 live `Caches` nodes are Railjack today, so the mode alone would identify
them; the Railjack test is kept anyway, because a `Caches` mode somewhere else
would not have earned this.
