# FlightCard Generator

Desktop application (Python 3.10+ / PyQt6) that generates, previews and prints a
**flight card** (Rocketry France / Tripoli format) from **OpenRocket (`.ork`)** or
**RockSim (`.rkt`)** simulations. Windows, macOS, Linux.

## Quick start

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate     macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python main.py                      # or: python main.py my_rocket.ork
```

Sample files are provided in `samples/` (they can be regenerated with
`python tools/make_samples.py`).

## Features

- Import by drag and drop or *File › Open*: `.ork` (ZIP, GZIP or raw XML), `.rkt`,
  and saved `.xml` cards.
- Choice of the simulation when the file contains several of them (and *Choose another
  simulation* afterwards, Ctrl+R).
- Extraction: name, length, diameter, lift-off mass, CG, CP, static margin, motors
  (stages / cluster), impulse, recovery, conditions, results, events, warnings,
  altitude / speed curve.
- All the fields can be modified; total impulse, Level, average thrust, thrust-to-weight
  ratio and static margin are recalculated as long as they have not been modified by hand.
- Flyer profile, history of the launch sites and association logo saved in the standard data
  folder of the operating system (`settings.json`).
- Interface in FR / EN / ES / IT, detection of the system language, language change without
  restart; the print language is independent.
- Live preview, print preview, printing, PDF export; page 1 = flight card,
  page 2 (optional) = detailed appendix with graph.
- Help › User manual: opens the PDF of the active language in the PDF reader of the system.

## Project structure

```
FlightCardGenerator/
├── main.py                     # launcher
├── requirements.txt
├── README.md
├── flightcard/
│   ├── app.py
│   ├── core/                   # business logic, no interface
│   │   ├── models.py           # dataclasses filled by the parsers
│   │   ├── card.py             # definition of the fields + FlightCard model
│   │   ├── mapping.py          # simulation → fields, automatic calculations
│   │   └── rocketry.py         # impulse classes, Tripoli levels, thrust-to-weight
│   ├── parsers/                # .ork / .rkt reading
│   │   ├── xmlutil.py  openrocket.py  rocksim.py
│   ├── i18n/                   # catalog.py (FR/EN/ES/IT) + LanguageManager
│   ├── storage/                # paths.py, settings.py (JSON), card_xml.py (XML cards)
│   ├── printing/renderer.py    # QPainter rendering: preview, printing, PDF
│   ├── ui/                     # main_window.py, field_editors.py, widgets.py
│   └── resources/
│       ├── manuals/manual_{fr,en,es,it}.pdf
│       └── icons/app.png
├── packaging/windows/
│   ├── build_windows.bat       # builds the .exe + portable zip + installer
│   ├── FlightCard_win.spec     # PyInstaller specification (icon, version information)
│   └── FlightCard.iss          # Inno Setup installer script
├── packaging/macos/
│   ├── build_macos.sh          # builds the .app + .dmg (signature, notarization)
│   ├── FlightCard.spec         # PyInstaller specification (Info.plist, file types)
│   └── entitlements.plist      # entitlements for the hardened runtime
├── tools/
│   ├── build_resources.py      # regenerates the PDF manuals + icon
│   ├── manual_content.py       # text of the manuals
│   └── make_samples.py         # sample files
├── samples/                    # demo_phenix.ork, demo_vega.rkt
└── tests/test_core.py          # python -m unittest discover -s tests
```

## Technical notes

- **OpenRocket**: the mass, CG, CP and stability come from the recorded flight data
  (values at lift-off / when leaving the launch rail). If the file was saved without
  detailed data, the application tells you and these fields have to be filled in by hand.
  The total impulse is integrated from the thrust curve when the sampling allows it.
- **RockSim**: the format is not publicly documented; the reader is tolerant (internal units
  mm, g, mm/s). Check the imported values.
- The XML files are read with `defusedxml` (protection against malicious entities) and the
  uncompressed size of the `.ork` archives is limited.
- Paths are handled with `pathlib` and `QStandardPaths`; fonts fall back from
  Arial → Helvetica → Liberation Sans → DejaVu Sans → Segoe UI.
- To add a language: add a column to each entry of `i18n/catalog.py` and the code
  in `LANGUAGES`; the tests report any missing translation.

## Building on macOS (.app + .dmg)

To be run **on a Mac** (macOS 12 or later, Python 3.10+ from python.org or Homebrew,
Command Line Tools: `xcode-select --install`):

```bash
chmod +x packaging/macos/build_macos.sh
./packaging/macos/build_macos.sh                 # architecture of the Mac, ad hoc signature
```

Result: `dist/FlightCard.app` and `dist/FlightCard-<version>-<arch>.dmg`.

| Option | Effect |
|---|---|
| `--arch arm64 \| x86_64 \| universal2` | target architecture (universal2: universal Python and Qt required) |
| `--sign "Developer ID Application: Name (TEAMID)"` | signature with the "hardened runtime" |
| `--notarize PROFILE` | Apple notarization + stapling of the ticket (after `xcrun notarytool store-credentials PROFILE`) |
| `--no-dmg`, `--skip-tests`, `--clean`, `--python /path/python3` | variants |

The script creates its own virtual environment (`packaging/macos/.venv-build`), runs the
tests, generates the `.icns` icon, builds with `packaging/macos/FlightCard.spec`, signs, checks
the bundle and then creates the DMG. The bundle declares the `.ork`, `.rkt` and `.xml` types:
double-click or "Open with" in the Finder opens the file directly in the application.

Without an Apple certificate, the application starts on the Mac that built it; on another Mac,
right-click › Open the first time (or
`xattr -dr com.apple.quarantine /Applications/FlightCard.app`).

## Building on Windows (.exe, portable, installer)

On a Windows 10/11 PC with **64-bit** Python 3.10+ (python.org, "Add python.exe to PATH"
ticked), double-click on `packaging\windows\build_windows.bat`, or:

```bat
packaging\windows\build_windows.bat            :: options: /clean /skiptests /noinstaller /nopause /python PATH
```

Results in `dist\`:

- `FlightCard\FlightCard.exe`: the program (with its `_internal` folder);
- `FlightCard-<version>-win64-portable.zip`: portable version, to be unzipped anywhere;
- `FlightCard-Setup-<version>-win64.exe`: installer (Start menu, desktop icon,
  "Open with" for `.ork` / `.rkt`, uninstallation), if
  [Inno Setup 6](https://jrsoftware.org/isdl.php) is installed (`winget install JRSoftware.InnoSetup`).

Optional signature: set `FC_SIGN_PFX` and `FC_SIGN_PASS` (`.pfx` certificate, `signtool`
from the Windows SDK). Without a signature, SmartScreen asks for "More info › Run anyway"
at the first start.

## Linux executable (optional)

```bash
pip install pyinstaller
pyinstaller --name FlightCard --windowed --add-data "flightcard/resources:flightcard/resources" main.py
```

## Website

Documentation and more information about my altimeters and my rocketry projects: [Bear Altimeters](https://bear.altimeter.bdureau.com/)
