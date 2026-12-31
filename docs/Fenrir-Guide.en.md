# Fenrir 0.1.321 · AI design chat, schematic and PCB review

On v0.1.320, choose **Help → Check for Fenrir updates → [Partial update](#installation-and-updates)**. For a new installation or v0.1.317 and earlier, run [the Windows x64 installer](https://github.com/murse2000/Fenrir-Releases/releases/download/v0.1.321/Fenrir-Windows-x64.msi).

AI chat can send up to 128 KiB in total, including the request, design context, rules, skills and recent conversation. Fenrir reserves space for the current request and editing restrictions, then includes as many recent turns as fit. The size warning reports how many bytes the combined message exceeds the limit by.

Fenrir is a Windows schematic and PCB editor built on KiCad 11. Open a circuit you drew and ask AI to inspect it, or compare PCB placement and routing candidates on a separate copy. This guide uses the English interface.

This release fixes a false wiring history mismatch caused by local labels without fields. Reopen your original schematic after updating. Keep the history database in place.

When reconnecting, Fenrir recognizes references reused after a deletion or an undone addition. If replay stops, check the event number and any displayed reference. Resolve actual duplicate references before reconnecting.

## Startup and AI settings

Press **Ctrl+Shift+Space** in the project window or its schematic and PCB editors to focus the chat input. Fenrir keeps the draft and the position of a detached chat window. To change the shortcut, open **Preferences → Preferences → Hotkeys** and search for **Open AI design chat**. The command is also available in the project window’s **View** menu.

The personal server starts with the project manager. Projects containing both schematic and PCB files automatically join both editors in personal mode. Team access controls still apply. If synchronization takes more than 60 seconds before sending a request, Fenrir retries the connection once. After another 60 seconds the draft stays in the composer. Fenrir never automatically resends a submitted request.

Open **Preferences → Preferences… → Fenrir** to configure AI connections, restore open files and window positions, or change the interface language under **Set Language**. **AI connection settings** appears only when the project manager is open. If you started an editor on its own, open Preferences from the project manager.

Under **Set Language**, keep the system default or choose from 45 languages and regional variants. Some interface text is machine-translated. External service responses and parts of reports remain in their original language.

In **AI connection settings**, sign in and select a model and reasoning level for each service. After closing the AI settings dialog, click **OK in the main Preferences dialog** to apply the changes. ChatGPT uses the model list cached by Codex. If only the default is available, sign in and refresh the model list in Codex before reopening settings. DeepSeek uses OpenCode Go. Availability depends on the client and account.

Choose the service in AI Design Chat and send your request. The chat shows the current task and elapsed time. Batch routing progress excludes the connection currently being processed. Placement progress includes skipped parts.

## Built-in AI design guidance

Every AI design request includes guidance on schematic readability, pin mapping, power and startup conditions, board constraints, return paths, differential pairs, ESD, isolation and verification. In AI Design Chat, open **Settings → Rules & skills → View the transfer content** to read it alongside project instructions. If you already saved instructions, choose **Edit instructions**. The same Settings panel also contains **Follow AI activity**. Component requirements and project constraints take precedence over general conventions.

For single-layer automatic routing, Fenrir checks a 45-degree chamfer before each eligible right-angle candidate. The original candidate remains available if the chamfer fails. Existing tracks and specified coordinates stay intact. Other guidance informs the AI's review. Verify connectivity, ERC and DRC separately and test EMC on the physical product.

### Automatic PCB placement

The built-in workflow groups parts by connectivity and function, preserves mechanical constraints and reserves escape paths. Ask for proposals only to review alternatives before moving parts. When choosing positions for you, the AI can compare eligible combinations by estimated connection length for affected unrouted outer-layer pad pairs. Input order breaks ties. Estimates exclude obstacles and vias. The guidance calls for individual read-only route checks after placement. These checks do not establish that every route fits simultaneously.

## Project window and cover sheet

Expand **Manage Collaboration** for server status, session controls, team windows, and saved-design comparison. Monitor selection and swapping are under **View**. To restore your layout on startup, open **Preferences → Preferences… → Fenrir**, enable **Remember open files and window positions for all projects**, and click **OK**.

In **AI design chat**, open **Design tools** or press **Ctrl+K**. Search for request drafts, saved-design checks and optimization tools, or filter by **Suggested Tasks** or **Recently Used**.

When AI first adds a component to a single blank schematic, Fenrir creates a specification table, a layout sketch, and a sheet index on page 1. The circuit moves to page 2. For existing designs, select **Design tools → Draft a Request → Add design outline and table of contents to first page** and send the draft. Page 0 preserves existing page numbers.

When you save the schematic, Fenrir refreshes the sketch and index on an unmodified Fenrir cover while preserving its description. It leaves manually edited or unrecognized covers intact. The sketch shows simplified component outlines, pins and wires. Review the AI summary.

## Manage design stages

Open **Design stages** in AI Design Chat. Enter the goal on the first line and one stage per subsequent line. Edit or remove default stages to match your scope. Press Enter to send the draft. **Stage 1/5** means stage one of five. Tool responses do not prove that edits were applied. Check and save both designs, then select **Complete the steps after creating recovery copy** to create a recovery copy and advance. The stage stays open if copying fails.

When you reconnect to the same schematic and PCB in a personal project, Fenrir restores the unfinished step in an empty composer. It preserves any draft you already typed. You can also use **Stage → Following the current step**. The draft includes the last tool status and up to 16 recent routing request IDs per editor. Reattach any required image and review the draft before sending.

Open **Deferred** to see blocked operations and the checks needed to resume. The assistant can continue independent work and review the current design and edit history before retrying. Check datasheet references, pin assignments, voltage, current and footprint before approving a substitute. Comparing parts does not authorize replacement.

The schematic, placement, routing and verification bars show the last measured results. Open **Check issues** and double-click a finding with location data to jump to it. During a request or while the design has unsaved edits, this button opens the current editor markers.

Windows encrypts this record for your account. Save your design files separately. With no active plan, an ordinary request creates a temporary record that clears after a normal response. Starting a new chat or switching models preserves the plan. **Clear Recovery History** removes the record without modifying the design.

## Continue a manually drawn circuit

Save the schematic and PCB and describe the remaining work in AI Design Chat. The assistant is instructed to inspect the current design even with no chat history. For example, ask it to preserve existing USB wiring and review unconnected supply pins.

In a personal project, synchronization can record a rerouted wire and local labels moved with it as one edit when the path retains an original segment ID and both endpoints. This release can also recognize a completely redrawn path on one sheet when both terminals match and there is only one possible path. Check branches, crossings, labels and open ends manually. Team projects keep strict history matching.

## Review and undo AI edits

In a personal project, open both editors and enable review under **Design tools → Change History and Recovery → Review AI edits and locks**. The default review options protect existing components and wires at handoff and items you edit between reviews. You can also limit edits to selected components and their connections. Fenrir saves review settings for each project on this computer.

Check the location sketch and select the rows to apply in a batch. Inspect the actual paths after automatic routing. Cancelling or waiting two minutes without approval skips the pending request. Earlier approvals remain in effect.

Open **Design tools → Change History and Recovery → Drawings and inspection results before and after AI work** to compare overlaid drawings and review new ERC and DRC findings. Save your own edits, then choose **Undo AI Changes Only · Based on current archive**. Fenrir reverts recorded items in a separate copy only if they still match the post-request state. It preserves later edits and the original project.

## Analyze a saved design

Open **Design tools → Handoff · Design requirements → Circuit handoff · Quality Dashboard · Power · EMC · Manufacturability** to review quality, supply connections, EMC indicators and manufacturing warnings. Electrical limits use supplied component fields. Verify EMC by measurement.

Choose **Quality check** on the chat welcome screen or open **Design tools → Electrical checks · Quality → Design Completion Dashboard** to see progress and priority actions. Under **Copy correction scope**, select dangling NC marker cleanup, PCB optimization, or both. Click **Compare before and after with the selected revised copy** to create a separate copy and compare the results.

Check unverified items and manufacturing requirements even when pin, placement and routing progress all reach 100%. Run the check again if the source or design requirements have changed. The original project stays intact.

Schematic block and text alignment, PCB placement comparisons by function and routing trials run on independent copies. Check connectivity and mechanical clearance before adopting a candidate. You can compare projects, restore a previous version as a copy, or export selected patterns from an approved project as Markdown for manual skill import.

**Design tools → Handoff · Design requirements → Extract Design Requirements Automatically · Edit Requirements Table** stores design inputs in `<project>.fenrir.json` beside the project. PDF text extraction requires `pdftotext` on PATH. Use an STM32CubeMX `.ioc` file to compare pin assignments and a standalone `.cir` file for ngspice analysis. Live DigiKey prices require API credentials.

Under **Unverified · Extracted candidates**, confirm only values you can substantiate. In **Design requirements**, check the inputs and units for electrical calculations. Use **Open Reference Page** to review the registered PDF. **Collect and validate manufacturer data sheets** downloads files from the specified manufacturer URLs after you approve. A supplier lookup sends selected part numbers to that supplier.

Under **Autonomous design**, choose **Create an optimized copy as a backup** to try changes on the saved design, or send the request to AI first to work in the editors. Use **Design tools → Manufacturing and output** to create a ZIP. Do not use review-only ZIPs for fabrication or ordering.

## Recover a saved design after a history mismatch

When synchronization stops in a personal project, choose **Recover from saved files** in the project workspace and verify the path. Fenrir opens a separate copy with a new identity. If both editors are not ready, open collaboration management and start the schematic and PCB session. Copies made in Explorer or extracted from older archives can still share the original document identity.

Select **Design tools → Change History and Recovery → Create a stand-alone recovery copy as a backup**. This works while synchronization is stopped. Open the project in the new `Fenrir-Recovery-…` folder in Explorer to start a fresh collaboration history. Original files and history remain in place. Check unsaved edits in the original windows before closing them.

Recovery copies contain ordinary project files, including saved internal sheets, the PCB, design rules and supported project-local library assets. Keep system libraries and external dependencies separately. Share the same recovery copy with collaborators.

## Continue schematic design

Finish manual wiring and wait for synchronization. Choose **Resume design** on the chat welcome screen or open **Design tools → Change History and Recovery → Review your changes · Resume design** to review your changes. Click **Resume design** to keep your existing request or fill an empty input with a draft. Review the text and send it. To add just the draft asking the AI to check connections and previous actions, choose **Design tools → Draft a Request → Circuit Design Continues**.

Ask for direct wires between nearby pins. For signals between blocks, the AI can add a 5.08 mm lead with a label at its end. Adjust the layout if there is insufficient clearance. Existing drawings are not automatically reformatted.

Ask the AI to delete all ordinary wires on the current sheet and report how many remain. Locked and grouped wires, components, buses, labels, junctions and the PCB are preserved. Deleting components alone leaves wires in place. Save a copy before editing and check the nets and ERC afterwards.

## Installation and updates

Install an MSI with partial update support once. Then open **Help → Check for Fenrir updates**. The dialog depends on the installed updater.

- If **only one component changed**, the dialog shows the component and remaining download size. **Partial update** (부분 업데이트) downloads the changes and asks again before applying them. **Cancel** closes the dialog. For repair or rollback, press `Alt+Space` and select **파일 검사·복구 및 이전 버전 복원…**.
- If **both components changed**, select the items you want and click **Update**. For example, select only the application to skip the stock library changes this time. To resume an interrupted download, request the same update again.

- **Check and repair files** downloads missing or modified managed files for the installed version. Check the backup location for your edited files.
- **Restore previous version** becomes available for a component after a successful partial update using the v0.1.319 or newer updater. Updating from v0.1.318 to this version does not create a restore point. Restoration needs network access to the signed files for that version.

Save your work and close Fenrir windows and any servers you started manually. Failed startup checks restore the previous files. If the PC loses power during replacement, follow the recovery prompt at the next launch. User projects, preferences and collected FenrirParts are separate from the stock libraries. If the updater cannot read the installed inventory, back up manual edits to stock files before using the full MSI.

Check **About Fenrir** for the current application version. Windows Installed Apps may show the last MSI version. Teams should back up collaboration history and settings, then upgrade the central server, bridges and editors together.

## Interactive PCB placement

Select footprints in the PCB editor. In AI Design Chat, choose **Design tools → Draft a Request → PCB Automatic Layout · One at a time** and send the request. Watch each move on the canvas. Fenrir searches near each target in order, with up to 32 footprints per batch.

Adjust positions while paused. Send **PCB Automatic Placement Continues** to continue with the remaining footprints. Fenrir skips footprints whose coordinates have changed. To pause after each move again, ask the assistant to resume one footprint at a time.

During continuous placement, press Esc on the PCB canvas during a move preview and wait for confirmation before editing. Completed moves remain in place. After a server restart, the same user can request the remaining moves on the same document. A new batch replaces the queue. Existing tracks stay in place, so check connectivity and run DRC after placement.

Resume personal placement using the same Windows account and Fenrir profile. Windows protects the placement identifier in `collaboration/placement-id.bin` under the settings directory. Resetting that directory breaks the link to the earlier queue.

If routing stalls, Fenrir tries other positions for eligible unrouted parts on an independent copy. Review the segments flagged by DRC first. The voltage drop estimate assumes the same current through the first branch on one layer. Verify the narrowest segments and return vias against the actual load and layer stack.

## Check the installation

In the schematic or PCB editor, press **Ctrl+Shift+J** or click **Find components** on the top toolbar. Select **Library**. The panel shows counts for symbol library files, individual footprint files, and STEP models. It compares filenames with the installation inventory. Electrical properties and 3D geometry still need separate review.

| Status | What to do |
| --- | --- |
| Missing default link (기본 연결 없음) or broken installation path (이전 설치 경로 끊김) | Click **Restore default connection**. Fenrir backs up existing tables before repairing eligible links and keeps your custom entries. |
| Missing files (파일 누락) | Select stock libraries in the updater and choose **Check and repair files**. If the version is unavailable, use the matching MSI. |
| Path error (경로 오류) or custom path (사용자 지정 경로) | Check the displayed KICAD11 environment variable and path settings. Fenrir leaves custom paths unchanged. |
| Duplicate nickname (기존 별칭 중복) or unreadable table (등록표를 읽을 수 없음) | Review the affected entry in the symbol or footprint library manager. Automatic repair leaves it unchanged. |

Click **Check again** after correcting a path or reinstalling files.

## Back up and restore

Click **Backup Now** to save the global symbol and footprint tables and the symbols, footprints, STEP files, and WRL files managed by FenrirParts. The default backup folder is `%APPDATA%\Fenrir\11.0\FenrirLibraryBackups`.

**Back up external libraries separately.** Fenrir saves their registration entries only. Keep a separate copy of important files on another device.

To restore a backup, select its date and time, click **Restore**, then **Restore selected backup**. Fenrir backs up the current files first, then replaces the tables and matching files present in the snapshot. It leaves component files created after the snapshot in place. If another editor still shows the old list, save your work and reopen that editor.

## Use AI chat

In a collaboration session, try one of these requests.

- “Check whether my default libraries and 3D models are installed.”
- “Back up my libraries.”
- “Repair the default library links.”

Read-only participants can run checks only. To restore a backup, choose the snapshot yourself in Library Manager.

## Using the new design tools

Save your design, then press `Ctrl+K` in **AI design chat** to open **Design tools**.

### Resume after a manual edit

Your messages appear in bubbles on the right. AI replies and inspection results appear on the left. Well-formed Markdown tables appear as tables. Select text across messages to copy it, or click a reference such as `R1` when the pointer turns into a hand to locate the part. With an active plan, the chat welcome screen shows recent work and the next step.

Select symbols or pins in the schematic, right-click and open the AI handoff dialog. Select rows, assign a mode and confirm. Delegate completion of a component, limit work to wiring, reserve it for manual editing, protect it, request review only or mark it as unused. Unused pins are protected from AI wiring. This does not insert an NC flag.

Rules are saved per project on this computer. Open both editors before the next personal AI request. Handoff enables review automatically. Existing locks and manual protections take priority. Specify both terminals for wiring. If a component was replaced, reassign its rule. To clear stale rules for deleted parts, reset the project's handoff settings.

Fenrir stops the active request on a manual edit and keeps applied changes. With review and manual edit protection enabled, a verified reroute that preserves terminal connections is protected and the current step's draft is updated. Review and send it yourself. For changed parts, changed connections or uncertain results, open **Review your changes · Resume design** and read the **Circuit handover report**.

### Check interrupted requests in a personal project

- Open **Deferred** to review the reasons. If a symbol or route may already have been added, Fenrir automatically compares available request records with objects in the editor. It clears only confirmed matches and does not resend the edits. Use **Recovery options** to reconnect or compare the editor with the previous review.
- Hover over the AI status in the design workspace to check for missing executables and project access warnings. A protected path warning alone cannot confirm a block. If saving fails, check Protection history in Windows Security.
- Under **Design tools → Change history and recovery**, create a **diagnostic ZIP** locally. It contains the version, file read status and counts of operations, failures and deferred items. It excludes project paths, design contents, conversations and error logs. Review it before sharing.

### Add a symbol missing from the library

1. Open both editors and give the AI the manufacturer, exact part number and package. It checks local libraries and FenrirParts first, then imports a single exact CAD match from JLC. If an existing symbol fails to place, check the files and pin-to-pad mapping first.
2. If JLC has no matching CAD, the AI needs a verified direct HTTPS link to the manufacturer's PDF. `prepare_datasheet_symbol` uses the writable PCB editor's `document` and `user` with `source_url` and `page` to read a single-page pin table. The creation call adds `mpn`, `package`, `footprint_id` and `pins` to check the source against local pads. Supply 1–256 consecutively numbered pins starting at 1, each with its name, electrical type and source row. Scans, lettered pins and ambiguous tables remain deferred. Only a new FenrirParts symbol is created. Check package dimensions and the recommended land pattern separately.
3. Request the exact power name, for example `power:VDD_AUDIO`. The AI checks `inspect_power_placement` before using `add_power_symbol`. Fenrir embeds a symbol with one global power input pin only if it can read the power library list and that name is missing. It preserves the library and rail names and never generates `PWR_FLAG`. If contact data is incomplete after history replay, Fenrir recalculates it once. Uncertain or mismatched contact nets block placement.

### Review personal design experience

Open **Handover · Design conditions → Design experience** to review observed part placement and routing failures. Two observations in separate tasks still require confirmation. Record evidence for confirmed failures and hardware tests. The AI receives only the category, assessment and summary of relevant entries marked as approved, hardware-verified or confirmed failures with sharing enabled. Test records and drawings stay local.

### Compare component changes and electrical conditions

Fenrir checks the footprint file and the pads corresponding to the symbol pins. A missing 3D model alone no longer blocks schematic placement. If Fenrir flags the model, match it to the manufacturer's package drawing before checking mechanical clearances. Do not substitute a similarly named package with different dimensions.

Under **Electrical checks · Quality → Impact of component change**, enter a reference designator and a new value to preview calculations without editing the original. Choose **Compare electrical conditions and SPICE results with the previous revision…**, select the previous `.kicad_pro`, and approve the run to compare the standalone `.cir` models in each project's `Checks.Simulations`. Add `"Bindings":{"Rtop":"R1"}` to a simulation to use schematic R1's value for Rtop during the run. Only standalone R, C and L elements with a single positive numeric value are supported. The model file stays unchanged.

In the condition editor under **Handover · Design conditions**, add a row such as `{"Name":"Debug output","Pins":{"U1.5":"UART1_TX","J1.3":"UART1_TX"}}` to `Checks.Requirements`. Under **Electrical checks · Quality**, run document, power sequence, firmware and SPICE verification to check actual nets, circular supply dependencies and missing drivers. Set both `NearPin` and `ReturnPin` for polarized parts in `Companions`. Block classifications and matching pin connections cannot establish actual startup or communication behavior.

In `<project>.fenrir.json`, give each row in `Calculations` a `Source` and `Page`. Supply limits use `Rails` (V) and the `TolerancePct` (%) and `RippleMVPP` (mVpp) fields in `RailLimits`. Results with insufficient evidence remain **Unverified**. MOSFET losses and temperature also remain unverified when gate drive falls short of the guaranteed condition or exceeds the permitted range.

| Calculation | Inputs and limits |
|---|---|
| `Dividers` · `LEDs` | Unloaded divider calculations prioritize schematic resistor values. For a single series path from the supply (`Rail`) through the resistor (`Ref`) and LED (`LEDRef`, A→K) to 0 V, check current and resistor loss using `TolerancePct` (%), `ForwardMinV` and `ForwardMaxV` (V), `MaxMA` (mA) and `RatingMW` (mW). |
| `MOSFETs` | Enter the on-state gate-to-source range `GateMinV` and `GateMaxV`, the voltage at which RDS(on) is guaranteed (`RonGateV`), and the absolute limits `AbsoluteGateMinV` and `AbsoluteGateMaxV`. Use volts and preserve negative signs for P-channel drive. Once drive is verified, Fenrir estimates junction temperature from conduction and switching losses (W), `ThetaJA` (°C/W) and `AmbientC` (°C), then checks `MaxJunctionC` (°C). Check transient peaks and safe operating area separately. |

### Work on a PCB region

Options A, B and C represent alternative paths for the same connection. Select a row to highlight its path against the other options. During AI review you can inspect proposed movement and routing in the editor. Automatic routes are checked again at approval.

Choose **PCB Placement · Routing → Edit PCB region and compare routes…**, drag over the region and click **Recalculate**. Compare length and estimated clearance (mm) and via count. Choose **Route on a copy**, **Align components** or **Align silkscreen labels**. Clearance and free area are estimates. New DRC violations or a failed connectivity check cancel the copy.

**Align components** leaves locked or protected parts and parts on routed nets in place. To align both spacing and orientation, select a single row or column of front-side, two-terminal SMD resistors with the same package.

### Repeated circuits

Select the source components in the saved schematic and open the repeated circuit tool under schematic design. The source is channel 1. For example, enter `2,3` as the target channels, `GND` as the shared net and `25.4` as the X spacing. The new channels are offset by 25.4 mm and 50.8 mm on an independent copy. Enable PCB copying to include placement and internal signal tracks. Check shared nets and external connections separately.

Open the generated copy for a comparison and per-channel BOMs. Selective updates apply only values and manufacturer part numbers to matching components and connections in a new copy. Keep the accompanying `.fenrir-channels.json` mapping file.

### Design documentation and revisions

**Manufacturing and output → Design documentation · HTML** collects the existing Fenrir cover sheet, functional blocks, power paths, pins, connectors, interfaces and design evidence in the project folder. The cover supplies the purpose when the design requirements omit it. **Design documentation · PDF** requires a local installation of Edge or Chrome. Keep previous `Fenrir-Design-*.html` files in the same folder for revision tracking. Changes to external datasheet or model contents alone do not trigger a refresh warning.

### Verify a prototype

After a revision, Fenrir keeps earlier measurements and prioritizes checks based on changes to connected parts, pins, routing and power conditions. Passing readings from an earlier design never certify the new one.

Under **Electrical checks · Quality → Verify prototype measurements…**, select a net listed in `Rails` or `TestNets`. Check that suggested probe pads are accessible after assembly. Set the lower and upper limits, then record readings using either method below.

- Select `V`, `A`, `Hz` or `Ω` and click **Record** for manual entry. **CSV…** accepts files under 8 MiB with exactly one column whose header matches the selected unit. For voltage, use a header such as `time,V`. Fenrir does not convert units.
- **ScopeLab CH1** and **ScopeLab CH2** read only the displayed voltage samples from an already connected USB instrument. The default executable is `%LOCALAPPDATA%\ScopeLab\scopelab-mcp.exe`. For another installation, set `FENRIR_SCOPELAB_MCP` to the absolute path of the executable.

Fenrir checks sample minima and maxima. Crossing either supplied limit flags a deviation. If a limit is missing and no deviation is detected, the range remains unverified. Summaries are stored by project path under `%APPDATA%\Fenrir\measurements`. Repeat measurements after design or requirements changes. **Report** writes `Fenrir-Measurement-*.html` to the project folder.

### Move connected parts and review PCB risks

1. Open **PCB Placement · Routing → Edit PCB region and compare routes…**, select a region and click **Recalculate**. Redder areas indicate higher estimated occupancy from straight tracks and unrouted connections across all layers. The map omits arcs, vias and pours. The placement comparison counts direct paths for priority signals that cross pads on other nets.
2. **Ctrl+drag** inside a part to move it on a copy and reroute straight tracks ending at SMD or through-hole pad centers. For example, drag C1 by 1 mm. Locks, branches, differential pairs, connectivity failures or new DRC violations can prevent the move. Select a shortcut or a two-via removal candidate and click **Route on a copy** to check it.
3. For a VDD load, set the schematic field `Load VDD` to a value such as `200 mA`. The quality report sums power-input loads along a single-source tree of straight tracks on one layer. Copper thickness enables cumulative voltage-drop estimates. Vias, arcs, pours, loops or missing load data prevent branch estimates.
4. Review width, spacing, skew and return planes for nets in `Pairs`. For parts with calculated junction temperatures, Fenrir compares the bounding-box gap to parts in `Placement.Sensitive` against `Checks.ThermalGapMM`. Measure actual temperatures and signal quality on the board.

### Check manufacturing files and plan prototype measurements

- Set `FabricationProfile` in the project's `.fenrir.json` to `JLCPCB-2L-1oz` or `PCBWay-2L-1oz` to include slot checks. Leave `Checks.Fabricator` empty. Review BOM omissions, manufacturer part numbers, polarity, silkscreen overlap and probe access. Earlier matching quotes in `Offers` provide a price comparison only.
- When you create a ZIP under **Manufacturing and output**, Fenrir compares Gerber and drill geometry against a fresh export from the original. A mismatch blocks the ZIP.
- Under **Electrical checks · Quality → Verify prototype measurements…**, review the suggested check order from `Supplies`, voltage limits and the difference between the mean and the design value. Follow component specifications for the actual power-up sequence. **Report** marks a measurement on the schematic only when the current net, reference and pin identify one symbol unambiguously.
