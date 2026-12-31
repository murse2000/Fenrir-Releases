# Fenrir

[한국어 · English](README.md) · [Windows x64 MSI](https://github.com/murse2000/Fenrir-Releases/releases/latest/download/Fenrir-Windows-x64.msi) · [릴리즈 / Releases](https://github.com/murse2000/Fenrir-Releases/releases/latest) · [한국어 안내서](docs/Fenrir-Guide.ko.md) · [English guide](docs/Fenrir-Guide.en.md)

**Fenrir is a schematic and PCB editor for Windows, built on KiCad 11.** Start with a circuit you drew, ask AI to review open pins, then inspect proposed moves and routes in the editor. Work on your own or edit with colleagues in real time. Review changes and compare the drawings before and after a request.

| Schematic editor | PCB editor |
| --- | --- |
| [![ECC83 amplifier schematic with input P1 and power connector P3](docs/images/ecc83-schematic.png)](docs/images/ecc83-schematic.png) | [![Routed ECC83 board showing the tube footprint and connectors](docs/images/ecc83-pcb.png)](docs/images/ecc83-pcb.png) |

These editor captures show the same [ECC83 demo](https://github.com/murse2000/Fenrir-Releases/releases/download/v0.1.321/Fenrir-0.1.321-source.zip). Open the images to trace the connection from power connector P3 to capacitor C1 across both views.

**[What’s new in v0.1.321](https://github.com/murse2000/Fenrir-Releases/releases/tag/v0.1.321)** · Fixed a size error that blocked long AI requests and short prompts to resume a design. Fenrir now fits recent conversation turns around the current request and editing restrictions. On v0.1.320, choose **Help → Check for Fenrir updates → Partial update**.

## Install on Windows x64

1. Save your work and close Fenrir and the personal collaboration server.
2. Download [Fenrir-Windows-x64.msi](https://github.com/murse2000/Fenrir-Releases/releases/latest/download/Fenrir-Windows-x64.msi) and run it. The installer uses the current Windows account and installs to `%LOCALAPPDATA%\Fenrir CAD`.
3. Open **Fenrir** from the Start menu. Keep design files outside the installation folder. To uninstall, open **Installed apps** in Windows.

The installer includes project templates, drawing sheets, symbol libraries, footprints, STEP models, and the parts importer. Install the Codex or OpenCode CLI separately if you want to use its AI features. For a team deployment, use the separate server ZIP and [server guide](https://github.com/murse2000/Fenrir-Releases/releases/download/v0.1.321/Fenrir-0.1.321-source.zip).

If the Windows Documents folder is unavailable, Fenrir uses `%LOCALAPPDATA%\Fenrir\UserData\11.0` for projects and libraries during that session. Existing files stay in place. After access returns, open projects created there directly.

## Start with a circuit you drew

Example request · “Keep the existing components and USB traces. Separate unconnected power pins from intentional no-connects and list what I should check before making any edits.”

1. **Hand off a design.** Save the schematic and PCB, open both editors and specify what to inspect in AI Design Chat. Review your prompt and attachments before sending them to the selected service.
2. **Protect manual work.** Enable review in a personal project, protect existing parts and wiring, and approve selected rows in a batch. Press Esc during a move or routing preview to request a stop.
3. **Compare alternatives.** Try placement by function and routing on a separate copy of the saved design. Overlay drawings and compare results from electrical rule checks (ERC) and design rule checks (DRC).
4. **Undo selectively.** Save your edits first. When undoing AI changes, Fenrir restores recorded items in a separate copy only if they still match the post-request state. Later edits and the original project stay intact.

## Design tools and quality checks

Press **Ctrl+Shift+Space** in the project window or a connected editor to open AI design chat. To remap it, find **Open AI design chat** under **Preferences → Preferences… → Hotkeys**. Press **Ctrl+K** in chat to search **Design tools**. Choose **Resume design** to review your edits or open the design requirements table to check extracted values and sources.

[![Design Tools showing recommended work, saved checks and independent copy actions](docs/images/design-tools.png)](docs/images/design-tools.png)

Open **Quality check**, filter by grade or cause, then double-click a finding with coordinates to locate it in the editor. All 33 pins, 15 placements and 9 routed nets are complete in this demo, yet 36 findings need review and 23 remain unverified. When candidates exist, select dangling no-connect marker cleanup, PCB optimization or both and compare the resulting copy.

[![Quality dashboard showing complete design progress with review and unverified findings](docs/images/quality-dashboard.png)](docs/images/quality-dashboard.png)

## Language and preferences

In **Preferences → Preferences… → Fenrir**, keep the system default or choose from **45 languages and regional variants**. Some interface text is machine-translated. External service responses and parts of reports remain in their original language.

Configure AI connections and window layout restoration on the same page. AI connection settings appear when the project manager is open. Click **OK** in the main Preferences dialog to apply changes. Open **Settings** in AI design chat for project rules, skills and **Follow AI activity**.

## Parts and libraries

Press **Ctrl+Shift+J** in either editor or choose **Fenrir Live → Find components**. Search by manufacturer part number or JLCPCB/LCSC code. Filters apply to the current page. **Add Library** uses the KicadPartsCollectors importer to convert available EasyEDA models and register symbols and footprints in FenrirParts. An existing C-number is reused. If components are missing, open **Library**. The [English guide](docs/Fenrir-Guide.en.md) explains how to distinguish a broken link from a missing file and how to back up your library tables.

If a part is missing locally, AI can use `search_catalog_parts` and `import_catalog_part`. Search terms and part numbers are sent to external services. Placement and routing can continue once the pins, pads and nets are identified.

<details>
<summary>Optional JLCPCB API setup</summary>

Public search works without credentials. To use the detailed API, run `bin\parts\fenrir-parts.exe configure "JLCPARTS.zip"` in the installation directory. It reads only `JLCPCB_APP_ID`, `JLCPCB_ACCESS_KEY` and `JLCPCB_SECRET_KEY` from `.env.local` at the ZIP root. After a successful query, it saves them under `Fenrir/JLCPCB` in Windows Credential Manager for the current user. Remove that entry to delete the credentials.

</details>

## What has been tested

On Windows, we selected all 45 languages and regional variants in v0.1.317 and checked the AI design chat menu label after each switch. Individual translations have not all been reviewed by a person.

Compare design inputs with datasheets, STM32CubeMX pin assignments and ngspice results. Text extraction from PDFs requires `pdftotext`. Live DigiKey pricing requires API credentials. Even at 100% routing progress, review component ratings, EMC, mechanical clearances and manufacturing requirements separately.

Earlier tests with existing logins, multiple editors and a local team server on one Windows PC covered a resistor added by Codex and PCB routing by OpenCode Go. An initial coordinate error led to a server option for fixing diagonal endpoints. On a fresh ECC83 copy, the C1-to-P3 routing request selected that option and coordinates matched in both saved designs. A chat-history test interrupted the session, so restart and undo were checked in a separate MCP session. First-time login and sustained collaboration across PCs still need verification.

## Updates

Fenrir checks for updates at startup at most once a day. To check manually, use **Help → Check for Fenrir updates**. On v0.1.317 or earlier, install the latest MSI once to enable partial updates.

For subsequent releases, review the changes and remaining download size, then choose the application and stock libraries independently. Request the same update again to resume a partial download. Save your work and close Fenrir windows and any servers you started manually before applying changes. The updater authenticates the file list through Ed25519-signed metadata and checks each changed file against its SHA-256 digest. It restores the previous files if replacement or startup checks fail. If a partial update is unavailable, it asks before using the full MSI.

## Source and licenses

For the corresponding source and build scripts, download **Fenrir-&lt;version&gt;-source.zip** from the [release assets](https://github.com/murse2000/Fenrir-Releases/releases). GitHub’s automatically generated archives contain the release repository documentation only. The source archive includes KiCad license and attribution files under `kicad/` and the source for the AGPL-3.0 EasyEDA converter under `dependency-sources/`. The installation folder contains a `licenses` directory with attribution and license information for the bundled libraries.

[Download the v0.1.321 source ZIP](https://github.com/murse2000/Fenrir-Releases/releases/download/v0.1.321/Fenrir-0.1.321-source.zip)
