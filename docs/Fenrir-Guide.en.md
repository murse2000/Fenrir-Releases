# Fenrir 0.1.316 · Review AI edits and verify schematic and PCB designs

Save your designs, close Fenrir and the personal server, then run [the Windows x64 installer](https://github.com/murse2000/Fenrir-Releases/releases/download/v0.1.316/Fenrir-Windows-x64.msi).

When reconnecting, Fenrir recognizes references reused after a deletion or an undone addition. If replay stops, check the event number and any displayed reference. Resolve actual duplicate references before reconnecting.

## Startup and AI settings

The personal server starts with the project manager. Projects containing both schematic and PCB files automatically join both editors in personal mode. Team access controls still apply. If synchronization takes more than 60 seconds before sending a request, Fenrir retries the connection once. After another 60 seconds the draft stays in the composer. Fenrir never automatically resends a submitted request.

Open **Preferences → AI 연결 설정** (AI connection settings) to sign in and select a model and reasoning level for each service. ChatGPT uses the model list cached by Codex. If only the default is available, sign in and refresh the model list in Codex before reopening settings. DeepSeek uses OpenCode Go. Availability depends on the client and account.

Choose the service in AI Design Chat and send your request. The chat shows the current task and elapsed time. Batch routing progress excludes the connection currently being processed. Placement progress includes skipped parts.

## Built-in AI design guidance

Every AI design request includes guidance on schematic readability, pin mapping, power and startup conditions, board constraints, return paths, differential pairs, ESD, isolation and verification. Open **Rules and skills → Preview** to read it alongside project instructions. Component requirements and project constraints take precedence over general conventions.

For single-layer automatic routing, Fenrir checks a 45-degree chamfer before each eligible right-angle candidate. The original candidate remains available if the chamfer fails. Existing tracks and specified coordinates stay intact. Other guidance informs the AI's review. Verify connectivity, ERC and DRC separately and test EMC on the physical product.

### Automatic PCB placement

The built-in workflow groups parts by connectivity and function, preserves mechanical constraints and reserves escape paths. Ask for proposals only to review alternatives before moving parts. When choosing positions for you, the AI can compare eligible combinations by estimated connection length for affected unrouted outer-layer pad pairs. Input order breaks ties. Estimates exclude obstacles and vias. The guidance calls for individual read-only route checks after placement. These checks do not establish that every route fits simultaneously.

## Project window and cover sheet

Expand **협업 관리** for server status, session controls, team windows, and saved-design comparison. Monitor selection and swapping are under **View**. The window layout option is under **Preferences**.

When AI first adds a component to a single blank schematic, Fenrir creates a specification table, a layout sketch, and a sheet index on page 1. The circuit moves to page 2. For existing designs, select **AI 설계 대화 → 설계 도우미 → 첫 페이지에 설계 개요와 목차 추가** and send the draft. Page 0 preserves existing page numbers.

When you save the schematic, Fenrir refreshes the sketch and index on an unmodified Fenrir cover while preserving its description. It leaves manually edited or unrecognized covers intact. The sketch shows simplified component outlines, pins and wires. Review the AI summary.

## Design tasks

Open **설계 관리** in AI Design Chat. Enter the goal on the first line and one stage per subsequent line. Edit or remove default stages to match your scope. Press Enter to send the draft. **단계 1/5** means stage one of five. Tool responses do not prove that edits were applied. Check and save both designs, then select **복구 사본 생성 후 단계 완료** to create a recovery copy and advance. The stage stays open if copying fails.

After an interruption, reopen the same project and select **단계 → 현재 단계 이어서 작성**. The draft includes the last tool status and up to 16 recent routing request IDs per editor. It asks the AI to check live documents and server history first. Reattach any required image.

Windows encrypts this record for your account. Save your design files separately. With no active plan, an ordinary request creates a temporary record that clears after a normal response. Starting a new chat or switching models preserves the plan. **복구 기록 지우기** removes the record without modifying the design.

## Continue a manually drawn circuit

Save the schematic and PCB and describe the remaining work in AI Design Chat. The assistant is instructed to inspect the current design even with no chat history. For example, ask it to preserve existing USB wiring and review unconnected supply pins.

In a personal project, synchronization can record a rerouted wire and local labels moved with it as one edit when the path retains an original segment ID and both endpoints. Review disconnected or ambiguous paths manually. Team projects keep strict history matching.

## Review and undo AI edits

In a personal project, open both editors and enable review under **설계 도우미 → AI 변경 검토와 잠금**. The default review options protect existing components and wires at handoff and items you edit between reviews. You can also limit edits to selected components and their connections. Settings apply to the current window.

Check the location sketch and select the rows to apply in a batch. Inspect the actual paths after automatic routing. Cancelling or waiting two minutes without approval skips the pending request. Earlier approvals remain in effect.

Open **설계 도우미 → 저장본 분석 및 최적화 → AI 작업 전후 도면과 검사 결과** to compare overlaid drawings and review new ERC and DRC findings. Save your own edits, then choose **AI 변경만 되돌리기 · 현재 저장본 기준**. Fenrir reverts recorded items in a separate copy only if they still match the post-request state. It preserves later edits and the original project.

## Analyze a saved design

Open **설계 도우미 → 저장본 분석 및 최적화** to review quality, supply connections, EMC indicators and manufacturing warnings. Electrical limits use supplied component fields. Verify EMC by measurement. Schematic block and text alignment, PCB placement comparisons by function and routing trials run on independent copies. Check connectivity and mechanical clearance before adopting a candidate. You can compare projects, restore a previous version as a copy, or export selected patterns from an approved project as Markdown for manual skill import.

**설계 조건·데이터시트·부품 후보 편집** stores design inputs in `<project>.fenrir.json` beside the project. PDF text extraction requires `pdftotext` on PATH. Use a STM32CubeMX `.ioc` file to compare pin assignments and a standalone `.cir` file for ngspice analysis. Live DigiKey prices require API credentials.

## Recover a saved design after a history mismatch

Select **AI Design Chat → 설계 도우미 → 저장본으로 독립 복구 사본 만들기**. This works while synchronization is stopped. Open the project in the new `Fenrir-Recovery-…` folder in Explorer to start a fresh collaboration history. Original files and history remain in place. Check unsaved edits in the original windows before closing them.

Recovery copies contain ordinary project files, including saved internal sheets, the PCB, design rules and supported project-local library assets. Keep system libraries and external dependencies separately. Share the same recovery copy with collaborators.

## Continue schematic design

Finish manual wiring and wait for synchronization. In AI Design Chat, open the design assistant, choose **회로 설계 계속** (Continue schematic design) and send the draft. It asks the AI to check current connections and previous actions before continuing unfinished connections.

Ask for direct wires between nearby pins. For signals between blocks, the AI can add a 5.08 mm lead with a label at its end. Adjust the layout if there is insufficient clearance. Existing drawings are not automatically reformatted.

Ask the AI to delete all ordinary wires on the current sheet and report how many remain. Locked and grouped wires, components, buses, labels, junctions and the PCB are preserved. Deleting components alone leaves wires in place. Save a copy before editing and check the nets and ERC afterwards.

## Installation and updates

Stop personal servers started by older versions manually. Teams should back up collaboration history and settings, then upgrade the central server, bridges and editors together. The new progress window appears when this version's updater runs a subsequent update.

## Interactive PCB placement

Select footprints in the PCB editor. In AI chat, open the design assistant, choose **PCB 자동 배치 · 한 개씩** and send the request. Watch each move on the canvas. Fenrir searches near each target in order, with up to 32 footprints per batch.

Adjust positions while paused. Send **PCB 자동 배치 계속** to continue with the remaining footprints. Fenrir skips footprints whose coordinates have changed. To pause after each move again, ask the assistant to resume one footprint at a time.

During continuous placement, press Esc on the PCB canvas during a move preview and wait for confirmation before editing. Completed moves remain in place. Restarting the server or starting a new batch clears the pending queue. Existing tracks stay in place, so check connectivity and run DRC after placement.

## Check the installation

In the schematic or PCB editor, press **Ctrl+Shift+J** or click **Parts Search (부품 검색)** on the top toolbar. Select **Libraries (라이브러리)**. The panel shows counts for symbol library files, individual footprint files, and STEP models. It compares filenames with the installation inventory. Electrical properties and 3D geometry still need separate review.

| Status | What to do |
| --- | --- |
| Missing default link (기본 연결 없음) or broken installation path (이전 설치 경로 끊김) | Click **Repair default links (기본 연결 복구)**. Fenrir backs up existing tables before repairing eligible links and keeps your custom entries. |
| Missing files (파일 누락) | Run the MSI for the same version to repair or reinstall the missing files. Repairing a link cannot replace a missing file. |
| Path error (경로 오류) or custom path (사용자 지정 경로) | Check the displayed KICAD11 environment variable and path settings. Fenrir leaves custom paths unchanged. |
| Duplicate nickname (기존 별칭 중복) or unreadable table (등록표를 읽을 수 없음) | Review the affected entry in the symbol or footprint library manager. Automatic repair leaves it unchanged. |

Click **Check again (다시 점검)** after correcting a path or reinstalling files.

## Back up and restore

Click **Back up now (지금 백업)** to save the global symbol and footprint tables and the symbols, footprints, STEP files, and WRL files managed by FenrirParts. The default backup folder is `%APPDATA%\Fenrir\11.0\FenrirLibraryBackups`.

**Back up external libraries separately.** Fenrir saves their registration entries only. Keep a separate copy of important files on another device.

To restore a backup, select its date and time, click **Restore (복원)**, then **Restore selected backup (선택한 백업 복원)**. Fenrir backs up the current files first, then replaces the tables and matching files present in the snapshot. It leaves component files created after the snapshot in place. If another editor still shows the old list, save your work and reopen that editor.

## Use AI chat

In a collaboration session, try one of these requests.

- “Check whether my default libraries and 3D models are installed.”
- “Back up my libraries.”
- “Repair the default library links.”

Read-only participants can run checks only. To restore a backup, choose the snapshot yourself in Library Manager.
