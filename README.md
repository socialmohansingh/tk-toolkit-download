<p><img src="media/logo.svg" width="72" alt="TK Toolkit logo"></p>

# TK Toolkit for AutoCAD

Drafting, structure, schedule and output tools for full AutoCAD 2023, 2024, 2025 and 2026 on Windows 10 or 11 (not AutoCAD LT, not Mac).

## Download

**[Download the latest version (Windows zip)](https://www.datumly.app/plugins/tk/latest)**

Full instructions, the tool list and help: **https://www.datumly.app/plugins/tk**

Every version is also on the [Releases page](https://github.com/socialmohansingh/tk-toolkit-download/releases).

## See it work

Demo clips, a picture guide for each command, a gallery of every drawing and the full command list: **https://www.datumly.app/plugins/tk**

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
4. Start AutoCAD. If it asks whether to load TKToolkit.dll, choose Always Load. The command line shows "TK Toolkit 0.12.1 loaded". Type `TK` for the list of tools.

A 7-day free trial starts on first use. Then:

- **6 months free with Gossip Buzz** (get the app on [Google Play](https://play.google.com/store/apps/details?id=com.gosip.mobile) or the [App Store](https://apps.apple.com/us/app/gossip-buzz/id6762441871)): `TKLICENSE` > Gossip, type the phone number of your Gossip Buzz account and the code that arrives in the app (or get the key at https://www.datumly.app/plugins/tk). Once per phone number and per PC.
- **Buy**: https://www.datumly.app/plugins/tk (sign in to Datumly, USD 49 a year, half price once you connect Gossip Buzz; the key is emailed).
- **Request**: `TKLICENSE` > Request, or the form at https://www.datumly.app/plugins/tk.
- **Activate a key**: `TKLICENSE` > Activate, your phone number and the key. One licence is one person on one PC.

## New in 0.12.1

- **Fixed:** the AI (`TKCHAT` and `TKASK`) could not fill in bars and links, so the form always opened for them. "3-16 bottom, links 8@100" is now drawn as said. Bars the AI filled in are marked "from ai", and `TKVALIDATE` asks you to confirm them.
- The AI chat knows each member's concrete, formwork and steel: ask "how much steel is in B1?".
- Attachments are pictures and CSV or text files, up to 6 pictures a message. 0.12.0 also offered PDF files, but the AI cannot read them: attach a screenshot of the page.
- The chat says when a tool changed nothing, very long conversations keep working, and a second recording is no longer cut short.

## 0.12.0

- **AI chat beside the drawing** (`TKCHAT`, or `TKCT`): talk, type or attach a sketch, and TK draws and changes things as you go, using its own tools ("beam on grid 2, 230 x 450, two spans", then "make B1 300 deep"). One Undo takes back each answer; each drawing keeps its own conversation on your PC.
- **Speak** instead of typing (English or Nepali), and **attach** pictures or CSV files.
- Paid from your firm's AI calls, then your Datumly AI credits, **by the size of each message**: a short question costs about 1 credit, long replies, long conversations and big attachments more. Every answer shows what it cost and what is left. AI works through your Datumly account (`TKSEND` > Connect).

## 0.11.2

- **Fixed:** `TKDIM`'s dimension strings ran through the grid bubbles. They now sit inside the bubbles, or beyond them when the bubbles are close; `TKGRID` leaves room for three strings.
- The full demo on the [download page](https://www.datumly.app/plugins/tk#demos) now walks through every tool in drawing order (about four minutes, narrated), with new clips for `TKDIM` and `TKASK`.
- The user guide puts the drawing first: the tools, your drawing's unit, plans, elevations, structure, details, schedules and sheets, then install and licence.

## 0.11.1

- **Fixed:** in feet-and-inch drawings, `TKCOL` and `TKFOOTING` offered a 300" column by default; they now offer the same size in the drawing's unit.
- In a feet-and-inch drawing, sizes are always typed and shown in feet and inches (a bare number is inches); units can still be typed (900mm, 3'6").
- If TK's prompts are in another language and show as boxes, a line in English on loading says how to switch back.

## 0.11.0: right sizes in feet-and-inch drawings, AI that asks

- **Fixed:** in feet-and-inch (and metre) drawings, text and dimensions came out far too large and piled on top of each other. Text now follows each drawing's unit, dimensions show feet and inches (8'-9 1/2"), and your drawing's own dimension style is used when it has one.
- **Fixed:** m², °, Ø and dashes showed as "?" in the usual SHX fonts.
- `TKDIM`: a piece narrower than its text (a 1'-2" pier between windows) gets its text lifted clear of its neighbours.
- `TKGRID` takes spacings with units (13'6", 4m) and offers a feet-and-inch grid in inch drawings.
- `TKASK` asks for anything still needed before the form opens; `TKSMARTDRAW` > Explain puts the drawing check in plain words; `TKBOQ` writes specification-style descriptions with AI.

If an earlier version drew oversized dimensions in your drawing, erase them (layer TK-DIM) before running `TKDIM` again: it skips pieces that are already dimensioned.

## 0.10.0: Ask AI

`TKASK`: say what to draw in plain words ("beam B3 230 x 450, spans 4.2 and 3.6 m, M25"); the right tool opens with its form filled in. Check every value and press OK. AI works through your Datumly account: each request uses your firm's AI calls for the month, or your Datumly AI credits. `TKVALIDATE` marks AI-filled values until you confirm them.

## 0.9.1: AutoCAD 2023

The same download now works in AutoCAD 2023, 2024, 2025 and 2026.

## 0.9.0: Send to Datumly

`TKSEND` puts the PDFs TKPLOT made into a Datumly project as drawings, the bar bending schedule and BOQ as files, and the BOQ lines into the project's draft BOQ. `TKSEND` > Connect links the PC with a code you allow on www.datumly.app (no password in AutoCAD).

## 0.8.2: six months with Gossip Buzz, free for Datumly firms

Gossip Buzz now gives six months free. Members of active Datumly firms who also use Gossip Buzz get TK Toolkit free. The page moved to https://www.datumly.app/plugins/tk (the old address still works).

## 0.8.1: help and community

`TKHELP` opens the problem form here with your TK Toolkit, AutoCAD and Windows versions filled in, or the community.

## 0.8.0: free with Gossip Buzz, buy, request

One licence is one person (a phone number) on one PC. `TKLICENSE` > Gossip gives Gossip Buzz users free time; Buy and Request are one click away.

## 0.7.0: change drawings, find tools, shortcuts

- **TKEDIT**: pick a beam, column, slab, stair, foundation, detail, joint, junction or steel connection the toolkit drew; its form opens with the values it was drawn with, and OK redraws it in the same place.
- **Ctrl+Shift+T** (TKFIND) finds a tool by name or by what it does.
- **TKKEYS**: your own keyboard shortcuts, or 15 suggested ones. AutoCAD's own keys are never taken.

<p><img src="media/step-edit-3.webp" alt="TKEDIT: beam B1 redrawn in place, deeper"></p>

## Quick forms (0.6.0)

TKBEAM, TKCOL > Detail, TKSLAB, TKSTAIR, TKFOOT, TKDETAIL, TKSTEEL and TKELEVATION show all their questions on one form: Enter or Tab moves on, Ctrl+Enter is OK, every value is checked as you type (sizes in mm, cm, m or ft-in; bars like 3-16 or 3T16; spacings like 10@150), and grades, bars and steel sections autocomplete. "Command line" still asks one question at a time.

## Updates

From 0.5.0 you never need to reinstall. AutoCAD looks for a new version once a day and tells you when one is ready. Type `TKUPGRADE` to read what is new and install it, then restart AutoCAD.

If you have 0.4.0 or older, install the latest zip by hand once. 0.5.0 and 0.6.0 update themselves with TKUPGRADE.

## Help and community

- **Report a problem or suggest an idea:** [open an issue](https://github.com/socialmohansingh/tk-toolkit-download/issues/new/choose). In AutoCAD, `TKHELP` > Issue opens it with your versions filled in. Never post a licence key.
- **Talk with other users and with us:** the TK Toolkit community in the Gossip Buzz app ([Google Play](https://play.google.com/store/apps/details?id=com.gosip.mobile), [App Store](https://apps.apple.com/us/app/gossip-buzz/id6762441871)); details at https://www.datumly.app/plugins/tk#gossip.
- **Licences:** https://www.datumly.app/plugins/tk#licence

## Guide

[TK-Toolkit-User-Guide.pdf](TK-Toolkit-User-Guide.pdf) explains every tool. It is also inside the zip.

## Check your download

TK-Toolkit-0.12.1-Windows.zip, SHA-256 `91555e7f7f8f49868c907010e81c38dba588cc30387864d86d3c103c6471170d`
