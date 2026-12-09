# betterbird-omarchy

A [Betterbird](https://www.betterbird.eu/) / Thunderbird `userChrome.css`
theme that follows the active [Omarchy](https://omarchy.org/) theme's colors.

Started as a fork of [FluentBird](https://github.com/dannyking/fluentbird) by
Danny King (MIT), then reworked: the Microsoft Fluent look was swapped out for
[Tabler Icons](https://tabler.io/icons) (MIT), and the hardcoded palette was
replaced with colors read live from whatever Omarchy theme is applied.

![Betterbird with the theme applied, showing the folder pane, message list and
reading pane picking up the active Omarchy theme's colors](docs/screenshot.png)

## What follows the Omarchy theme

Regenerated on every `omarchy theme set` by the included hook:

- **Accent** — New Message button, selected-message bar and background tint,
  unread indicators, folder-tree and spaces-toolbar icons
- **Backgrounds** — the message list, folder pane, toolbars and window body
  are mapped to the theme's `background` / `dark_background` /
  `darker_background` / `lighter_background`, so the app matches a terminal
  running the same theme
- **Contrast** — the New Message button's text and icon flip between black and
  white automatically, computed from the accent's own OKLCH lightness, so a
  light accent doesn't end up with unreadable white text

Spam and Trash keep their own distinct colors on purpose, so they stay
scannable rather than blending into the accent.

## Install

Betterbird must have `toolkit.legacyUserProfileCustomizations.stylesheets` set
to `true` (Settings → General → Config Editor).

```bash
git clone <this repo> ~/code/betterbird-omarchy

# 1. Symlink chrome/ into your Betterbird profile. Find the profile with:
#      grep -A2 '\[Install' ~/.thunderbird/profiles.ini
ln -s ~/code/betterbird-omarchy/chrome \
      ~/.thunderbird/<your-profile>/chrome

# 2. Symlink the theme-sync hook into Omarchy.
ln -s ~/code/betterbird-omarchy/hooks/betterbird-theme-sync \
      ~/.config/omarchy/hooks/theme-set.d/betterbird-theme-sync

# 3. Generate chrome/omarchy-theme.css for the current theme, then restart.
~/.config/omarchy/hooks/theme-set.d/betterbird-theme-sync
```

The hook derives the theme directory from its own symlinked location, so
cloning somewhere other than `~/code` needs no edits. Set
`BETTERBIRD_CHROME_DIR` if you install it some other way.

### macOS (or anywhere without Omarchy)

With no Omarchy theme to follow, the sync script falls back to a fixed
palette checked into the repo, [`fixed-colors.toml`](fixed-colors.toml). It
uses the same keys as an Omarchy theme's `colors.toml`, so you can edit it by
hand or snapshot your current Omarchy theme into it from the Omarchy machine:

```bash
hooks/betterbird-theme-sync --save-fixed   # then commit and pull on the Mac
```

On the Mac (same `toolkit.legacyUserProfileCustomizations.stylesheets` pref):

```bash
git clone <this repo> ~/code/betterbird-omarchy

# 1. Symlink chrome/ into your Betterbird profile. Find the profile folder
#    under Help → Troubleshooting Information → Profile Folder. If it
#    already has a chrome/ folder, move that aside first.
ln -s ~/code/betterbird-omarchy/chrome "<your-profile-folder>/chrome"

# 2. Generate chrome/omarchy-theme.css from fixed-colors.toml, then restart.
~/code/betterbird-omarchy/hooks/betterbird-theme-sync
```

Re-run step 2 after pulling a new `fixed-colors.toml`. The palette's
background colours only apply in dark mode (light mode keeps the accent on
light surfaces), so set macOS, or Betterbird's own appearance setting, to
dark to match the Omarchy machine. The script sticks to the bash 3.2 and BSD tools macOS
ships with.

This theme is built for the Cards message layout — Settings → Layout with
`mail.threadpane.listview = 0` and `mail.threadpane.cardsview.rowcount = 2`.

## Keyboard shortcuts

Gmail-style single-key shortcuts come from the
[tbkeys-lite](https://addons.thunderbird.net/addon/tbkeys-lite/) add-on, not
the theme. Its bindings are kept in
[`addons/tbkeys-lite.json`](addons/tbkeys-lite.json) so every machine can use
the same set. tbkeys-lite can't read a file, so paste it into Add-ons
Manager → tbkeys-lite → Options → main window key bindings, and save.

| Key | Action |
| --- | --- |
| `j` / `k` | next / previous message |
| `o` | open message |
| `r` / `a` / `f` | reply / reply all / forward |
| `E` | archive |
| `#` | delete |
| `c` | new message |
| `u` | close message and refresh |

If you change the bindings in the add-on, copy them back into the file so
the other machines can pick them up.

## Notes

- **Restarting is required.** Gecko reads `userChrome.css` once at startup and
  has no supported way to hot-reload it, so unlike most Omarchy-themed apps
  this one doesn't recolor live — restart Betterbird after a theme change. The
  hook fires a notification as a reminder.
- **`chrome/Icons/tb-*.svg` change on theme switches.** A few icons are drawn
  through `list-style-image`, which can't pick up a CSS custom property for
  color, so the hook bakes the color into the files. They'll show as modified
  in `git status` after switching themes; that's expected.
- `chrome/omarchy-theme.css` is generated and gitignored.

## License

MIT — see [`LICENSE`](LICENSE).

This repo bundles two other MIT-licensed works, each with its own notice kept
alongside the files it covers:

| Component | Notice |
| --- | --- |
| [FluentBird](https://github.com/dannyking/fluentbird) by Danny King — the theme this forked from | [`chrome/LICENSE`](chrome/LICENSE) |
| [Tabler Icons](https://tabler.io/icons) by Paweł Kuna — the `chrome/Icons/tb-*.svg` set | [`chrome/Icons/LICENSE`](chrome/Icons/LICENSE) |

FluentBird's original README is kept at `chrome/README.md`.
