# Fenrir

[English only](README.en.md) · [Windows x64 MSI](https://github.com/murse2000/Fenrir-Releases/releases/latest/download/Fenrir-Windows-x64.msi) · [릴리즈 / Releases](https://github.com/murse2000/Fenrir-Releases/releases/latest) · [한국어 안내서](docs/Fenrir-Guide.ko.md) · [English guide](docs/Fenrir-Guide.en.md)

**Fenrir는 KiCad 11을 기반으로 만든 Windows용 회로도·PCB 설계 프로그램입니다.** 직접 그리던 회로에서 AI에 미연결 핀 검토를 맡기고, 제안된 부품 이동과 배선을 편집기에서 확인할 수 있습니다. 개인 작업과 사내 공동 편집을 지원하며, 설계 변경을 검토하고 작업 전후 도면을 비교할 수 있습니다.

**Fenrir is a schematic and PCB editor for Windows, built on KiCad 11.** Start with a circuit you drew, ask AI to review open pins, then inspect proposed moves and routes in the editor. Work on your own or edit with colleagues in real time. Review changes and compare the drawings before and after a request.

| 회로도 편집기 · Schematic editor | PCB 편집기 · PCB editor |
| --- | --- |
| [![ECC83 증폭기 회로도 · ECC83 amplifier schematic](docs/images/ecc83-schematic.png)](docs/images/ecc83-schematic.png) | [![ECC83 부품 배치와 배선 · Routed ECC83 board](docs/images/ecc83-pcb.png)](docs/images/ecc83-pcb.png) |

두 화면은 같은 [ECC83 데모](https://github.com/murse2000/Fenrir-Releases/releases/download/v0.1.321/Fenrir-0.1.321-source.zip)를 연 실제 편집기입니다. 그림을 눌러 전원 커넥터 P3와 커패시터 C1이 PCB에서 어떻게 연결되는지 비교해 보세요.

These editor captures show the same [ECC83 demo](https://github.com/murse2000/Fenrir-Releases/releases/download/v0.1.321/Fenrir-0.1.321-source.zip). Open the images to trace the connection from power connector P3 to capacitor C1 across both views.

**[v0.1.321 변경 사항](https://github.com/murse2000/Fenrir-Releases/releases/tag/v0.1.321)** · AI에 긴 설계 요청을 보내거나 짧게 이어가기를 요청해도 용량 초과로 막히던 문제를 수정했습니다. 현재 요청과 편집 보호 조건을 먼저 담고 남은 공간에 최근 대화를 넣습니다. v0.1.320에서는 **도움말 → Fenrir 업데이트 확인 → 부분 업데이트**를 선택하세요.

**[What’s new in v0.1.321](https://github.com/murse2000/Fenrir-Releases/releases/tag/v0.1.321)** · Fixed a size error that blocked long AI requests and short prompts to resume a design. Fenrir now fits recent conversation turns around the current request and editing restrictions. On v0.1.320, choose **Help → Check for Fenrir updates → Partial update**.

## Windows 설치 · Install on Windows x64

| 한국어 | English |
| --- | --- |
| 작업을 저장하고 Fenrir와 개인 서버를 닫습니다. | Save your work and close Fenrir and the personal collaboration server. |
| [Fenrir-Windows-x64.msi](https://github.com/murse2000/Fenrir-Releases/releases/latest/download/Fenrir-Windows-x64.msi)를 실행합니다. 현재 사용자 계정의 `%LOCALAPPDATA%\Fenrir CAD`에 설치됩니다. | Download [Fenrir-Windows-x64.msi](https://github.com/murse2000/Fenrir-Releases/releases/latest/download/Fenrir-Windows-x64.msi) and run it. The installer uses the current Windows account and installs to `%LOCALAPPDATA%\Fenrir CAD`. |
| 시작 메뉴에서 **Fenrir**를 열고 설계 파일은 설치 폴더 밖에 보관합니다. Windows **설치된 앱**에서 제거할 수 있습니다. | Open **Fenrir** from the Start menu. Keep design files outside the installation folder. To uninstall, open **Installed apps** in Windows. |

Windows MSI는 기본 회로도 프로젝트, 도면 양식, 심볼, 풋프린트, STEP 모델과 부품 수집기를 포함합니다. AI용 Codex 또는 OpenCode CLI는 별도로 준비합니다. 사내 서버는 별도 서버 ZIP과 [사내 연결 안내](https://github.com/murse2000/Fenrir-Releases/releases/download/v0.1.321/Fenrir-0.1.321-source.zip)를 사용합니다.

The installer includes project templates, drawing sheets, symbol libraries, footprints, STEP models, and the parts importer. Install the Codex or OpenCode CLI separately if you want to use its AI features. For a team deployment, use the separate server ZIP and [server guide](https://github.com/murse2000/Fenrir-Releases/releases/download/v0.1.321/Fenrir-0.1.321-source.zip).

Windows에서 문서 폴더를 사용할 수 없으면 Fenrir는 해당 실행 동안 `%LOCALAPPDATA%\Fenrir\UserData\11.0`을 프로젝트와 라이브러리의 기본 위치로 사용합니다. 기존 파일은 이동하지 않습니다. 문서 폴더 권한이 복원된 뒤에는 이 위치에서 작업한 프로젝트를 직접 열 수 있습니다.

If the Windows Documents folder is unavailable, Fenrir uses `%LOCALAPPDATA%\Fenrir\UserData\11.0` for projects and libraries during that session. Existing files stay in place. After access returns, open projects created there directly.

## 직접 그린 회로에서 시작하기 · Start with a circuit you drew

예시 요청 · “기존 부품과 USB 배선은 유지해 줘. 미연결 전원 핀과 의도적으로 비워 둔 핀을 구분하고, 수정 전에 확인할 항목만 알려 줘.”

Example request · “Keep the existing components and USB traces. Separate unconnected power pins from intentional no-connects and list what I should check before making any edits.”

| 한국어 | English |
| --- | --- |
| **설계 인수** · 회로도와 PCB를 저장하고 두 편집기를 엽니다. AI 설계 대화에서 분석할 범위를 지정합니다. 전송 전에 요청문과 첨부 자료를 확인하세요. | **Hand off a design.** Save the schematic and PCB, open both editors and specify what to inspect in AI Design Chat. Review your prompt and attachments before sending them to the selected service. |
| **검토와 잠금** · 개인 프로젝트에서 기존 부품과 배선을 보호하고 일괄 변경 중 필요한 행만 승인합니다. 이동·배선 미리보기 중에는 Esc로 중지를 요청할 수 있습니다. | **Protect manual work.** Enable review in a personal project, protect existing parts and wiring, and approve selected rows in a batch. Press Esc during a move or routing preview to request a stop. |
| **배치·배선 비교** · 저장본의 독립 사본에서 기능별 배치와 배선을 시험합니다. 전후 도면을 겹쳐 보고, 전기 규칙 검사(ERC)와 설계 규칙 검사(DRC)의 새 항목을 확인합니다. | **Compare alternatives.** Try placement by function and routing on a separate copy of the saved design. Overlay drawings and compare results from electrical rule checks (ERC) and design rule checks (DRC). |
| **선택 복원** · 직접 편집한 내용을 먼저 저장합니다. AI 변경만 되돌릴 때는 작업 직후 상태가 유지된 항목을 사본에서 복원합니다. 이후 직접 고친 항목과 원본은 유지합니다. | **Undo selectively.** Save your edits first. When undoing AI changes, Fenrir restores recorded items in a separate copy only if they still match the post-request state. Later edits and the original project stay intact. |

## 설계 도구와 품질 검사 · Design tools and quality checks

프로젝트 창이나 연결된 편집기에서 **Ctrl+Shift+Space**를 눌러 AI 설계 대화를 엽니다. 기본 단축키는 **설정 → 환경 설정 → 단축키**에서 **AI 설계 대화 열기**를 찾아 바꿀 수 있습니다. 대화창에서 **Ctrl+K**를 누르면 **설계 도구**가 열립니다. **이어서 설계**에서 직접 바꾼 부품과 배선을 확인하거나, **설계 조건 자동 추출 · 조건표 편집**에서 저장본의 후보와 근거를 검토합니다.

Press **Ctrl+Shift+Space** in the project window or a connected editor to open AI design chat. To remap it, find **Open AI design chat** under **Preferences → Preferences… → Hotkeys**. Press **Ctrl+K** in chat to search **Design tools**. Choose **Resume design** to review your edits or open the design requirements table to check extracted values and sources.

[![추천 작업과 저장본·독립 사본 작업을 구분하는 설계 도구 · Design Tools](docs/images/design-tools.png)](docs/images/design-tools.png)

**품질 검사**에서 판정과 원인을 고르고, 좌표가 있는 항목을 두 번 클릭해 편집기에서 확인합니다. 아래 데모는 핀 33개, 부품 15개, 네트 9개의 진행률이 모두 100%지만 설계 검토 36건과 미확인 23건이 남았습니다. 수정 후보가 있으면 떨어진 NC 표식 정리와 PCB 최적화를 따로 선택해 사본에서 비교할 수 있습니다.

Open **Quality check**, filter by grade or cause, then double-click a finding with coordinates to locate it in the editor. All 33 pins, 15 placements and 9 routed nets are complete in this demo, yet 36 findings need review and 23 remain unverified. When candidates exist, select dangling no-connect marker cleanup, PCB optimization or both and compare the resulting copy.

[![설계 진행률, 검토 항목, 원인과 사본 수정 범위 · Quality dashboard](docs/images/quality-dashboard.png)](docs/images/quality-dashboard.png)

## 언어와 환경 설정 · Language and preferences

**설정 → 환경 설정 → Fenrir**에서 시스템 기본값을 따르거나 **45개 언어·지역** 중 하나를 선택합니다. 일부 문구에는 기계 번역을 사용했습니다. 외부 서비스 응답과 일부 보고서 내용은 원문으로 표시됩니다.

같은 페이지에서 AI 연결과 창 배치 복원을 설정합니다. AI 연결은 프로젝트 관리자가 열려 있어야 보입니다. 바깥쪽 환경 설정 창의 **확인**을 누르면 적용됩니다. 프로젝트별 규칙과 스킬, AI 작업 따라가기는 **AI 설계 대화 → 설정**에 있습니다.

In **Preferences → Preferences… → Fenrir**, keep the system default or choose from **45 languages and regional variants**. Some interface text is machine-translated. External service responses and parts of reports remain in their original language.

Configure AI connections and window layout restoration on the same page. AI connection settings appear when the project manager is open. Click **OK** in the main Preferences dialog to apply changes. Open **Settings** in AI design chat for project rules, skills and **Follow AI activity**.

## 부품과 라이브러리 · Parts and libraries

회로도와 PCB 편집기의 **Fenrir Live → 부품 검색** 또는 **Ctrl+Shift+J**로 JLCPCB/LCSC 품번이나 제조사 부품명을 검색합니다. 필터는 현재 페이지에 적용됩니다. **라이브러리 추가**를 누르면 KicadPartsCollectors 기반 수집기가 EasyEDA 모델을 변환해 사용자 설정 폴더의 FenrirParts에 심볼과 풋프린트를 등록합니다. 같은 C번호는 재사용합니다. 원본에 모델이 없으면 가져올 수 없습니다. 누락된 부품은 **라이브러리** 탭에서 경로와 파일을 확인하세요. [라이브러리 관리 센터](docs/Fenrir-Guide.ko.md)에서 등록표 백업 방법을 안내합니다.

Press **Ctrl+Shift+J** in either editor or choose **Fenrir Live → Find components**. Search by manufacturer part number or JLCPCB/LCSC code. Filters apply to the current page. **Add Library** uses the KicadPartsCollectors importer to convert available EasyEDA models and register symbols and footprints in FenrirParts. An existing C-number is reused. If components are missing, open **Library**. The [English guide](docs/Fenrir-Guide.en.md) explains how to distinguish a broken link from a missing file and how to back up your library tables.

로컬 AI는 등록된 부품을 찾지 못하면 `search_catalog_parts`와 `import_catalog_part`를 사용합니다. 검색어와 부품 번호는 외부 서비스로 전송됩니다. 프로젝트의 핀, 패드, 네트 정보가 확인된 경우 기존 배치·배선 도구로 이어서 작업합니다.

If a part is missing locally, AI can use `search_catalog_parts` and `import_catalog_part`. Search terms and part numbers are sent to external services. Placement and routing can continue once the pins, pads and nets are identified.

<details>
<summary>선택 사항 · JLCPCB API setup</summary>

공식 상세 API를 쓰려면 설치 폴더에서 `bin\parts\fenrir-parts.exe configure "JLCPARTS.zip"`을 실행합니다. ZIP 최상위의 `.env.local`에서 JLCPCB_APP_ID, JLCPCB_ACCESS_KEY, JLCPCB_SECRET_KEY만 읽어 조회에 성공하면 현재 Windows 계정의 자격 증명 관리자에 `Fenrir/JLCPCB`로 저장합니다. 키 없이도 공개 검색을 사용할 수 있습니다. 키를 삭제하려면 자격 증명 관리자에서 이 항목을 제거합니다.

Public search works without credentials. To use the detailed API, run `bin\parts\fenrir-parts.exe configure "JLCPARTS.zip"` in the installation directory. It reads only `JLCPCB_APP_ID`, `JLCPCB_ACCESS_KEY` and `JLCPCB_SECRET_KEY` from `.env.local` at the ZIP root. After a successful query, it saves them under `Fenrir/JLCPCB` in Windows Credential Manager for the current user. Remove that entry to delete the credentials.

</details>

## 검증 범위와 제한 · What has been tested

v0.1.317 Windows 빌드에서 45개 언어·지역을 차례로 선택해 AI 설계 대화 메뉴가 해당 언어로 바뀌는지 확인했습니다. 모든 번역 문장을 사람이 검수한 것은 아닙니다.

On Windows, we selected all 45 languages and regional variants in v0.1.317 and checked the AI design chat menu label after each switch. Individual translations have not all been reviewed by a person.

설계 조건과 데이터시트, STM32CubeMX 핀 설정, ngspice 분석 결과를 비교할 수 있습니다. 텍스트 PDF 추출에는 `pdftotext`, DigiKey 실시간 견적에는 API 인증이 필요합니다. 배선 진행률이 100%여도 정격, EMC, 기구 간섭과 제조 조건은 별도로 검토하세요.

Compare design inputs with datasheets, STM32CubeMX pin assignments and ngspice results. Text extraction from PDFs requires `pdftotext`. Live DigiKey pricing requires API credentials. Even at 100% routing progress, review component ratings, EMC, mechanical clearances and manufacturing requirements separately.

이전 버전에서 동일 Windows PC의 복수 편집기와 로컬 사내 서버에서 기존 로그인으로 Codex의 저항 추가와 OpenCode Go의 PCB 배선을 확인했습니다.
OpenCode Go의 첫 좌표 계산에서 발생한 오차를 줄이기 위해 서버에 대각선 끝점 고정 옵션을 추가했습니다. 새 ECC83 사본에서 자연어로 C1에서 P3까지 배선을 요청해 옵션 선택과 두 저장본의 좌표 일치를 확인했습니다. 이 세션은 채팅 작업 내역 표시 검사에서 중단되어 재시작과 되돌리기는 별도 MCP 세션에서 확인했습니다. 최초 로그인과 여러 PC의 장시간 협업은 별도 검증이 필요합니다.

Earlier tests with existing logins, multiple editors and a local team server on one Windows PC covered a resistor added by Codex and PCB routing by OpenCode Go. An initial coordinate error led to a server option for fixing diagonal endpoints. On a fresh ECC83 copy, the C1-to-P3 routing request selected that option and coordinates matched in both saved designs. A chat-history test interrupted the session, so restart and undo were checked in a separate MCP session. First-time login and sustained collaboration across PCs still need verification.

## 업데이트 · Updates

Fenrir는 시작할 때 하루에 한 번까지 새 버전을 확인합니다. **도움말 → Fenrir 업데이트 확인**에서 직접 확인할 수도 있습니다. v0.1.317 이하에서는 부분 업데이트를 사용하려면 먼저 최신 MSI를 설치하세요.

이후에는 프로그램과 기본 라이브러리의 변경 내역, 남은 다운로드 용량을 확인하고 각각 선택할 수 있습니다. 중단된 다운로드는 같은 버전을 다시 요청하면 이어집니다. 적용 전에 작업을 저장하고 Fenrir 창과 직접 실행한 서버를 닫으세요. 업데이트 도구는 Ed25519로 서명된 목록 정보를 확인하고 파일마다 SHA-256을 대조합니다. 교체 또는 실행 확인에 실패하면 이전 파일을 복원합니다. 변경분을 사용할 수 없을 때는 전체 MSI를 사용할지 다시 묻습니다.

Fenrir checks for updates at startup at most once a day. To check manually, use **Help → Check for Fenrir updates**. On v0.1.317 or earlier, install the latest MSI once to enable partial updates.

For subsequent releases, review the changes and remaining download size, then choose the application and stock libraries independently. Request the same update again to resume a partial download. Save your work and close Fenrir windows and any servers you started manually before applying changes. The updater authenticates the file list through Ed25519-signed metadata and checks each changed file against its SHA-256 digest. It restores the previous files if replacement or startup checks fail. If a partial update is unavailable, it asks before using the full MSI.

## 소스와 라이선스 · Source and licenses

설치 버전의 소스와 빌드 스크립트는 [릴리즈 첨부 파일](https://github.com/murse2000/Fenrir-Releases/releases)에서 `Fenrir-<버전>-source.zip`을 받으세요. GitHub가 배포 저장소에서 자동 생성하는 압축 파일에는 안내 문서만 들어 있습니다. 대응 소스에는 `kicad/`의 KiCad 라이선스와 저작자 정보, `dependency-sources/`의 AGPL-3.0 EasyEDA 변환기 소스가 있습니다. 설치 폴더의 `licenses`에서 포함된 라이브러리의 저작권과 라이선스를 확인할 수 있습니다.

For the corresponding source and build scripts, download **Fenrir-&lt;version&gt;-source.zip** from the [release assets](https://github.com/murse2000/Fenrir-Releases/releases). GitHub’s automatically generated archives contain the release repository documentation only. The source archive includes KiCad license and attribution files under `kicad/` and the source for the AGPL-3.0 EasyEDA converter under `dependency-sources/`. The installation folder contains a `licenses` directory with attribution and license information for the bundled libraries.

[v0.1.321 대응 소스 다운로드 / Download the source ZIP](https://github.com/murse2000/Fenrir-Releases/releases/download/v0.1.321/Fenrir-0.1.321-source.zip)
