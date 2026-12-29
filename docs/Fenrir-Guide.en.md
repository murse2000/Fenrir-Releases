# Fenrir 0.1.309 · Library Manager

Save your designs, close Fenrir and the personal server, then run [the Windows x64 installer](https://github.com/murse2000/Fenrir-Releases/releases/download/v0.1.309/Fenrir-Windows-x64.msi). This release includes the Korean translation and automatic creation of missing default library tables introduced in the 0.1.308 internal build.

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
