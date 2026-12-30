# Fenrir 0.1.317 · AI design chat, schematic and PCB review

Save your designs, close Fenrir and the personal server, then run [the Windows x64 installer](https://github.com/murse2000/Fenrir-Releases/releases/download/v0.1.317/Fenrir-Windows-x64.msi).

Fenrir is a Windows schematic and PCB editor built on KiCad 11. Open a circuit you drew and ask AI to inspect it, or compare PCB placement and routing candidates on a separate copy. This guide uses the English interface.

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

After an interruption, reopen the same project and select **Stage → Following the current step**. The draft includes the last tool status and up to 16 recent routing request IDs per editor. It asks the AI to check live documents and server history first. Reattach any required image.

Windows encrypts this record for your account. Save your design files separately. With no active plan, an ordinary request creates a temporary record that clears after a normal response. Starting a new chat or switching models preserves the plan. **Clear Recovery History** removes the record without modifying the design.

## Continue a manually drawn circuit

Save the schematic and PCB and describe the remaining work in AI Design Chat. The assistant is instructed to inspect the current design even with no chat history. For example, ask it to preserve existing USB wiring and review unconnected supply pins.

In a personal project, synchronization can record a rerouted wire and local labels moved with it as one edit when the path retains an original segment ID and both endpoints. Review disconnected or ambiguous paths manually. Team projects keep strict history matching.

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

Select **Design tools → Change History and Recovery → Create a stand-alone recovery copy as a backup**. This works while synchronization is stopped. Open the project in the new `Fenrir-Recovery-…` folder in Explorer to start a fresh collaboration history. Original files and history remain in place. Check unsaved edits in the original windows before closing them.

Recovery copies contain ordinary project files, including saved internal sheets, the PCB, design rules and supported project-local library assets. Keep system libraries and external dependencies separately. Share the same recovery copy with collaborators.

## Continue schematic design

Finish manual wiring and wait for synchronization. Choose **Resume design** on the chat welcome screen or open **Design tools → Change History and Recovery → Review your changes · Resume design** to review your changes. Click **Resume design** to keep your existing request or fill an empty input with a draft. Review the text and send it. To add just the draft asking the AI to check connections and previous actions, choose **Design tools → Draft a Request → Circuit Design Continues**.

Ask for direct wires between nearby pins. For signals between blocks, the AI can add a 5.08 mm lead with a label at its end. Adjust the layout if there is insufficient clearance. Existing drawings are not automatically reformatted.

Ask the AI to delete all ordinary wires on the current sheet and report how many remain. Locked and grouped wires, components, buses, labels, junctions and the PCB are preserved. Deleting components alone leaves wires in place. Save a copy before editing and check the nets and ERC afterwards.

## Installation and updates

Stop personal servers started by older versions manually. Teams should back up collaboration history and settings, then upgrade the central server, bridges and editors together. The new progress window appears when this version's updater runs a subsequent update.

## Interactive PCB placement

Select footprints in the PCB editor. In AI Design Chat, choose **Design tools → Draft a Request → PCB Automatic Layout · One at a time** and send the request. Watch each move on the canvas. Fenrir searches near each target in order, with up to 32 footprints per batch.

Adjust positions while paused. Send **PCB Automatic Placement Continues** to continue with the remaining footprints. Fenrir skips footprints whose coordinates have changed. To pause after each move again, ask the assistant to resume one footprint at a time.

During continuous placement, press Esc on the PCB canvas during a move preview and wait for confirmation before editing. Completed moves remain in place. Restarting the server or starting a new batch clears the pending queue. Existing tracks stay in place, so check connectivity and run DRC after placement.

## Check the installation

In the schematic or PCB editor, press **Ctrl+Shift+J** or click **Find components** on the top toolbar. Select **Library**. The panel shows counts for symbol library files, individual footprint files, and STEP models. It compares filenames with the installation inventory. Electrical properties and 3D geometry still need separate review.

| Status | What to do |
| --- | --- |
| Missing default link (기본 연결 없음) or broken installation path (이전 설치 경로 끊김) | Click **Restore default connection**. Fenrir backs up existing tables before repairing eligible links and keeps your custom entries. |
| Missing files (파일 누락) | Run the MSI for the same version to repair or reinstall the missing files. Repairing a link cannot replace a missing file. |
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
