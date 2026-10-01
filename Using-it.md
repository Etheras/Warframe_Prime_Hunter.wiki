# Using it

> **This page is generated.** It is assembled from [`README.md`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/README.md) in the repository by [`tools/wiki.py`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/tools/wiki.py) and rewritten on every full build.
>
> **Edits made here are overwritten.** Change the source file and open a
> pull request instead — that way one fact has one home.

## The collection

### Finding things

- **Search box** at the top — type a Prime, a part, or a relic name. Press `/` to jump to it.
- **Category** in the sidebar — Warframe, Primary, Secondary, Melee, and so on.
- **Sort** in the sidebar — a **Categories** switch (*Grouped* or *One list*)
  and three orders. The page remembers both:

| | Order |
|---|---|
| **Release date** | Newest Prime first, so what has come out lately is at the top — including one released so recently it has no date yet |
| **Parts remaining** | Fewest parts still to find first — what you are closest to finishing |
| **Name (A–Z)** | Alphabetical, the same order as the mastery list on your in-game profile |

  On *Grouped*, each of those runs inside Warframe, Primary, Secondary and so
  on, with a progress count on every heading. On *One list*, the whole
  catalogue is sorted together. *Grouped*, on release date, is the default.

  To look one Prime up, use the search box rather than the sort — it matches
  parts and relic names too.

- **Availability** in the sidebar — six groups you can switch on and off:

| | Meaning |
|---|---|
| **Farmable now** | Its relics are dropping in missions today |
| **Prime Resurgence (R)** | Buyable from Varzia right now, with Aya |
| **Baro Ki'Teer (B)** | Sold by the Void Trader when he visits |
| **Other sources** | Not from relics at all — a quest, an event, a special vendor. Open one and it tells you exactly where |
| **Vaulted (V)** | None of its relics drops anywhere, by DE's own drop tables — not obtainable except by trading with other players |
| **Founder exclusive** | Excalibur, Lato and Skana Prime. Never coming back — kept at the bottom for that reason |

Every one of these is a switch that reads *Shown* or *Hidden*. Want to see only
what you can actually get today? Switch **Vaulted** and **Founder exclusive** to
*Hidden*.

### Marking what you own

Click the small square in the top-right corner of any card to mark the whole
thing. It turns green.

**Or tick off parts one at a time.** Open any Prime and each part has its own
button on the left. Click it to say you've got that part; the card then shows
your progress (`2/4`). A few parts need two copies — those cycle `0/2 → 1/2 →
2/2` as you click. Tick the last one and the item marks itself collected.

The useful bit: **the farm advice follows what you still need**. With nothing
ticked, Caliban Prime points at Terrorem for 5 of his 7 relics. Tick off the
Blueprint and Chassis and it re-ranks to Zabala, covering the 2 relics that
actually hold the parts you're missing.

The bar above the grid, beside the result count, shows your overall progress, and
each category heading shows its own count.

**To hide everything you already own:** switch **Collected** to *Hidden* in the
sidebar. (Hiding **Not collected** does the opposite — handy for reviewing your
collection.)

Three buttons apply to **everything currently on screen**, so you can filter to a
category first and act on the lot in one go:

| Button | What it does |
|---|---|
| **Mark shown as collected** | Claims every Prime shown, and fills in all their parts |
| **Mark shown as wanted** | Puts every Prime shown on the farm list, so the planner starts ranking places to get them |
| **Unmark shown** | The undo for both — clears the claim, the parts, and the farm list |

### Finding where to farm something

Click any card. A panel slides in from the right with:

1. **How to get it right now** — farmable, at Varzia, vaulted, or Founder-only.
2. **Best places to farm its relics** — mission nodes ranked by what one round
   there is worth towards a part you still need. That percentage on the
   right is the number to compare; the mission type is in brackets after the node
   name, and hovering "4 of 7 relics" lists which relics you'd be after there.
   Ties break towards lower-level nodes.
3. **Parts and the relics that drop them** — every part, which relics contain it,
   and whether to refine. Each part is shaded by how rare it is — bronze, silver
   or gold — and each row beneath it by how rare that part is inside that relic;
   hover the rarity for the odds at every refinement and what they cost in Void
   Traces. A part shaded across two colours is rarer in some relics than in
   others. **Collected parts** and **Vaulted relics** are hidden by default to
   keep the list short; switch either to *Shown* to see them.

Vaulted Primes show their relics too, greyed out — useful when you're looking to
trade for a specific one.

### "Vaulting soon"

Some farmable Primes carry an orange **VAULTING SOON** badge. Warframe vaults on a
strict cadence: every Prime Access release vaults the Prime from *seven releases
earlier*, on the same day — that has held for all 41 Warframes vaulted so far. The
badge marks the two oldest still-farmable releases, weapons included, because they
are next in line. If you want them, get them now.

---

## The planner

**Click the crosshair in a card's top-left corner** to say "I'm farming for this".
The **Planner →** button in the collection's top bar counts what you've queued.

The planner answers the other half of the question: given everything you're
chasing, which mission is worth running right now. Your list sits top-left,
showing only the parts still missing — **click a part name
there the moment it drops** and it's banked, the list shrinks, and the plan
re-ranks. Parts needing two copies take two clicks.

**It is two lists, not one**, and each says at the top what it ranks on.
Collecting relics and cracking them are different jobs with different
bottlenecks, and a single number covering both answered neither:

- **Where to go** ranks on **how many relics you want a run hands over**, per
  reward. That is the big number on each row.
- **How to crack them** ranks on **how many openings it takes to finish** a
  relic, per part cleared — so a relic you are blocked on a rare for comes above
  one you are a common away from, which is the right way round when you are
  cracking a stack.

Neither list knows anything about the other's question, which is the point.

**How to crack them narrows.** Above it sit a tier strip — `All · Lith · Meso ·
Neo · Axi`, each with its count — and a *Shown / Hidden* switch for each kind of errand on the
list: **Varzia**, for the relics she sells for Aya, **Baro**, for the relics
Baro Ki'Teer is selling for Ducats *while he is actually on a relay*, and
**Trade**, for relics belonging to Primes with no way in at all. A tier with
nothing in it gets no tab, and an errand you do not have gets no switch — so
**Baro's switch is there for the two days a fortnight he is, and gone the rest of
the time**, along with the *from Baro* label on his relic. Nothing records that
he had it; the moment he leaves, that relic reads as a trade again, and a tab
left open across his departure is right without a reload. Every count answers to the other
controls, so hiding **Trade** lowers the tier counts too and each tab always
claims exactly what pressing it shows. They only narrow what is on screen — the
surviving rows keep the order and the figures they already had — and nothing is
remembered between visits, because this is a question about the evening rather
than about what you collect. With every Prime on the farm list that is 757 rows;
hiding **Trade** leaves 40, and a tier tab leaves about ten.

Two relics at one place can pay only the same parts of your list, and then the
weaker one is not really a second chance at anything — it clears a part the
other one already clears. Those relics are counted at **a quarter**, and the row
says **overlap** and names which relic and what covers it. Not zero: one reward
draw is one relic, so it is still the copy you get on the draws the better one
misses. What it is not is more progress.

Under each node there is also a **percentage**: what one whole run there is worth
towards your list once the relics are opened. It is one line down rather than
gone, because the two genuinely disagree — a node can hand over more relics and be
worth less, when what it hands over is the easy part. The ranking follows the
count; the percentage is there so you can see when it dissents.

Because the percentage scores the whole run, a longer run can beat a faster one on
volume alone — four rounds of a Disruption collect four rewards against a bounty's
one. Hover the rotations on any row for the per-round rate if you want to compare
speed rather than total.

**Rotation counts, and it counts for a lot.** The percentage the game publishes
assumes that rotation has already come up, so it flatters the late ones. Rewards
cycle A → A → B → C, one per round.

How much that matters depends on how far you take a run, so **How far you run** in
the sidebar lets you say. Crucially, a run collects *everything it passes through* —
if you stay to round 4 you have taken the A rewards **and** the B **and** the C, so
all of them count towards that node:

| How far you run | What you collect | Rounds |
|---|---|---|
| **Reset as soon as it drops** | everything up to the last rotation you want something from | 2, 3 or 4, per node |
| **Run straight through** | A×2 + B + C | 4 |
| **AABCAA, then reset** | A×4 + B + C | 6 |
| **Stay for the fissure bonus** | A×3 + B + C, **plus a free relic** | 5 |

The last one is there for something outside the drop tables: staying five
rotations in an endless **Void Fissure** earns you a free Exceptional relic of
that fissure's tier. None of the other settings goes deep enough to collect one.
It is valued as what it is — a *random* relic of the tier, so most of the time
it is worth nothing to your list — and it is added to every endless node equally,
which means it never reorders them against each other. What it changes is whether
staying beats a short mission. Railjack is left out: its fissures are Void
Storms, which have no rotations to stay for.

On **Reset**, if you want a part from rotation A *and* one from rotation C, it costs
the run at 4 rounds — because leaving after round 2 would never get you the C part,
no matter how good the rate looked. Want nothing past A? It costs 2. Hover the
rotations on any row to see what that run collects and what each part of it is
worth — including rotations that pay you nothing.

Missions with no rotation pay once per run and score the same either way, which
means they climb the list on the two "keep playing" settings. The setting is shared
with the collection page, so the two never disagree about where to go.

That refinement advice follows **whatever you're most stuck on**, not whatever is
most likely. If a relic holds a common part you need *and* a rare one, it says
Radiant — because the rare is what's actually holding you up, and pushing it from
2% to 10% matters far more than the common slipping from 25% to 17%. Hover the
percentage to see how many openings it expects.

It also handles Forma: put in how many you have and how many you want, and a
shortfall raises the value of relics you were already going to run. It will never
add a relic just for Forma — you pick that up from the rolls that miss anyway.

**Event nodes appear only while their event runs.** They sit in Digital Extremes'
drop table permanently, but the node only exists on your star chart while that
event is running, and the table never says which event it is. So the site asks
which events are live and which nodes they use, and ranks an event node exactly
while one of them names it. There is no switch for it.

### How long a run costs you — *Effort*

A run is not a unit of anything: how far you take an endless mission is your own
choice, and the setting above changes it. So everything is costed **per reward**
instead — one reward draw, which is a Defense round, a Spy vault or a bounty
stage depending on where you are, and takes 2.5 to 6 minutes almost everywhere.
It is a fact about the mission rather than a guess about your play. That is the
default and it asks you for nothing.

If you would rather rank on real time, open **Effort — optional** in the sidebar
and put minutes against any mission type. One is enough; the whole list re-sorts,
and the big number on each row changes from *per reward* to *per minute* to say
so. Types you leave blank are costed at the average of the ones you filled in and
are drawn in amber on the row, so a borrowed number never looks like one of yours.

Underneath those, two more: **getting in** and **getting out** — the part of a run
that costs the same however far you take it, charged once rather than per round.
Because it is fixed, it falls almost entirely on short missions: about 35 seconds
a run makes a Capture cost 39% more and its rate drop 28%, against 2% for a
six-round Survival. Both are kept separate because they are two different waits,
and both wait until some mission type above them has minutes of its own — seconds
cannot be charged against a reward count.

Why it is worth filling in: against one player's own timings, ranking per minute
moved Capture and Exterminate nodes up over a hundred places and dropped Spy by a
factor of ten. That is far too big to ignore and far too personal to ship a default
for — a strong player trivialises a Capture while a Spy vault still costs its fixed
hacking time.

### Aya

Some missions drop **Aya**, and one Aya buys one relic *of your choosing* from Varzia
— who stocks whatever Prime Resurgence is currently offering. That makes an Aya drop
worth more than a random relic, because you choose which one you get.

The planner always counts it, valuing it at the best relic it could actually buy
for your list. Nodes that drop it say `aya` at the end of their
detail line — hover for the rate. Two things worth knowing:

- It **only raises the value of a node you were already going to run.** It will never
  put an Aya-only bounty ahead of somewhere carrying a part you need.
- It is worth **the best relic Varzia is selling this rotation** that is on your list.
  If nothing you still want is in the current rotation, Aya scores nothing — you would
  bank it, but the planner cannot tell you when your Prime will come round.
- If everything you still want is farmable, Aya is worth nothing either: you can
  simply go and get those.
- **If no Resurgence rotation is running at all**, it falls back to the best vaulted
  item on your list. You should never see this: Aya is Resurgence's currency and does
  not drop while no rotation is on, so it is a safety net for a stale dataset rather
  than a situation you will meet in game.

### What a spare is worth — Ducats and Platinum

Each part shows two figures, because there are two answers and they disagree
constantly:

- **`65d`** — what **Baro Ki'Teer** pays for a spare. A fixed game value published
  per component by Digital Extremes, so it is exact rather than an estimate.
- **`25.28p`** — what **another player** pays, from
  [warframe.market](https://warframe.market)'s own weighted average of recent
  trades. Hover it for the median and how many trades that average is over —
  an average across four trades and one across eight hundred are not the same
  claim, and you are the one deciding whether to believe it.

Both are Platinum you can earn by trading, and Ducats you earn by playing. Nothing
here reads anything you would buy with real money — no Prime Access, no Prime Vault
packs, no Regal Aya.

**They are information, with one narrow exception.** No ranking, no scoring, no
suggestion to sell anything, and nothing to do with how Aya is valued — Aya is
measured by the relics it buys, never by ducats.

The exception: when two places in the farm list score **exactly** the same, the
one whose relics are worth more is listed first — Ducats deciding, and the market
price separating what Ducats cannot. It can only ever reorder places the ranking
has already called equal; it can never move one above another. If warframe.market
cannot be reached, the badge is simply absent and the list falls back to the
tie-break it always used.

A Platinum figure may be missing for a very new Prime that warframe.market has not
listed yet. That is release lag on their side, and it corrects itself.

### The rest of the sidebar

Under **Assumptions**, four switches. Each one says what it is set to, in a word,
inside the switch itself:

- **Squad** — *Solo* or *Premade*. A premade squad cracking the same relic sees
  four rewards and keeps the best, so every chance shown improves. Leave it on
  *Solo* for solo or public runs. It does one thing beyond the display: it
  unlocks Disruption's rotation A, which is only reachable by a squad
  deliberately letting conduits fall to a schedule.
- **Caches** — *Ignore* by default, or *Count*. Missions paid by finding
  caches rather than by finishing; today that is Railjack's. A relic that drops
  nowhere else is listed anyway, marked *only route*. Railjack itself, Aya and
  running events are always counted, so they have no switch.
- **Steel Path fissures** — *Ignore* by default, or *Count*. A Steel Path
  fissure is on the second star chart, so running the ordinary node does not
  earn it.
- **Void Traces** — *Room* by default, or *Capped*. With room to spare, a node
  that hands a relic over already Radiant scores higher; at the cap that saving
  is not real, so the bonus comes off.

And **Effort — optional**, covered above.

The same **Squad** switch appears on the collection page under **Advanced
options**, and it is the same setting — change either and both pages follow.

### Materials

On the **collection** page, under *Advanced options*: a plain checklist of what
you have versus what you need — Forma, Orokin Cell, and anything else you add.
Normally you can only edit the *have* number, since that is what changes as you
play; press **edit** to rename rows, change targets, or add and remove them.

Mostly it is for your own reference, with one exception: **the Forma row is the
same number the planner's Forma field reads and writes**, so a Forma shortfall
entered in either place raises the value of relics you were already going to run.
Nothing else on the list touches the farm advice.

---

## Backing up your progress

Your ticks are stored in your browser, and both pages read the same store. Click
**Backup** at the top right, then:

- **Download backup** saves everything to a dated `.json` file. Keep it somewhere safe.
- **Restore from file** reads one back.

There is also a text box with the same content, if you would rather copy and paste it
somewhere yourself.

The backup covers everything: whole-item ticks, per-part progress, and your
materials list. Old backups from an earlier version still import — they're treated
as "I own all of these" and expanded into parts.

Worth doing before clearing your browser data.

---
