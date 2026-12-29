# Fenrir

[English](README.en.md) · [라이브러리 관리 센터](docs/Fenrir-Guide.ko.md)

Fenrir는 KiCad 11 기반 회로도·PCB 설계 도구입니다. 실시간 공동 편집, 부품 검색과 AI 설계 도구를 지원합니다.

## Windows x64 설치

[최신 릴리즈](https://github.com/murse2000/Fenrir-Releases/releases/latest)에서 [Fenrir-Windows-x64.msi](https://github.com/murse2000/Fenrir-Releases/releases/latest/download/Fenrir-Windows-x64.msi)를 받으세요. 설계를 저장하고 Fenrir와 개인 서버를 종료한 뒤 설치합니다.

0.1.303부터 시작 시 하루 한 번 새 릴리즈를 확인합니다. 도움말 메뉴에서도 확인할 수 있습니다. 변경 내역을 읽고 동의하면 다운로드하며, 설치 전에 한 번 더 확인합니다. 앱은 Ed25519로 서명된 업데이트 정보와 MSI의 SHA-256을 검증합니다. 이 검증은 Windows Authenticode와 별개입니다.

## 소스와 라이선스

각 릴리즈의 **Fenrir-버전-source.zip**에는 해당 빌드의 소스 코드와 빌드 스크립트가 포함됩니다. GitHub가 자동 생성하는 Source code 링크에는 이 배포 저장소의 안내 문서만 들어 있습니다.

KiCad 기반 편집기 소스의 라이선스 및 저작권은 압축본 안의 kicad/LICENSE 파일과 AUTHORS.txt를 확인하세요. 부품 변환에 사용하는 easyeda2kicad는 AGPL-3.0이며 소스는 dependency-sources에 포함됩니다. 기본 라이브러리의 출처와 라이선스는 설치 폴더의 licenses에 있습니다.
