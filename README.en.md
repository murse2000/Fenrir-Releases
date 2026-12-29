# Fenrir

[한국어](README.md) · [Library Manager guide](docs/Fenrir-Guide.en.md) · [Latest release](https://github.com/murse2000/Fenrir-Releases/releases/latest)

Fenrir is a Windows schematic and PCB editor based on KiCad 11. You can edit a design with teammates in real time, search for parts, and follow AI-assisted placement and routing in the editor.

## Install on Windows x64

1. Save your work and close Fenrir and the personal collaboration server.
2. Download [Fenrir-Windows-x64.msi](https://github.com/murse2000/Fenrir-Releases/releases/latest/download/Fenrir-Windows-x64.msi) and run it. The installer uses the current Windows account and installs to `%LOCALAPPDATA%\Fenrir CAD`.
3. Open **Fenrir** from the Start menu. Keep design files outside the installation folder.

The installer includes project templates, drawing sheets, symbol libraries, footprints, STEP models, and the parts importer. Install the Codex or OpenCode CLI separately if you want to use its AI features.

## Find a part or repair a library

Press **Ctrl+Shift+J** in either editor. Search by manufacturer part number or LCSC code. When a model is available, the importer can add it to your local FenrirParts library.

If components are missing, open **Libraries (라이브러리)**. The [English guide](docs/Fenrir-Guide.en.md) explains how to distinguish a broken link from a missing file and how to back up your library tables. Some Fenrir controls currently use Korean labels.

## Updates

Starting with version 0.1.303, Fenrir checks for updates at startup at most once a day. You can also check from the Help menu. Review the release notes and approve the download. Fenrir asks again before installation. It verifies the Ed25519 signature on the update metadata and the SHA-256 digest of the MSI. These checks are separate from Windows Authenticode.

## Source and licenses

For the corresponding source and build scripts, download **Fenrir-&lt;version&gt;-source.zip** from the [release assets](https://github.com/murse2000/Fenrir-Releases/releases). GitHub’s automatically generated archives contain the release repository documentation only.

The source archive includes KiCad license and attribution files under `kicad/` and the source for the AGPL-3.0 EasyEDA converter under `dependency-sources/`. The installation folder contains a `licenses` directory with attribution and license information for the bundled libraries.
