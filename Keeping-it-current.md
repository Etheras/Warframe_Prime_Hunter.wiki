# Keeping it current

> **This page is generated.** It is assembled from [`README.md`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/README.md) in the repository by [`tools/wiki.py`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/tools/wiki.py) and rewritten on every full build.
>
> **Edits made here are overwritten.** Change the source file and open a
> pull request instead — that way one fact has one home.

## Keeping it up to date

The data comes from Digital Extremes' official drop tables and item lists, so it
needs a refresh when the game changes — a new Prime, an unvaulting, or a new Prime
Resurgence rotation (those change every 28 days).

### Fissures look after themselves

**One thing does not wait for a rebuild.** Void Fissures live an hour or two, and
a page that only knew what its last build knew was routinely showing a list where
every fissure had already closed — on one measured afternoon it offered nowhere
to crack a relic while twenty-eight places were running.

So the page asks for the live list itself, **every two minutes for as long as the
tab is open**, from [WFCD's public API](https://api.warframestat.us). Nothing to
configure and nothing to schedule: it works the same on the published site, on a
local copy, and in the single-file download.

Two things worth knowing:

- **That is a request to somebody else's server.** It tells WFCD your address and
  that you are using this tool. It never tells them what you own — your
  collection stays in your browser and is not sent anywhere, ever. The site
  footer says the same thing on every page.
- **Two minutes is their number, not ours.** WFCD's own response says
  `Cache-Control: max-age=120`, and asking faster than a server says its data
  changes is just taking bandwidth from a free, volunteer-run service.

If that request fails — no network, an extension blocking it, WFCD down — the
page falls back to the fissure list its own build wrote, which is what it always
used to do. You lose freshness, not the feature.

### By hand

On Windows, double-click `refresh-data.cmd`. On any platform:

```bash
python tools/build_data.py --if-changed
```

Then reload the page in your browser. `--if-changed` rewrites the data files only
when something actually differs, so it is cheap to run often.

### Automatically — Windows

Right-click `tools\schedule.ps1` → **Run with PowerShell**, or run this in a terminal:

```bash
powershell -ExecutionPolicy Bypass -File tools\schedule.ps1
```

That sets up a Windows scheduled task that checks **every 150 minutes**, and it
runs with **no window** — it is hosted by `conhost --headless`, so nothing
appears or takes focus while you are working. When
nothing has changed it sends two small requests — each one asking only for what it
does not already have, so the usual answer is "nothing new" and no data at all —
then rebuilds from what is on disk in about a second and a half. A full download
only happens when Digital Extremes actually publish something.

**Why 150 minutes, and not a round number.** It is the bounty rotation itself.
All three bounty boards — Cetus, Orb Vallis and Deimos — share one clock and turn
over together every two and a half hours; measured on 2026-09-09, Digital
Extremes published `05:50:17 → 08:20:16 → 10:50:15` with identical windows on all
three. A repeating task on that interval, started once on a boundary, stays on
the boundary indefinitely. So the refresh lands just after each rotation instead
of somewhere random inside it.

**It used to be ten minutes, and that was for the fissures.** Since 2026-09-08
the page asks for the live fissure list itself every two minutes while it is
open, so the badges are current whatever this task is doing — see *Fissures look
after themselves* above. That removed the only thing that needed ten-minute
granularity. Nothing else comes close: the bounty rotation *letter* advances on
your own computer's clock, Digital Extremes publish this window **and the next**,
and Baro, Varzia and Prime Resurgence all arrive as date ranges the page compares
against the clock. So a slower task cannot make any of them wrong.

**Daily is still a perfectly reasonable setting** (`-EveryHours 24`) if you would
rather ask even less. The only thing you lose is the freshness of the fallback
fissure list — the file the page uses when it cannot reach WFCD — and that
fallback can only ever *under*-report, never show a fissure that is not running.

The task runs a few minutes **past** the boundary rather than on it, and that is
on purpose. Digital Extremes rebuild the live world state once a minute, so a
check that ran exactly on a turnover would usually be reading the state from just
before it. A few minutes past clears that with room to spare, and costs nothing.

While the page is open it re-reads the fissure list every two minutes, from
WFCD's live feed (`api.warframestat.us`), and falls back to this site's own copy
when WFCD cannot be reached. So a tab you left open in the morning is still right
after lunch without a reload.

**On a laptop it now runs on battery too.** Windows' own default for a scheduled
task is to skip it whenever the machine is unplugged, and to kill it if the
charger comes out mid-run — which would have made the promise above quietly
false for anyone not at a desk. The task overrides both. What it costs on
battery is a few conditional requests and about a second and a half of CPU,
about ten times a day.

Only the scheduling is Windows-specific — the build itself runs anywhere.

Useful variations:

```bash
powershell -ExecutionPolicy Bypass -File tools\schedule.ps1 -Time 08:02
```

`-Time` sets the phase the repeating checks land on, not a one-off start time —
so it decides where in the rotation every later check falls, for the reason
above. With the default 150-minute cadence the phase is kept forever, so a start
a few minutes after a real bounty boundary keeps every subsequent check just
after one too. Landing exactly *on* a turnover is the one phase worth avoiding.

```bash
powershell -ExecutionPolicy Bypass -File tools\schedule.ps1 -EveryMinutes 30
```

```bash
powershell -ExecutionPolicy Bypass -File tools\schedule.ps1 -EveryHours 8
```

```bash
powershell -ExecutionPolicy Bypass -File tools\schedule.ps1 -Remove
```

**You probably do not need the next one any more.** Since 2026-09-08 the page
reads the live fissure feed itself, every two minutes, wherever it is opened —
so the published site shows tonight's fissures without being rebuilt for them.
What a rebuild still brings is everything else: a new Prime, a vault rotation,
Baro's shelf. Those move a few times a year, not hourly.

**If you publish this to GitHub Pages and still want the published copy rebuilt
on your own schedule**, add `-DispatchRemote` (or `--dispatch-remote` on the
shell script). The task then also asks GitHub to rebuild the site on the same
schedule:

```bash
powershell -ExecutionPolicy Bypass -File tools\schedule.ps1 -DispatchRemote
```

> **Why this exists.** A published site is only ever as fresh as its last build,
> and GitHub's own scheduler is best effort — it queues and drops runs under
> load. Re-measured over ten days, when it asked for every ten minutes: a run
> was delivered about **one time in fifteen**, a median of 84 minutes apart with
> a worst gap of twelve hours. Void Fissures live an hour or two, so the
> published list had often expired in full before the next build. A request sent
> from your machine is not in that queue.
>
> Since 2026-09-08 the page reads the live fissure list itself, so that
> particular problem is solved without a dispatch — which is why this is a
> convenience now rather than a fix.
>
> It runs the **light** build — the same one the recurring schedule uses, which
> refreshes the worldstate and rebuilds everything else from cache. The wiki and
> the drop tables are not re-downloaded.
>
> **It also adds a second, once-a-day job for the full rebuild**, at 18:07 by
> default. That is the only run which re-reads the wiki, and GitHub's own daily
> schedule for it is delivered no more reliably than the ten-minute one — on the
> six days measured, not once. If your machine is switched off at that time,
> Windows runs it when the machine next starts; `cron` has no equivalent, so on
> macOS and Linux a missed day is simply missed. `-NoDailyFull`
> (`--no-daily-full`) leaves it out, and `-FullTime` (`--full-at`) moves it.
>
> It needs the [GitHub CLI](https://cli.github.com/) installed and signed in
> (`gh auth login`). It is off by default because it spends your Actions minutes
> and your Pages deployments.

### Automatically — macOS and Linux

Same job, installed into `cron`:

```bash
./tools/schedule.sh
```

It takes the same options — `--every-minutes 30`, `--every 8` (hours), `--at 07:30`,
`--remove`, and `--show` to print the crontab line without installing it.

No account, no API key, and no AI involved — it just reads the official data files
and rebuilds the list.

---

## Taking it with you

### One file you can copy anywhere

> The single file carries **both** the collection and the planner — the tabs switch
> between them in place instead of navigating. It does go back to CDN artwork, since
> local image files cannot travel inside one `.html`.

```bash
python tools/bundle.py
```

Creates `dist/warframe-prime-hunter.html` — the entire site squeezed into a single file
of about 2.2 MB with the styling, code and data all inside it. Copy it to a USB stick,
email it to yourself, or open it on a machine with no Python at all. Just double-click it.

Only the item pictures still load from the internet; without a connection you get a
placeholder diamond and everything else works normally.

Rebuild it whenever you refresh the data.

### Putting it online

Because it's a plain static site, it can live on **GitHub Pages** for free — which
means you can check your collection from your phone while you're in a mission.
See *Publishing to GitHub* below.

This repository is public and carries the workflow that does it, so it publishes to
<https://etheras.github.io/Warframe_Prime_Hunter/> and rebuilds itself daily. Your
collection does not travel with it: ticks live in whichever browser you are using,
so the phone and the desktop keep separate tallies unless you move a **Backup**
between them.

> **The Pages source has to be *GitHub Actions*, not *Deploy from a branch*.** This
> is the one setting that looks optional and is not. The dataset is deliberately
> never committed (see below), so a branch build serves the repo exactly as it
> stands — `index.html` loads, `data/prime-data.js` 404s, and every visitor gets
> *"No data yet. Double-click refresh-data.cmd"*, which is useless advice to give
> someone reading your site on their phone. Only the workflow has a dataset to
> publish, because it builds one. Set it under **Settings → Pages → Source**.

---
