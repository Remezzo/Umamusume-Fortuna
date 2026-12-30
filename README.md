<div align="center">

<img src="docs/logo.png" alt="Fortuna" width="160">

# Fortuna

### The fully headless account reroller for **Umamusume: Pretty Derby (Global)**

*Fortuna makes the accounts, spends every carat on the banner you want and saves each one with a password you can claim it with, all with the game closed.*

[![Version](https://img.shields.io/badge/version-1.4.4-8b5cf6?style=for-the-badge)](https://github.com/Remezzo/Umamusume-Fortuna/releases)
[![Website](https://img.shields.io/badge/website-fortunareroller.com-a184f8?style=for-the-badge)](https://fortunareroller.com)
[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-2b2b2b?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Remezzo/Umamusume-Fortuna/releases)
[![Discord](https://img.shields.io/badge/Discord-join%20the%20server-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/wpbd3hTBDc)
[![Region](https://img.shields.io/badge/region-Global%20only-e8e8e8?style=for-the-badge)](#global-only-by-design)

**[Website](https://fortunareroller.com) · [Download the latest release](https://github.com/Remezzo/Umamusume-Fortuna/releases/latest) · [Discord](https://discord.gg/wpbd3hTBDc) · [Quick start](#quick-start) · [How it works](#how-a-reroll-actually-runs)**

<a href="https://fortunareroller.com"><img src="docs/screenshots/dashboard-1.4.4.png" alt="The Fortuna dashboard during a run" width="860"></a>

</div>

> [!TIP]
> **Looking for club rankings or parents? Visit umas.gg, our community site!** See club rankings, trainer profiles and Team Trials, find parents and use the calculators. It is also built into Fortuna, on its own page in the sidebar. **[Go to umas.gg](https://umas.gg/)**

> [!TIP]
> **UmamusumeX 2.0 is out!** Play the Global or the Japanese (Steam) private server, the Japanese game in English, give yourself any Uma and card, play any patch with time travel to any day, past events, and career and rule editing. **[Get UmamusumeX 2.0](https://github.com/Remezzo/UmamusumeX/releases/latest)**

---

## New in 1.4.4

- **Your own watchlist cards stay** when you pick another banner, with their copy counts. New cards ask for 2 copies.
- **Sort by most copies of one card** on the Accounts page.
- **No carats left behind**: when the game refuses a 10-pull, Fortuna spends the carats on single pulls. If those are refused too, the account says what is left and why.
- **Accounts survive a full disk**: an account that can't be saved goes into an encrypted file and joins your Accounts page at the next run.
- **An unfinished new account is picked up again** by the next run.

Every version is in the **[changelog](https://fortunareroller.com/changelog)**.

---

## Why Fortuna is different

Most rerollers drive the game: they open a window, tap through menus, and read the screen with OCR or a memory plugin. That's slow, fragile, and obvious.

**Fortuna never launches the game.** It signs in to Steam itself, opens its own game session, and talks to the game's servers over the same API the client uses:

> **Clear the Steam slot → mint a brand-new account → claim the login & present-box gifts → spend every carat on your chosen banner → publish a recoverable transfer password → claim missions and presents and pull again → record everything → repeat.**

No game window. No plugin, no Frida, no memory patching, no OCR. The only thing Fortuna reads from your install is the game's data file (`master.mdb`), for card names, banners and odds.

The result: **about one account a minute**, each with its full pull history and recovery credentials, browsable in a local dashboard you can leave running while you do something else.

<div align="center">

|  | Typical macro rerollers | **Fortuna** |
|---|:---:|:---:|
| Opens the game to reroll | every account | **never** |
| Reads the screen (OCR) | yes | **direct API** |
| Needs a plugin / Frida / memory patch | yes | **none** |
| Account name / gender / birthday | you set them | **auto, realistic, gender-matched** |
| Spends carats on **your** banner | sometimes | **spend-all, every time** |
| Keeps a recoverable account + password | rarely | **every reroll** |
| Full pull history & SSR ledger | no | **local database + Excel export** |
| Speed | menu-tapping slow | **~1 account per minute** |

</div>

---

## Features

### Reroll that actually gets you the banner
- **Pure API account mint**: a fresh account is a direct call sequence, so the game never opens.
- **Spend-all on your banner**: a free 10-pull first if one is offered, then 10-pulls, then singles, until the carats are gone, on the banner *you* picked. Free single pulls are drawn too.
- **Top-up rounds**: when the carats run out, Fortuna does what the live client does. It claims completed missions and the present box, then goes **back to the same banner and pulls again**, up to two rounds.
- **Gifted tickets used too**: the gifted SSR scout ticket on each new account is pulled for you, on by default, and the trainee voucher is spent on the uma you pick under Settings › Reroll.
- **Recoverable accounts**: every finished account gets a published **Data Link transfer password** and Trainer ID, so any roll you like can be claimed in game later.

### Sign in once, the way Steam expects
- **Steam sign-in built in**: the Steam account that owns Umamusume, its password, and a Steam Guard code you **type** if Steam asks. The password is sent only to Steam. Fortuna keeps it with the login token, encrypted by Windows for your user account, so it can sign in again by itself. Signing out deletes both.
- **Your existing account is protected first**: before the first run, Fortuna shows you the account already on that Steam and asks you to either **set a Data Link password** (shown to you once) or **mark it disposable** by typing its trainer name. It will not replace that account until you have.

### A dashboard built like a control panel
- **Everything in view**: a fixed top bar, collapsible sidebars, a status bar that says where the run is, and a **live activity panel** that can pop out into its own window.
- **umas.gg built in**: the community database has its own page in the sidebar. Fortuna sends it no account data.
- **Ready to run, at a glance**: Steam, the game account, banner, watchlist and Discord, each with a verdict, and a button for the first thing standing in the way. During a run it shows the account in flight, how far along the run is, and roughly how long is left.
- **Live log in plain English**: one line per step, grouped per account. Filter by level or account, search it, or switch off **Plain English** for the engine's own lines.
- **Search anything**: `Ctrl K` (or `/`) jumps to any page, section, setting or help entry.
- **100% local**: no telemetry, and your accounts never leave your PC. The dashboard runs on `127.0.0.1` and its address can be changed under Settings.

### A watchlist that fills itself + Discord alerts
- **Pick a banner and the watchlist follows**: it fills with that banner's SSRs at 2 copies each. Change any number, or add any character or support card under **Watch something else as well**. The cards you add stay when you switch banners.
- **Rich Discord webhooks**: a hit posts the card that matched, the account's SSR and SR pulls, Trainer ID, pulls and carats spent (**never** the transfer password). Post on **goal hits only** (with an @-mention), **every account**, or **off**, and **Send test message** tells you exactly what Discord replied.

### Paced for the game's edge protection
- **A refusal costs you nothing.** When Global blocks a connection that has made too many accounts, Fortuna waits and retries the same slot instead of burning fresh accounts against a closed door, and stops with a plain explanation if the block outlasts the wait.
- **It holds before it is refused.** An hourly limit of **40 accounts**, on by default, counts across restarts. When a run reaches it, the dashboard says it is paused on purpose and when it resumes. You can change it or turn it off under Settings › Reroll.

### Banners, done right
- **Straight from the game**: Fortuna reads the game's own banner schedule from its data file with no account needed, and **Probe live** asks the server through your signed-in Steam account.
- **Select banners**: press **Choose cards**, tick the rate-up cards you want, and save your picks.
- The chosen banner is unmistakable: **Pulling on this** on its card, and its name in the activity panel and status bar.

### Your harvest, organised
- **Accounts table**: search by trainer id or name, filter by a card held, sort by newest, most SSR, most unique or most copies of one card. Every row shows the SSRs it pulled, and expanding it lists every SSR and SR with copy counts.
- **Honest badges**: an account the run couldn't finish, or one with carats left, says so and why.
- **Details**: reveal and copy the Trainer ID and transfer password that recover an account (`Data Link → Transfer with ID and password`).
- **Excel export**: **Export all** or **Export selected** writes a real `.xlsx` with an *Accounts* sheet and a *Cards* sheet. A copy is saved under `output\exports` in the data folder.
- **Delete selected** forgets accounts locally, and warns you when a row still holds a recoverable password.

### Keeps itself current
- **Updates itself** from **[fortunareroller.com](https://fortunareroller.com)**: an **Update** button appears in the sidebar when a newer version is out. Every release carries a **signed manifest**, and Fortuna refuses an update whose signature doesn't match its release key.
- **Survives game patches**: Fortuna reads the game version from your install, asks umas.gg as a second source, and tries the next version by itself when the server reports a patch. You can also pin the version from the title screen under Settings › Game data.
- **Reads the newest game data**: Fortuna finds the newest Global `master.mdb` on your PC, and you can switch to a different one under Settings › Game data.

---

## Screenshots

<div align="center">

| Dashboard | Banners & watchlist |
|:---:|:---:|
| ![Dashboard](docs/screenshots/dashboard-1.4.4.png) | ![Banners](docs/screenshots/banners-1.4.4.png) |
| **Accounts** | **Settings** |
| ![Accounts](docs/screenshots/accounts-1.4.4.png) | ![Settings](docs/screenshots/settings-1.4.4.png) |
| **Logs** | **Help** |
| ![Logs](docs/screenshots/logs-1.4.4.png) | ![Help](docs/screenshots/help-1.4.4.png) |
| **The suite catalogue** | |
| ![Catalogue](docs/screenshots/catalogue-1.4.4.png) | |

</div>

*Trainer names and IDs in these pictures are made up.*

---

## Quick start

1. **Download Fortuna** from **[the website](https://fortunareroller.com/#download)** or **[GitHub](https://github.com/Remezzo/Umamusume-Fortuna/releases/latest)**, and unzip it anywhere. Both have the same file. On the first start, Fortuna unpacks what it needs into folders beside the exe. Leave them there.
2. Run **`Fortuna.exe`**. It opens the dashboard in your browser.
3. **Sign in to Steam** with the account that owns Umamusume, typing the Steam Guard code if Steam asks.
4. **Protect the account already on that Steam**: set a Data Link password, or mark it disposable.
5. **Pick a banner, set how many accounts, and press Start reroll.** Watch them land under **Accounts**.

Nothing to install, and no administrator rights needed. Windows SmartScreen may warn the first time, because the exe has no publisher certificate: choose **More info**, then **Run anyway**.

> **Updating from 1.3.x?** Press **Update** in Fortuna, or download the new version. Your settings and harvested accounts carry straight over, and the data folder is backed up first.

---

## How a reroll actually runs

1. **Open a session**: Fortuna gets a fresh Steam session ticket for the signed-in account and opens its own game session. *The game is not launched.*
2. **Clear the slot**: it signs in as the account currently on the Steam slot, and the **main-account guard** confirms that account is safe to delete. Then it deletes it, waits for the server to free the slot, and **mints** a fresh account on a new device id.
3. **Identity**: a realistic, **gender-matched** trainer name, a random gender, and a random adult birthday.
4. **Reroll**: claim the login bonus and present box → pull the chosen banner **spend-all** → publish the transfer password (now recoverable) → top-up rounds → store everything in the local database.
5. **Next account**: the next cycle deletes this now-secured account first.

Every step is narrated in the live log, and every finished account (Trainer ID + transfer password) is saved for you to browse, export, or claim in game.

---

## Safer by design

No reroller is risk-free, and accounts can still be banned. This is what Fortuna does to lower the risk:

- **Nothing touches the game client.** No injected DLL, no memory patching, no modified files, no plugin. Fortuna doesn't hook into the game at all.
- **No simulated input.** Macro and OCR bots click through the game window at machine speed and fail on any screen they don't expect. Fortuna speaks the game's own API, one well-formed request at a time, exactly like the client.
- **Paced like a person, always.** Every delay is randomised and shaped like real play, and **none of it can be turned down**: there is no speed setting in the dashboard, and editing the config changes nothing. Nobody can run it fast by accident.
- **It backs off instead of pushing.** When the game's servers refuse a connection, Fortuna waits and retries rather than hammering them, and its hourly limit paces a run before that happens.
- **Your own account is protected.** The main-account guard (below) refuses to replace an account it can't prove is disposable, and your Steam password stays on your PC, encrypted by Windows.

| Layer | What it does |
|---|---|
| **Per-call spacing** | A gap fixed by the build in front of every API call, jittered on each call, so it is never the same twice. |
| **Per-endpoint delays** | Lognormal think-time in front of account-lifecycle calls (tutorial skip, name entry, presents), with an occasional "distraction" pause. |
| **Pull rhythm** | Shaped like the in-game loop (tap → animation → skip → results → tap), with the odd long look at the results screen. |
| **Account tempo** | Each account draws its own speed, skewed so the outliers run *slow*, never suspiciously fast. |
| **Account floor & breaks** | Every account spans a randomised minimum of wall time; about 8% are followed by a short break. |
| **Batch cap** | 100 accounts per run, and no setting can raise that. **Stop** finishes the account in flight (so it keeps its transfer password) and then halts. |

In practice each account takes **about 1 to 1.5 minutes**, and with the hourly limit on, a full 100-account run takes **about 2.5 hours**.

### The main-account guard
Fortuna **refuses** to delete a Steam-slot account it can't prove is disposable: one it created, one whose transfer password it holds, or one you marked disposable. Otherwise the run stops with a clear message. **Allow the first delete** on the Dashboard overrides this for the first cycle, for when you're certain.

> Rerolling is against the game's terms of service. Accounts created this way can be banned, and you use this tool at your own risk.

---

## Updates

Fortuna checks **[fortunareroller.com](https://fortunareroller.com)** in the background and compares the latest version to the one it is running:

- **Up to date**: the sidebar says so.
- **A newer release exists**: an **Update** button appears. One click downloads the new build beside the running one, verifies its signed manifest, then closes and reopens on the new version.

Your data folder is never touched by an update, so settings and harvested accounts carry over. It works the same wherever you downloaded it, here or on the website. Each release attaches the zip, its `.sha256` checksum and the signed manifest; if you download by hand, the zip is all you need.

> **On 1.3.4 or older?** Those versions look for updates here on GitHub. Press **Update** once, and Fortuna uses the website from then on.

> **One Fortuna per PC.** A second copy opens the running one's dashboard instead of starting, so two copies can never sign each other out of Steam.

---

## Global only, JP coming soon. 

Fortuna is dedicated to the **Global** region. The Japanese version is not supported yet.

---

## Requirements

- **Windows 10 / 11.**
- **Umamusume: Pretty Derby (Global)** installed through **Steam** and launched at least once, so its data file is on your PC.
- A **Steam account that owns the game**, to sign in with.

---

## Data & privacy

Everything stays on your PC, in one folder: `%USERPROFILE%\AppData\LocalLow\Icarus\Fortuna` (shown under Settings › Storage & data).

| File | What it holds |
|---|---|
| `config.json` | Settings and registered Steam accounts. |
| `output/reroller.sqlite` | Every harvested account, its cards and transfer password. |
| `logs/reroller.log` | The rotating log. |
| `secrets` | The Steam login token and any Data Link password Fortuna set, sealed with Windows DPAPI for your user. Your Steam username and password are kept the same way, so the sign-in can be renewed. |

Spreadsheets go to **`output\exports`** in the data folder. Treat them carefully: they contain transfer passwords. Back up the data folder to keep your harvest.

The only outbound traffic is to Steam, the game's servers, **your own** Discord webhook, the Fortuna website for updates, GameTora for card pictures, and umas.gg for the game version and its built-in page. It sends umas.gg no account data. Transfer passwords are never put in Discord messages.

The public build is **hardened**: it is obfuscated and compiled, with the dashboard sealed inside the executable, and every release is checked by a fail-closed gate that refuses to ship if any login, saved account, password or personal path is present.

---

## Support & bugs

- **[fortunareroller.com](https://fortunareroller.com)** has the newest version, the changelog and answers to common questions.
- **[Join the Discord](https://discord.gg/wpbd3hTBDc)** for help, updates and announcements.
- Hit a bug? Press **Export log** in the top bar. It saves `fortuna-log-<date and time>.txt` with the version and the newest log lines, after stripping passwords, webhook URLs, your Steam id and trainer ids. Attach it on Discord with a sentence on what you were doing.
- The **Help** page in the dashboard covers every page, the common problems and what each log line means.

---

## License

Fortuna is **proprietary, closed-source** software: © 2026 Remezzo, all rights reserved.

You're welcome to **download and use the official release**. You may **not** copy, modify, redistribute, or reverse engineer it, or reuse any part of it in your own projects. Full terms in **[LICENSE](LICENSE)**.

---

## The Icarus Suite

Six tools for Umamusume: Pretty Derby, made to go together. Pick the ones you need.

<table>
<tr>
<td width="33%" align="center" valign="top">
<a href="https://umas.gg/"><img src="docs/suite/umas.png" alt="umas.gg" width="96" height="96" /></a>
<h3>umas.gg</h3>
<b>The community site</b><br /><br />
Global's club rankings, trainer profiles, Team Trials, parent search and calculators, on the web.<br /><br />
<a href="https://umas.gg/">Website</a>
</td>
<td width="33%" align="center" valign="top">
<a href="https://icarus-uma.com/"><img src="docs/suite/icarus.png" alt="Icarus" width="96" height="96" /></a>
<h3>Icarus</h3>
<b>The headless career bot</b><br /><br />
Plays the game for you through its own protocol, with the game off. Training, dailies and your whole account, automated.<br /><br />
<a href="https://icarus-uma.com/">Website</a> · <a href="https://github.com/Remezzo/Umamusume-Icarus">GitHub</a>
</td>
<td width="33%" align="center" valign="top">
<a href="https://sundial.moe/"><img src="docs/suite/sundial.png" alt="Sundial" width="96" height="96" /></a>
<h3>Sundial</h3>
<b>The Independent Training loop</b><br /><br />
Runs the game's own Independent Training on a perpetual loop, career after career, and automates your dailies.<br /><br />
<a href="https://sundial.moe/">Website</a> · <a href="https://github.com/Remezzo/Umamusume-Sundial">GitHub</a>
</td>
</tr>
<tr>
<td width="33%" align="center" valign="top">
<a href="https://uma-x.net/"><img src="docs/suite/umamusumex.png" alt="UmamusumeX" width="96" height="96" /></a>
<h3>UmamusumeX</h3>
<b>The private server</b><br /><br />
Your own private server for Global and Japan, both in English. Every scenario, any banner, every rule yours to change.<br /><br />
<a href="https://uma-x.net/">Website</a> · <a href="https://github.com/Remezzo/UmamusumeX">GitHub</a>
</td>
<td width="33%" align="center" valign="top">
<a href="https://fortunareroller.com/"><img src="docs/logo.png" alt="Fortuna" width="96" height="96" /></a>
<h3>Fortuna</h3>
<b>The account reroller</b><br /><br />
A fully headless account reroller for Global. Mints accounts and spends every carat on your banner, with the game closed.<br /><br />
<a href="https://fortunareroller.com/">Website</a> · <a href="https://github.com/Remezzo/Umamusume-Fortuna">GitHub</a> (you are here)
</td>
<td width="33%" align="center" valign="top">
<a href="https://overseer.moe/"><img src="docs/suite/overseer.png" alt="Overseer" width="96" height="96" /></a>
<h3>Overseer</h3>
<b>The in-game companion</b><br /><br />
Skip what you've seen, play in your language, and weigh every turn with a live advisor. Global and JP.<br /><br />
<a href="https://overseer.moe/">Website</a> · <a href="https://github.com/Remezzo/Umamusume-Overseer">GitHub</a>
</td>
</tr>
</table>

Also from the suite: **[Un-Follower](https://github.com/Remezzo/Umamusume-Un-Follower)** finds inactive trainers and one-way follows and unfollows them, and **[Club Manager](https://github.com/Remezzo/Umamusume-Fan-Tracker)** tracks clubs and posts a leaderboard to Discord. The suite is built on what **Navigator**, our research rig for the game's protocol, finds.

---

<div align="center">

**Fortuna** · part of the **Icarus Suite** · Global only

*Not affiliated with Cygames. Umamusume: Pretty Derby is a trademark of its respective owners.*

[Website](https://fortunareroller.com) · [Download](https://github.com/Remezzo/Umamusume-Fortuna/releases/latest) · [Discord](https://discord.gg/wpbd3hTBDc)

</div>
