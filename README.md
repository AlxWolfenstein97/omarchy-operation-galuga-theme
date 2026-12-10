# Operation Galuga — Omarchy theme

Remember the code? The “broken” yet fun playthroughs with all those
unlockable characters? The Spread Gun? What if your desktop could match that
fiery palette — you should be good at mashing that fire button; Hypr makes
you go fast anyway. Jungle black. Muzzle-flash orange. Laser cyan on the
borders. Hard Corps chrome, Red Falcon heat, no HUD clutter on the carousel.
Hyprland’s active border runs the same dual-accent trick as
Asphalt, HEV, CS, Cyber Shadow, Doom 2016, Eternal, Caged, KI, Rising, Stanley, SF6, T2D & USFIV: **Contra fire → laser cyan** at 45°.

Run-’n’-gun theme for [Omarchy](https://omarchy.org/). Inspired by the look of
*Contra: Operation Galuga* — **not affiliated with Konami or WayForward**
(see [Credits](#credits--legal-ish) below).

No existing Omarchy (or portable Linux desktop) pack turned up for this title —
HyperSpin frontend themes exist elsewhere, but they don’t port. This one was
built from Steam library / promo art the same way as
[Asphalt Legends](https://github.com/AlxWolfenstein97/omarchy-asphalt-legends-theme),
[HEV Suit](https://github.com/AlxWolfenstein97/omarchy-hev-suit-theme),
[Counter-Strike](https://github.com/AlxWolfenstein97/omarchy-counter-strike-theme),
[Cyber Shadow](https://github.com/AlxWolfenstein97/omarchy-cyber-shadow-theme),
[Doom 2016](https://github.com/AlxWolfenstein97/omarchy-doom-2016-theme),
[Doom Eternal](https://github.com/AlxWolfenstein97/omarchy-doom-eternal-theme),
[Half-Life Caged](https://github.com/AlxWolfenstein97/omarchy-half-life-caged-theme),
[Killer Instinct](https://github.com/AlxWolfenstein97/omarchy-killer-instinct-theme),
[Metal Gear Rising](https://github.com/AlxWolfenstein97/omarchy-metal-gear-rising-theme),
[Stanley Parable](https://github.com/AlxWolfenstein97/omarchy-stanley-parable-theme),
[Street Fighter 6](https://github.com/AlxWolfenstein97/omarchy-street-fighter-6-theme),
[Terminator 2D: NO FATE](https://github.com/AlxWolfenstein97/omarchy-terminator-2d-no-fate-theme),
and
[Ultra Street Fighter IV](https://github.com/AlxWolfenstein97/omarchy-ultra-street-fighter-iv-theme).

<p align="center">
  <img src="logo.png" alt="Contra: Operation Galuga wordmark used for README / branding" width="520" />
</p>

![Desktop preview](preview.png)

**Omarchy 4.6 lock note (RIP custom unlocks)**
No, you’re not seeing ghosts in the terminal. On Omarchy 4.x through 4.5, these themes shipped custom unlock screens (logo/art and all), same era as the stock Omarchy theme unlocks. Omarchy 4.6 retired custom theme unlocks on both sides: the lock screen is now the Omarchy logo everywhere, tinted by your theme, on a theme-tinted background with theme-colored password fields.
If you update these themes before updating Omarchy itself, an old unlock image may hang around like a cursed Hackerman leftover — it clears up once your box is updated. Stock themes keep theirs until the system package updates too.


## Install

```bash
omarchy theme install https://github.com/AlxWolfenstein97/omarchy-operation-galuga-theme.git
# optional — About + screensaver ASCII for this theme (skippable; see Branding)
cp ~/.config/omarchy/themes/operation-galuga/about.txt ~/.config/omarchy/branding/about.txt
cp ~/.config/omarchy/themes/operation-galuga/screensaver.txt ~/.config/omarchy/branding/screensaver.txt
```

That clones **and** applies the theme (`omarchy-theme-set` runs inside
`theme install`). Do **not** follow with another `omarchy theme set` — a second
set skips the first wallpaper and just wastes a switch.

Or clone into place (then you *do* need an explicit set):

```bash
git clone https://github.com/AlxWolfenstein97/omarchy-operation-galuga-theme.git ~/.config/omarchy/themes/operation-galuga
omarchy theme set "Operation Galuga"
# optional branding — same as above
cp ~/.config/omarchy/themes/operation-galuga/about.txt ~/.config/omarchy/branding/about.txt
cp ~/.config/omarchy/themes/operation-galuga/screensaver.txt ~/.config/omarchy/branding/screensaver.txt
```

Already installed and just switching back later:

```bash
omarchy theme set "Operation Galuga"
# optional — re-apply this theme’s About / screensaver marks
cp ~/.config/omarchy/themes/operation-galuga/about.txt ~/.config/omarchy/branding/about.txt
cp ~/.config/omarchy/themes/operation-galuga/screensaver.txt ~/.config/omarchy/branding/screensaver.txt
```

Cycle wallpapers with `omarchy theme bg next`.


**The last wall** is the same OMARCHY wordmark wall Omarchy's own stock themes
ship as `omarchy.webp` (Catppuccin's, for example): Omarchy's `logo.svg` in
`accent`, centered on `background`, at the same size and position. It's here
for anyone who'd rather have plain colors that match the theme. It stays
completely still: no intro, no loop.

**Background intros (4.5, now documented) + loops (4.6)**
Every wallpaper except the wordmark has a matching intro clip in `backgrounds/intros/<wallpaper-stem>.mp4` (same filename as the wallpaper). Intros are a 4.5 Omarchy feature: in 4.5 they played on theme switch; in 4.6 they also play when switching wallpapers within the same theme. Loops are a 4.6 option — optional looping video wallpapers go in `backgrounds/loops/` (a subtle loop is bundled for the first wallpaper by default).
*Taste note:* I run these themes daily anyway, so intros were a good two-birds-one-stone excuse to actually use the feature. They were stitched together with a small ffmpeg/scripted generator pass. I’m mostly blind, so they look cool to me — but “mostly blind person + video generation” means a well-sighted person might fairly call them trash. If that’s you: fork/retune, swap in your own, or just turn intros off (`omarchy theme bg intro disable`). Same goes for the bundled loop.
## What’s in the pack

| Asset | Role |
|-------|------|
| `colors.toml` | Palette (the real theme) |
| `backgrounds/` | HUD-less / logo-free wallpapers |
| `preview.png` | Theme switcher preview |
| `icon.txt` / `logo.txt` (+ `about.txt` / `screensaver.txt`) | About & screensaver **ASCII** branding |
| `icon.png` / `logo.png` | Same marks as images (README + optional “Set From Image”) |

### Branding (About / screensaver)

**Optional.** Omarchy’s About screen and screensaver read from
`~/.config/omarchy/branding/`. Shipping per-theme `.txt` marks isn’t original —
other Omarchy 3.x themes did it — but it’s the fast path if you want *this*
pack’s wordmark on idle and on About without hunting files.

**Prefer the `.txt` files** and the `cp` lines in [Install](#install). That’s
what you’re meant to see. Editing the text also works (Appearance → Branding →
About / Screensaver → Edit Text).

**Skip the `cp` if you already have custom logos / screensaver art you care
about** — or back those up first. The branding slot is really meant for *your*
marks (put personal art somewhere easy to reach). The Appearance file picker works,
but drilling into `~/.config/omarchy/themes/...` is slow busywork for something
optional. Don’t feel obliged to bring mine.

The `.png` versions are here for the README and for a quick
Appearance → Branding → About → **Set From Image** try. In my experience
Omarchy’s image→ASCII path is a bit thinicky on color and boxing, so don’t
expect magic from the PNGs — the hand text is the good path.

Screensaver / logo ASCII has **no empty lines** (dense pack, same rule as the
other game themes when the art set allows it).

## Extend further with plugins

This repo is **palette + assets** on purpose. Omarchy already
color-coordinates the shell, terminals and editor from `colors.toml`. The
plugins below push that as far as it can reasonably go. They're optional
extenders, not theme baggage: the theme works without them, and they work with
every theme, not just this one.

They don't depend on each other. Pick what you want, or run the whole
enchilada if you want the desktop to feel like yours.

### The big sweep

Omarchy 4.6 already themes Qt apps and icons itself. These plugins pick up the
places it still leaves on their defaults.

| Plugin | What it themes |
|--------|----------------|
| **[Chroma](https://github.com/AlxWolfenstein97/chroma)** | GTK3 / GTK4 / libadwaita apps (Qt is Omarchy's own) |
| **[OmaOBS](https://github.com/AlxWolfenstein97/omaobs)** | OBS Studio |
| **[OmaCursor](https://github.com/AlxWolfenstein97/omacursor)** | Mouse pointer (the login screen keeps Omarchy’s own) |
| **[OmaHud](https://github.com/AlxWolfenstein97/omahud)** | MangoHud colors, live in game |
| **[OmaOffice](https://github.com/AlxWolfenstein97/omaoffice)** | LibreOffice's page: paper, text, links and marks |
| **[OmaVT](https://github.com/AlxWolfenstein97/omavt)** | Virtual console / TTY palette |
| **[OmaBoot](https://github.com/AlxWolfenstein97/omaboot)** | Limine boot menu colors (Limine installs only) |

**Boom-in: one paste.** `--enable --yes` skips the per-plugin prompts, then
arm-all arms everything that's installed. Leave out any `plugin add` line you
don't want. Sudo may ask once.

```bash
omarchy plugin add https://github.com/AlxWolfenstein97/chroma.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omaobs.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omacursor.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omahud.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omaoffice.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omavt.git --enable --yes
# Limine installs only: older installs, BIOS machines, Intel Macs and some
# installs alongside Windows (`omarchy boot backend` tells you). A new UEFI
# install usually boots systemd-boot, which has no menu colors to theme:
# omarchy plugin add https://github.com/AlxWolfenstein97/omaboot.git --enable --yes
~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/tools/arm-all-family.sh
```

**Boom-out: one paste.** Tears down every installed family plugin and drops
only the packages they recorded pulling.

```bash
~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/tools/wipe-all-family.sh
```

**Piece-meal:** each plugin's README has its own install and uninstall.

### Browser

- **[OmaWeb](https://github.com/AlxWolfenstein97/omaweb)**: reshapes the
  official Catppuccin userstyles bundle to the active theme and paints it with
  a small extension of its own. Theme switches repaint open tabs live. Works in
  Google Chrome, Chromium, Brave and Edge. Install steps are on its README.

### Shell

- **[OmaMenu](https://github.com/AlxWolfenstein97/omamenu)**: the stock menu,
  with highlighted rows that scroll far enough to read.

### Already solved elsewhere (gladly)

- **[Omacord](https://github.com/ASwenia/omacord)**: Vesktop / Vencord Discord
  follows Omarchy themes live, so chat matches the rest of the desktop.
- **[Steam Theme Sync](https://github.com/Lik1ch/omarchy-steam-theme-sync)**: the Steam client
  follows Omarchy themes live, so your game library matches the rest of the desktop.
- **[OMCP](https://github.com/btsouth/omarchy-omcp)**: MCP desktop bridge. It lets
  an AI agent switch themes, arrange windows and take screenshots, which is how
  these themes get checked and shot.

Browse more on the [Omarchy Plugins](https://plugins.omarchy.org/) site.

## Taste

Colors and contrast are tuned for what I like to look at. If they feel loud or
wrong for you, fork and retune `colors.toml` without guilt.

## Credits / legal-ish

- Visual inspiration and reference art from **Konami** / **WayForward**’s
  *Contra: Operation Galuga* branding and marketing (including Steam library
  hero / logo assets). **Not affiliated with, endorsed by, or sponsored by
  Konami or WayForward.** Just public pixels arranged into an Omarchy theme —
  no money, no official product.
- If Konami or WayForward hates this existing, they can say so and I’ll deal
  with the repo accordingly.

## License

Do whatever you want with this theme pack unless Konami, WayForward (or the
law) says otherwise. Fork it, recolor it, ship it in a rice. No warranty —
it’s wallpaper and hex codes.
