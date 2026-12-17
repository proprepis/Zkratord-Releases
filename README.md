# Zkratord Releases

Official public Windows binary releases of Zkratord. This repository intentionally contains no application source code or private vocabulary data.

## Download

Download [Zkratord v2.9.0](https://github.com/proprepis/Zkratord-Releases/releases/tag/v2.9.0).

- **New installation:** [Download the full Windows ZIP](https://github.com/proprepis/Zkratord-Releases/releases/download/v2.9.0/Zkratord-v2.9.0-windows.zip). Extract it into an empty location and run `Zkratord Launcher.exe`. Do not unpack this ZIP over your working copy: it contains blank templates.
- **Existing installation:** [Download the update-only ZIP](https://github.com/proprepis/Zkratord-Releases/releases/download/v2.9.0/Zkratord-v2.9.0-windows-update-only.zip). Quit Zkratord, including the tray icon, and back up your installation. Extract into the parent of your existing `Zkratord` folder, allowing replacement of application files. If you renamed the folder, extract elsewhere first and copy the contents into it. This update leaves settings, vocabularies and scripts untouched.

## What's new in 2.9.0

Unified now finishes the previous word before switching to chords, including pending capitalization and abbreviations. The vocabulary editor adds **Test abbreviation** and **Undo**. The Launcher shows Unified by default; standalone Zkrat and Database controls remain available in Settings.

The corner dot is green when ready, red when disarmed, and amber during recovery/loading. Minimize the Launcher to its icon by the Windows clock; a red circled cross indicates that Unified is not armed.

Unified uses a single Start/Stop button. Prepared texts are under **List of abbreviations → Texts**. Script Player is off by default: enable it with **Enable Script Player (F7)** in that tab, then press **F7** in your text editor while Unified is running. The choice saves and applies immediately.

On first launch, choose the interface language, built-in autocorrections, and automatic sentence capitalization. The optional English/Czech beginner guide leads to creating a first short form and can be reopened later from Files.

## Included autocorrections and empty templates

The public package contains two optional built-in autocorrection vocabularies:

- `_Zkratord/Slovníky/data_CZ.csv`
- `_Zkratord/Slovníky/data_ENG.csv`

The following editable templates intentionally remain empty:

- `_Zkratord/data.csv`
- `_Zkratord/Data_secondary.csv`
- `_Zkratord/Data/data.txt`
- `_Zkratord/Data/koncovky.txt`

Add your own abbreviations and chord data through Launcher, or select your existing libraries through Files > Libraries. Keep the extracted folder writable.

## Package contents

The complete ZIP includes `Zkratord Launcher.exe` at the top level. Unified, Zkrat, Database, portable configuration, both built-in autocorrection vocabularies, empty editable templates, an empty `Scripts` folder, manuals, and SHA-256 checksums are kept in `_Zkratord`.

## Integrity

Use the release's `SHA256SUMS.txt` to check the downloaded ZIP. The copy inside `_Zkratord` lists the checksums of the executables.
