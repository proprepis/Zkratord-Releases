# Zkratord Releases

Official public Windows binary releases of Zkratord. This repository intentionally contains no application source code or private vocabulary data.

## [Download Zkratord v2.9.1 for Windows](https://github.com/proprepis/Zkratord-Releases/releases/download/v2.9.1/Zkratord-v2.9.1-windows.zip)

Extract the **full ZIP** into a new writable folder and start **Zkratord Launcher.exe**. Keep the _Zkratord folder beside it. Do not unpack over a working installation. The files named *update-only* are for the built-in updater, not manual installation.

**Moving from 2.9.0 or earlier?** In your old Launcher choose **Files → Export complete setup**, then exit it, including its tray icon. Open the new Launcher and choose **Files → Import complete setup**. Keep the old folder until you have checked your libraries, shortcuts and Windows startup preference.

**Přechod z 2.9.0 a starších verzí:** Ve starém Zkratordu zvolte **Soubory → Exportovat kompletní nastavení**. Ukončete ho i v oznamovací oblasti. Celý ZIP rozbalte do **nové složky**. Spusťte **Zkratord Launcher.exe**, zvolte **Soubory → Importovat kompletní nastavení** a zkontrolujte slovníky, zkratky a spouštění s Windows. Starou složku zatím ponechte.

## Automatic updates / Automatické aktualizace

Zkratord now checks GitHub for signed updates at startup. Click the version number to see what's new, install now or on exit, turn off startup checks, or switch between installed versions. Local user data is backed up before switching. Versions share your current setup. Back up external files separately.

Zkratord nově podporuje automatické aktualizace. Kliknutím na číslo verze si můžete přečíst novinky, zvolit čas aktualizace, vypnout automatické kontroly nebo se vrátit k dříve nainstalované verzi. Verze sdílejí aktuální nastavení a slovníky. Před změnou se místní data zálohují. Externí soubory zálohujte zvlášť.

[Release notes / Podrobnosti o vydání](https://github.com/proprepis/Zkratord-Releases/releases/tag/v2.9.1)

## Using Zkratord

Unified now finishes the previous word before switching to chords, including pending capitalization and abbreviations. The vocabulary editor adds **Test abbreviation** and **Undo**. The Launcher shows Unified by default; standalone Zkrat and Database controls remain available in Settings.

The corner dot is green when ready, red when disarmed, and amber during recovery/loading. Minimize the Launcher to its icon by the Windows clock; a red circled cross indicates that Unified is not armed.

Unified uses a single Start/Stop button. Prepared texts are under **List of abbreviations → Texts**. Script Player is off by default: enable it with **Enable Script Player (F7)** in that tab, then press **F7** in your text editor while Unified is running. The choice saves and applies immediately.

On first launch, choose the interface language, built-in autocorrections, and automatic sentence capitalization. The optional English/Czech beginner guide leads to creating a first short form and can be reopened later from Files.

## Included autocorrections and empty templates

The public package contains two optional built-in autocorrection vocabularies:

- `_Zkratord/UserData/Slovníky/data_CZ.csv`
- `_Zkratord/UserData/Slovníky/data_ENG.csv`

The following editable templates intentionally remain empty:

- `_Zkratord/UserData/data.csv`
- `_Zkratord/UserData/Data_secondary.csv`
- `_Zkratord/UserData/Data/data.txt`
- `_Zkratord/UserData/Data/koncovky.txt`

Add your own abbreviations and chord data through Launcher, or select your existing libraries through Files > Libraries. Keep the extracted folder writable.

## Package contents

The top-level Launcher manages signed program files in `_Zkratord/Versions`. Settings, vocabulary files and prepared texts are kept separately in `_Zkratord/UserData`. Manuals are in `_Zkratord`.

## Integrity

Check your downloaded ZIP against `SHA256SUMS.txt`. A detached Ed25519 signature covers the exact bytes of that file. Zkratord also verifies signed update inventories against its built-in key. These are application signatures, not Windows Authenticode. Verify the public key fingerprint independently.

Public key SHA-256 (raw bytes): `95e57aa2a28691d2bf726ec3698893c5f6631e8a8925599afd4825ecb28ba03d`.
