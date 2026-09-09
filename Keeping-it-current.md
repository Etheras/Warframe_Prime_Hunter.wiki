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

That sets up a Windows scheduled task that checks **every ten minutes**, and it
runs with **no window** — it is hosted by `conhost --headless`, so nothing
appears or takes focus while you are working. When
nothing has changed it sends four small requests — each one asking only for what it
does not already have, so the usual answer is "nothing new" and no data at all —
then rebuilds from what is on disk in about a second and a half. A full download
only happens when Digital Extremes actually publish something.

**Ten minutes was for the fissures, and since 2026-09-08 it no longer has to be.**
The page asks for the live fissure list itself every two minutes while it is
open, so the badges are current whatever this task is doing — see *Fissures look
after themselves* above. What the task still refreshes is everything else: a new
Prime, a vault rotation, Baro's shelf, Prime Resurgence. Those move a few times a
year, so **daily is a perfectly reasonable setting now** (`-EveryHours 24`), and
ten minutes is a cheap habit rather than a requirement.

It stays the default for one reason: the file the task writes is what the page
falls back to when it cannot reach WFCD, and a fallback that is ten minutes old
is worth more than one that is a day old. That is well inside what the source
asks for either way — the fissure list is served with a two-minute cache lifetime
of its own, so this asks five times *less* often than the API is happy to answer,
and asks conditionally on top of that.

The task runs at **two minutes past** each ten-minute mark rather than on it, and
that is on purpose. The things that change on a schedule in this game change on
the hour — Prime Resurgence rotations turn over at 18:00 UTC, Baro arrives and
leaves at 13:00 UTC — while Digital Extremes rebuild the live world state once a
minute. A check that ran exactly on the hour would usually be reading the state
from *just before* the turnover, and would then show the old one for another ten
minutes. Two minutes past clears that with room to spare, and costs nothing.

While the page is open it re-reads the fissure list on the same ten minutes, from
this site and nowhere else, so a tab you left open in the morning is still right
after lunch without a reload.

**On a laptop it now runs on battery too.** Windows' own default for a scheduled
task is to skip it whenever the machine is unplugged, and to kill it if the
charger comes out mid-run — which would have made the promise above quietly
false for anyone not at a desk. The task overrides both. What it costs on
battery is four conditional requests and about a second and a half of CPU, six
times an hour.

Only the scheduling is Windows-specific — the build itself runs anywhere.

Useful variations:

```bash
powershell -ExecutionPolicy Bypass -File tools\schedule.ps1 -Time 08:02
```

`-Time` sets the phase the repeating checks land on, not a one-off start time —
so pick a minute that is **not** a multiple of your interval, for the reason
above. `08:00` with the default ten-minute cadence would put every check exactly
on the hour, which is the one phase worth avoiding.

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
> load. Re-measured over ten days: a workflow asking for a run every ten minutes
> was delivered about **one time in fifteen**, a median of 84 minutes apart with
> a worst gap of twelve hours. Void Fissures live an hour or two, so the
> published list had often expired in full before the next build. A request sent
> from your machine is not in that queue.
>
> It runs the **light** build — the same one the ten-minute schedule uses, which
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
