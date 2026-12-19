<p><img src="media/logo.svg" width="72" alt="TK Toolkit logo"></p>

# TK Toolkit for AutoCAD

Drafting, structure, schedule and output tools for full AutoCAD 2024, 2025 and 2026 on Windows 10 or 11 (not AutoCAD LT, not Mac).

## Download

**[Download the latest version (Windows zip)](https://www.datumly.app/tk/latest)**

Full instructions, the tool list and help: **https://www.datumly.app/tk**

Every version is also on the [Releases page](https://github.com/socialmohansingh/tk-toolkit-download/releases).

## See it work

Demo clips, a picture guide for each command, a gallery of every drawing and the full command list: **https://www.datumly.app/tk**

<p><img src="media/step-beam-3.webp" alt="TKBEAM: beam B1 drawn from the plan, with the command line"></p>

| | |
|---|---|
| <img src="media/fig-beam.webp" alt="Beam elevation and sections (TKBEAM)"> | <img src="media/fig-facade-Modern-1.webp" alt="Front elevation (TKELEVATION)"> |
| `TKBEAM` beam elevation and sections | `TKELEVATION` front elevation from the plan |
| <img src="media/fig-steel-endplate.webp" alt="Steel end plate connection (TKSTEEL)"> | <img src="media/fig-model-3d.webp" alt="3D model and IFC (TK3D, TKIFC)"> |
| `TKSTEEL` steel end plate, IS 800 checks | `TK3D` / `TKIFC` 3D model and IFC4 export |

These are the plugin's own output, drawn outside AutoCAD.

## Shortcut sheet

Every command and its short name on one A4 page: [TK-Toolkit-shortcuts.pdf](media/TK-Toolkit-shortcuts.pdf)

<p><img src="media/TK-Toolkit-shortcuts.webp" alt="TK Toolkit shortcut sheet"></p>

## Install

1. Extract the whole zip to a folder.
2. Close AutoCAD.
3. Double-click `install.bat`. If Windows shows "Windows protected your PC", choose More info > Run anyway.
4. Start AutoCAD. If it asks whether to load TKToolkit.dll, choose Always Load. The command line shows "TK Toolkit 0.6.0 loaded". Type `TK` for the list of tools.

A 7-day free trial starts on first use. To activate: `TKLICENSE` > Activate, then enter your phone number and licence key.

## New in 0.6.0: quick forms

TKBEAM, TKCOL > Detail, TKSLAB, TKSTAIR, TKFOOT, TKDETAIL, TKSTEEL and TKELEVATION show all their questions on one form: Enter or Tab moves on, Ctrl+Enter is OK, every value is checked as you type (sizes in mm, cm, m or ft-in; bars like 3-16 or 3T16; spacings like 10@150), and grades, bars and steel sections autocomplete. "Command line" still asks one question at a time.

## Updates

From 0.5.0 you never need to reinstall. AutoCAD looks for a new version once a day and tells you when one is ready. Type `TKUPGRADE` to read what is new and install it, then restart AutoCAD.

If you have 0.4.0 or older, install the latest zip by hand once. 0.5.0 updates itself to 0.6.0 with TKUPGRADE.

## Guide

[TK-Toolkit-User-Guide.pdf](TK-Toolkit-User-Guide.pdf) explains every tool. It is also inside the zip.

## Check your download

TK-Toolkit-0.6.0-Windows.zip, SHA-256 `28edec428fd04b7a91545e7b924fcbcf74f9a76bfa7e55b6344ad335bcd55166`
