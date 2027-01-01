<p><img src="media/logo.svg" width="72" alt="AL Toolkit logo"></p>

# AL Toolkit

Building, structure, road and bridge drawings, schedules and PDF sets for Autodesk's full drawing program, 2023 to 2027, on Windows 10 or 11 (not its LT edition, not Mac). It was called TK Toolkit until version 0.14; the old commands still work.

> **This is a beta.** AL Toolkit is built for CAD versions 2023 to 2027, but it has not been tested inside a real CAD program yet. Its calculations and drawings are tested outside it. Try it on a copy of your drawing first, and have an engineer check what it draws.

## Download

**[Download the latest version (Windows zip)](https://www.datumly.app/plugins/al/latest)**

Full instructions, films, the tool list and help: **https://www.datumly.app/plugins/al**

The zip is also on the [Releases page](https://github.com/socialmohansingh/al-toolkit-download/releases).

## See it work

<p><img src="media/step-beam-3.webp" alt="ALBEAM: beam B1 drawn from the plan, with the command line"></p>

| | |
|---|---|
| <img src="media/fig-beam.webp" alt="Beam elevation and sections (ALBEAM)"> | <img src="media/fig-facade-Modern-1.webp" alt="Front elevation (ALELEVATION)"> |
| `ALBEAM` beam elevation and sections | `ALELEVATION` front elevation from the plan |
| <img src="media/fig-steel-endplate.webp" alt="Steel end plate connection (ALSTEEL)"> | <img src="media/fig-model-3d.webp" alt="3D model and IFC (AL3D, ALIFC)"> |
| `ALSTEEL` steel end plate, IS 800 checks | `AL3D` / `ALIFC` 3D model and IFC4 export |
| <img src="media/fig-next-road.webp" alt="Road centre line (ALROAD)"> | <img src="media/fig-next-culvert.webp" alt="Slab culvert section (ALCULVERT)"> |
| `ALROAD` road centre line (preview) | `ALCULVERT` slab culvert (preview) |

These are the plugin's own output, drawn outside a CAD program. Narrated films, a picture guide for each command and a gallery are on the [download page](https://www.datumly.app/plugins/al).

## New in 0.16.0

- `ALQUICK`: one letter, then a click. W is a window, D a door, S stairs, C a column; K names a kitchen, B a bedroom and so on; X takes away.
- Doors and windows follow the usual practice: the plan shows only the mark (D1, W1, V1), and the opening schedule says the size and how many. `ALOPENLIST` draws the schedule and keeps it up to date.
- The sizes of doors and windows are hidden on the plan at first, because the schedule gives them. `ALOPENSIZE` shows or hides them.
- The page of the toolkit is now www.datumly.app/plugins/al. The old address still works.

## New in 0.15.0

- **A new name:** TK Toolkit is now **AL Toolkit**, and every command starts with AL: `ALGRID`, `ALWALL`, `ALBEAM`; `ALMENU` lists them all. The old TK commands still work, and your licence, settings, short names, layers and drawings stay as they are.
- 23 new tools. Roads: centre line, long section, cross-section, pavement, sections with earthwork. Bridges: slab and box culvert, abutment, pier, T-beam deck. Tunnels: shape, support, portal. They draw the sizes you type and never design; no engineer of each field has checked them yet.
- Hill sites: site plan, ground section, retaining wall, breast wall, stepped footing, drain (`ALSITEPLAN`, `ALGROUND`, `ALRETAIN`, `ALBREAST`, `ALSTEPFOOT`, `ALDRAIN`). Also joints in slabs and walls (`ALSLABJOINT`).
- `ALHOUSE` makes a first layout of a house from the plot and the rooms: plans, four side views, building rules and a rough cost. It is a concept to talk about, not a design.
- Columns and walls on a grid: `ALGRID` asks for both. `ALGRIDCOL` puts a column on every free crossing; `ALGRIDWALL` draws walls along the outside lines or all of them, from column to column.

Since 0.12.1 the 2027 version was added too (0.13.0), and a check before `AL3D` and `ALIFC` that says what the drawing still needs, with a plan of its own for every floor (0.14.0). [Notes of every version](https://www.datumly.app/plugins/al#updates).

## Install

1. Extract the whole zip to a folder.
2. Close your CAD program.
3. Double-click `install.bat`. If Windows shows "Windows protected your PC", choose More info > Run anyway.
4. Start your CAD program. If it asks whether to load TKToolkit.dll, choose Always Load. The command line shows "AL Toolkit 0.16.0 loaded". Type `ALMENU` for the list of tools.

A 7-day free trial starts on first use. Then:

- **6 months free with Gossip Buzz** (get the app on [Google Play](https://play.google.com/store/apps/details?id=com.gosip.mobile) or the [App Store](https://apps.apple.com/us/app/gossip-buzz/id6762441871)): `ALLICENSE` > Gossip, type the phone number of your Gossip Buzz account and the code that arrives in the app (or get the key at https://www.datumly.app/plugins/al). Once per phone number and per PC.
- **Buy**: https://www.datumly.app/plugins/al (sign in to Datumly, USD 49 a year, half price once you connect Gossip Buzz; the key is emailed).
- **Request**: `ALLICENSE` > Request, or the form at https://www.datumly.app/plugins/al.
- **Activate a key**: `ALLICENSE` > Activate, your phone number and the key. One licence is one person on one PC.

## Updates

From 0.5.0 you never need to reinstall. Your CAD program looks for a new version once a day and tells you when one is ready. Type `ALUPGRADE` (`TKUPGRADE` before 0.15) to read what is new and install it, then restart your CAD program. If you have 0.4.0 or older, install the latest zip by hand once.

## Shortcuts and guide

- Every command and its short name on one A4 page: [AL-Toolkit-shortcuts.pdf](media/AL-Toolkit-shortcuts.pdf)
- [AL-Toolkit-User-Guide.pdf](AL-Toolkit-User-Guide.pdf) explains every tool. It is also inside the zip.

<p><img src="media/AL-Toolkit-shortcuts.webp" alt="AL Toolkit shortcut sheet"></p>

## Help and community

- **Report a problem or suggest an idea:** [open an issue](https://github.com/socialmohansingh/al-toolkit-download/issues/new/choose). In your CAD program, `ALHELP` > Issue opens it with your versions filled in. Never post a licence key.
- **Talk with other users and with us:** the AL Toolkit community in the Gossip Buzz app ([Google Play](https://play.google.com/store/apps/details?id=com.gosip.mobile), [App Store](https://apps.apple.com/us/app/gossip-buzz/id6762441871)); details at https://www.datumly.app/plugins/al#gossip.
- **Licences:** https://www.datumly.app/plugins/al#licence

## Check your download

AL-Toolkit-0.15.0-Windows.zip, SHA-256 `38077096720853f89b12dba6d649e2453450cfe58bb13d24d878e402c9766b42`

AL Toolkit is an independent product of Datumly, not made or endorsed by Autodesk.
