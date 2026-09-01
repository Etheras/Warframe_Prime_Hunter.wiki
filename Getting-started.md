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

The server is **loopback only** and refuses to bind anything else, so nothing on
your network can reach it. It walks up from port 8777 to find a free one.

> You *can* open `index.html` directly instead. It is quicker, but some browsers
> refuse to persist storage for pages opened over `file://`, so your ticks may not
> survive a restart. Serving the folder always saves properly.

### Hosting it somewhere else

**`serve.py` will not do this, on purpose.** It has no TLS, no login, and the
page's own Backup/Import is right there — so anyone who could reach the port
could read and overwrite the collection, and without encryption anyone on the
path could rewrite the page and its CSP in flight. A "serve it to your Wi-Fi"
mode existed until 2026-09-01 and was removed rather than documented better.

The site itself hosts fine anywhere, because it is a folder of static files with
no server side at all. If you want it on a phone, a NAS, or the internet, put it
behind a real web server and know what you are taking on:

- **Use HTTPS.** Not for secrecy — there is nothing secret in the data — but for
  integrity. Over plain HTTP anyone on the path can alter the page, and a
  rewritten page can read the `localStorage` your collection lives in.
- **Put access control in front of it if it faces the internet.** There is no
  login here to switch on, and Backup/Import will restore whatever it is handed.
- **Serve the built file, or serve the folder deliberately.**
  `dist/warframe-prime-hunter.html` is the whole app in one file and exposes
  nothing else. Serving the repository folder exposes it — `.cache`, `data/`, and
  directory listings. That is all public game data, but decide it rather than
  discover it.
- **Send the security headers yourself.** `serve.py`'s CSP, `X-Frame-Options` and
  the rest do not come with the files.
- **Your collection does not travel.** Ticks live in each browser, so anyone who
  opens your copy gets their own empty tracker and never sees yours; the server
  is never told what you own.

---
