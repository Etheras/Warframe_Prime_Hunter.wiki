# Getting started

> **This page is generated.** It is assembled from [`README.md`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/README.md) in the repository by [`tools/wiki.py`](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/tools/wiki.py) and rewritten on every full build.
>
> **Edits made here are overwritten.** Change the source file and open a
> pull request instead — that way one fact has one home.

## What you need

- **Python 3.8 or newer** — the standard library only
- **A web browser**
- Windows, macOS or Linux

Nothing else. There are no dependencies to install: no npm packages, no `pip
install`, no build step.

If you are going to *work on* Warframe Prime Hunter rather than just use it, three more tools
are worth having — **Node.js**, **Playwright** and the **GitHub CLI**. All three
are recommended and **none is required**; the suite skips whatever is absent. See
[Recommended tools](https://github.com/Etheras/Warframe_Prime_Hunter/blob/main/README.md#recommended-tools--none-of-them-required).

Every task has a launcher for both platforms — `.cmd` to double-click on Windows,
`.sh` to run on macOS and Linux — and they do exactly the same thing. The Python
underneath is identical on all three; only the launchers and the scheduler differ.

| Task | Windows | macOS / Linux |
|---|---|---|
| Get or update the data | `refresh-data.cmd` | `./refresh-data.sh` |
| Open the site | `serve.cmd` | `./serve.sh` |
| Open it to your network | `serve-lan.cmd` | `./serve-lan.sh` |
| Keep it updated automatically | `tools\schedule.ps1` | `./tools/schedule.sh` |

Check Python is available:

```bash
python --version
```

If that reports 3.8 or higher you are ready. Some systems name it `python3` — use
whichever works, and substitute it throughout.

---

## Getting it

Clone the repository:

```bash
git clone https://github.com/Etheras/Warframe_Prime_Hunter.git
```

Then move into it:

```bash
cd Warframe_Prime_Hunter
```

No release download is published — the repository *is* the app.

> **Cloned it before 2026-08-15, when it was called `VorFrame`?** Your clone still
> works — GitHub redirects the old address indefinitely — but point it at the real
> one so `git remote -v` stops telling you something untrue:
>
> ```bash
> git remote set-url origin https://github.com/Etheras/Warframe_Prime_Hunter.git
> ```
>
> The name of the folder on your disk does not matter; nothing reads it.

---

## Setup

On Windows, **double-click `refresh-data.cmd`**. On macOS or Linux:

```bash
./refresh-data.sh
```

That is the whole setup — nothing is installed. It fetches the current Prime and
relic data straight from Digital Extremes, and pulls the item artwork down so the
site needs no internet connection while you use it. First run takes a couple of
minutes, mostly pictures; later runs are quick, and only fetch what changed.

`refresh-data.cmd` is how you look after the site from then on. Run it whenever you
want fresher data — it updates everything, and cleans up anything it no longer needs.

> The dataset is deliberately **not** committed to the repository, so a fresh clone
> always needs this step first. It also means you start with today's data rather
> than whatever was current when the code was last touched.

### Downloading the artwork

**The setup step above already did this** — `refresh-data` passes `--with-images`,
which is why the first run takes a couple of minutes. This section is for the case
where you called the build script yourself instead, since on its own it leaves the
pictures on the CDN. To pull them down once and never touch the network again:

```bash
python tools/build_data.py --with-images
```

That adds about **8 MB** in `assets/img/` and repoints every card at the local copy —
after it, the site makes no external requests at all.

**You only need that flag once.** From then on the folder's existence is the switch:
every later refresh keeps it current on its own, fetching pictures for new Primes and
deleting ones for items that have left the catalogue. Two extras if you want them:

```bash
python tools/build_data.py --refresh-images
```

re-checks pictures already on disk against the CDN, which takes about an extra minute
and is only worth it if Digital Extremes have repainted an existing item. And
`--no-images` ignores the folder for one run and goes back to the CDN.

The folder is gitignored, for the same reason the dataset is: the artwork belongs to
Digital Extremes and is not ours to redistribute. Delete `assets/img/` to stop using
local copies for good.

---

## Opening the site

On Windows, double-click `serve.cmd`. On macOS or Linux:

```bash
./serve.sh
```

Your browser opens at `http://localhost:8777`. Leave the terminal window open while
you use the site — closing it shuts the server down.

**To open it on your phone**, use `serve-lan.cmd` on Windows or `./serve-lan.sh` on
macOS and Linux. It prints the address to type in.

Your collection is safe from anyone else who opens it: **ticks live in each browser**,
not on the server, so a visitor gets their own empty tracker and cannot see or change
yours. Nothing about your progress is ever sent to the server, and the server accepts
no writes at all — it answers `GET` and nothing else.

What sharing the address *does* expose is read access to the Warframe Prime Hunter folder, `.cache`
included, and directory listings of it. That is all public game data, so the practical
advice is simply: keep private files out of the folder. The local-only server
walks up from port 8777 to find a free one; the network one keeps 8777 fixed, so a
bookmark on your phone survives a restart.

> You *can* open `index.html` directly instead. It is quicker, but some browsers
> refuse to persist storage for pages opened over `file://`, so your ticks may not
> survive a restart. Serving the folder always saves properly.

---
