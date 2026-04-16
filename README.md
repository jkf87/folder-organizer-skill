# 📁 Folder Organizer Skill

> 확장자 기반 범용 폴더 자동 정리 — 중복 감지 · 넘버링 · 평탄화 · 자동 매핑

OpenClaw / Claude Code 에서 사용 가능한 폴더 정리 에이전트 스킬입니다.
어느 폴더에서나 실행 가능하며, 특정 프로젝트에 종속되지 않는 **범용 확장자 기반 분류**를 사용합니다.

## 기능

| 단계 | 작업 |
|------|------|
| 1단계 | SHA256 해시 기반 중복 파일 탐지 → `중복파일보고서.json` |
| 2단계 | 범용 카테고리 넘버링 폴더 생성/변환 |
| 3단계 | 3수준 이상 구조를 2수준으로 평탄화 |
| 4단계 | 루트 파일을 확장자 기준으로 카테고리 폴더에 자동 배치 |
| 5단계 | 완료 보고 |

## 카테고리

```
001-문서          → doc, docx, hwp, pdf, txt, xlsx, pptx ...
002-이미지        → jpg, png, gif, psd, svg, webp ...
003-압축파일      → zip, rar, 7z, tar, gz ...
004-프로그램_설치 → exe, msi, apk, dmg ...
005-미디어        → mp4, mp3, avi, mkv, wav ...
006-소스코드      → js, py, html, css, json, java ...
099-기타          → 위 분류 외 모든 파일
```

## 사용법

### Claude Code 슬래시 커맨드로 사용

```
/organize
```

### OpenClaw 스킬로 사용

```
사용자: Downloads 폴더 정리해줘
AI: [folder-organizer 스킬 자동 실행]
```

### 수동 실행

```powershell
cd C:\Users\username\Downloads
# workflows/organize-downloads.md 의 각 단계 스크립트를 순서대로 실행
```

## 파일 구조

```
folder-organizer-skill/
├── SKILL.md                        # 에이전트 스킬 정의
├── README.md                       # 이 파일
└── workflows/
    └── organize-downloads.md       # 단계별 PowerShell 스크립트
```

## 요구사항

- Windows + PowerShell 5.1+
- 로컬 파일시스템 전용 (클라우드 드라이브 미지원)

## 라이선스

MIT
