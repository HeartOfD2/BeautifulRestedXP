# BeautifulRestedXP

<p align="center"><img src="docs/logo.png" alt="BeautifulRestedXP logo" width="160"></p>

A skin for **World of Warcraft: Forever** (formerly *EUI RestedXP Skin*). It gives the RestedXP guide window a
modern, flat look. On request it also brings an arrow that always points at the next waypoint, along the route planned by
ShortestPathForever or PathLab. It brings its
own options window, themes, fonts and accent colours; with EllesmereUI it can follow EllesmereUI's accent colour and
font live.

> **Unofficial.** This addon is not affiliated with or endorsed by RestedXP or EllesmereUI.
> RestedXP is required, EllesmereUI is optional; both are installed separately. No code, graphics or fonts from either
> addon are included.

> **Also bundled in BeautifulSkins.** This RestedXP skin is part of **[BeautifulSkins](https://www.curseforge.com/wow/addons/beautifulskins)**,
> which brings the same look to Attune, GearQuest Forever, SkillUp Forever, Whisper Messenger and Waypoint UI as well.
> If you use more than just RestedXP, install BeautifulSkins instead: it contains everything in this addon, and with both
> installed BeautifulRestedXP steps back. BeautifulRestedXP (formerly EUI RestedXP Skin) stays here for everyone who only
> wants the RestedXP skin.

![guide window](docs/screenshots/01-guide-window.png)

![target list](docs/screenshots/02-target-list.png)

![dotted route](docs/screenshots/03-dotted-route.png)

![arrow styles](docs/screenshots/04-arrow-styles.png)

![arrow ring](docs/screenshots/05-arrow-ring.png)

![arrow transport](docs/screenshots/06-arrow-transport.png)

![options guide](docs/screenshots/07-options-guide.png)

![options targets](docs/screenshots/08-options-targets.png)

![options arrow](docs/screenshots/09-options-arrow.png)

![themes](docs/screenshots/10-themes.png)

![theme editor](docs/screenshots/11-theme-editor.png)

## Requirements

| Addon | Needed | Download |
|---|---|---|
| RestedXP Guides | required | [CurseForge](https://www.curseforge.com/wow/addons/restedxp-guide) |
| EllesmereUI | optional (look, accent and font follow it) | [CurseForge](https://www.curseforge.com/wow/addons/ellesmereui) |
| ShortestPathForever | optional (route and transports for the arrow, Journey and compass skin) | [CurseForge](https://www.curseforge.com/wow/addons/shortest-path-forever) |
| PathLab | optional (route and transports for the arrow; choose between the two in the options) | [CurseForge](https://www.curseforge.com/wow/addons/pathlab) |

BeautifulRestedXP is the RestedXP part of **BeautifulSkins** (skins for Attune, RestedXP, GearQuest and more). If
you have BeautifulSkins installed, you do not need this addon; with both installed, BeautifulRestedXP steps back.
Settings of EUI RestedXP Skin are taken over on the first start. The package holds a small `EUI_RestedXP_Skin` folder that only carries them over; you may delete it afterwards.
Without ShortestPathForever and PathLab the arrow points in a straight line to the step target.

## Features

- **Guide window** in the EllesmereUI style: header with step counter, progress bar and step buttons, current step
  with goals and counters, list of upcoming steps (the mouse wheel scrolls through the whole guide).
- **Colours:** follows the EllesmereUI accent colour; own accent, window and progress colours are optional;
  fonts from EllesmereUI or the game.
- **Item and target boxes** are pinned to an edge of the window. Drag a box to move it along the edge or to another
  edge; an accent line shows where it will dock. They stay usable in combat.
- **Navigation arrow** (off by default, `/bnav setup` switches it on) in four styles with distance, ETA and target name; states for travelling, transport
  (flight path, boat, zeppelin, lift, tram, portal, teleport) and arrival.
- **ShortestPathForever's Journey and compass** in the EllesmereUI look: the Journey section of the objective
  tracker matches the EllesmereUI quest tracker (accent header with a thin line, its fonts and colours, a dark
  panel behind it, the current step in the accent colour); the compass gets accent ticks, centre mark and
  walking marks, the EllesmereUI font and the window colour behind the band.
- **Target list** under the arrow: every place of the guide's step, your tracked quests and the targets of other addons,
  each with its distance. A click makes one lead, "Automatic" gives the lead back to the guide.
- **Target switch:** one button, key bindings or `/bnav target` go back and forth between the guide's target and your own.
  Shift-left-click on the arrow goes round all targets of the list; its tooltip names the next one.
- **Thirteen themes** with a gallery and a theme editor for your own themes (live contrast check, export and import).
- Optional: hide the window in combat and/or in instances, block RestedXP's guide window v2.
- English and German.

## Usage

All settings are in the options window of BeautifulRestedXP. Open them with `/brxp`, with a right-click on the cog in
the guide header, from the minimap button or from the addon compartment. Under General > Appearance you choose the theme (Midnight,
Frost, Light, Parchment ...), the font and the accent colour; the theme editor makes your own.

| Command | Effect |
|---|---|
| `/brxp` | open the options |
| `/bnav` | open the options of the arrow |
| `/bnav setup` | skins only, or the navigation arrow too |
| `/bnav list` | open the target list |
| `/bnav lock` / `unlock` | lock or unlock the arrow for dragging |
| `/bnav debug` | print what the arrow shows and why, for bug reports |
| `/brxp probe` | print diagnostic information for bug reports |
| `/bnav spf` | show whether the Journey and compass skin found ShortestPathForever's frames |

"Restyle RestedXP" off gives you RestedXP's own look back; "Reset to defaults" restores every value the skin
changed in RestedXP and ShortestPathForever.

## Installation

Install from CurseForge, or copy the folders `BeautifulRestedXP`, `BeautifulRestedXP_Skin`, `BeautifulRestedXP_Navigation` and
`EUI_RestedXP_Skin` (settings transfer) into
`World of Warcraft/_forever_/Interface/AddOns/` (the folder names must stay exactly as they are).

## Support

Bug reports and ideas: [GitHub Issues](https://github.com/HeartOfD2/BeautifulRestedXP/issues). Please include the
output of `/brxp probe` and the full Lua error text.

## Licence

MIT, see [LICENSE](LICENSE). RestedXP, EllesmereUI, ShortestPathForever and PathLab belong to their respective authors.
