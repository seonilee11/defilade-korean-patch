# Defilade 한국어 패치 + HSLABS 전술 메뉴

Korean localization and single-player tactical menu for **Defilade**.

![cover](images/cover_combined.png)

v0.2.0 · Windows · Early Access 정식판 · 필요: [DefiladeSE](#설치) (모드 로더)

## 다운로드

[Releases](../../releases) 페이지에서 받으세요.

| 파일 | 내용 |
|---|---|
| `Defilade_Korean_Patch_and_Tactical_Menu_HSLABS.zip` | 한국어 패치 + 전술 메뉴 (통합) |
| `Defilade_Korean_Patch_HSLABS_v0.2.0.zip` | 한국어 패치만 |
| `Defilade_HSLABS_Tactical_Menu_v0.2.0.zip` | 전술 메뉴만 |

## 한국어 패치

- 게임 파일에서 직접 추출한 영어 문장 약 9,500개를 한국어로 옮겼습니다.
- 메뉴, 전투 HUD, 건물·유닛 정보, 교육과 도움말, 전투 보고까지 번역했습니다.
- 계급과 부대는 한국군 명칭을 씁니다. (분대·소대·중대, 병장·하사·중위 등)
- 글꼴, 굵게, 자간을 조절할 수 있습니다. (F9 → 한국어 패치)
- 게임 원본 파일은 건드리지 않습니다.

![HUD](images/screenshot_korean_hud.jpg)

## HSLABS 전술 메뉴 (선택)

싱글플레이용 치트·샌드박스 메뉴입니다. 전투 중 **F8**로 엽니다. 처음부터 새로 만든 모드입니다.

- 자원 무한, 즉시 생산·건설, 연구 모두 완료, 병력 상한
- 병사·차량·건물 무적, 탄약 무한, 제압 무시, 선택 유닛만 무적
- 맵을 클릭한 곳에 분대·차량·헬기 소환, 공습·포격
- 다음 웨이브 부르기, 웨이브·티켓·사기 조정, 난이도 비율
- 전장 정보, 안개 걷기, 게임 속도 0.1~4배, HUD 숨기기·카메라 시점
- 프리셋 저장, Ctrl+1~9 단축키
- 온라인 멀티플레이에서는 자동으로 잠깁니다.

![menu](images/screenshot_tactical_menu.jpg)

## 설치

1. 모드 로더 **DefiladeSE**를 먼저 설치합니다.
2. Steam 라이브러리에서 Defilade 우클릭 → 관리 → 로컬 파일 보기로 게임 폴더를 엽니다.
3. 받은 zip을 그 폴더(`Defilade.exe`가 있는 곳)에 풉니다.

```
Defilade\
  Defilade.exe
  mods\
    DefiladeSE\
    korean_language\     ← 한국어 패치
    hslabs_tactical\     ← 전술 메뉴 (원할 때만)
```

4. 게임을 실행하고 옵션 → LANGUAGE 에서 **한국어**를 누릅니다.

**제거:** `mods` 폴더에서 `korean_language`, `hslabs_tactical` 폴더를 지우면 됩니다.

## 알아 둘 점

- 한국어 패치는 게임의 '简体中文' 언어 칸을 빌려 씁니다. 패치를 켜 둔 동안에는 중국어 대신 한국어가 나옵니다.
- 게임 업데이트로 새 문장이 생기면 그 부분은 영어로 보일 수 있습니다.
- 전술 메뉴의 웨이브·티켓·사기·연구 기능은 일부 모드에서 작동하지 않을 수 있습니다.

## 번역 방식

게임 파일에서 영어 원문을 직접 뽑아 AI(Claude)의 도움으로 옮겼습니다. 용어집은 제작자가 정했고, 게임 화면에서 직접 확인하며 고쳤습니다.
번역 오류는 게임 스크린샷과 함께 [Issues](../../issues)에 남겨 주세요.

## English

Unofficial Korean localization for Defilade (about 9,500 lines extracted directly from the game files), plus an optional single-player cheat and sandbox menu (F8). Requires the DefiladeSE mod loader. Extract the ZIP next to `Defilade.exe`, then pick 한국어 in Options → LANGUAGE. Translated with AI (Claude) assistance; glossary set and checked in-game by the author.

## 제작 · 권리

제작: 이희선 (HSLABS)

이 저장소와 배포 파일의 번역문, 용어집, 코드, 이미지의 권리는 제작자에게 있습니다 (All rights reserved). 오픈소스 라이선스를 적용하지 않습니다.
허락 없는 재배포·재생성(번역문을 뽑아 다른 모드로 다시 만드는 것 포함)을 금지합니다.

이 모드는 무료이며 수익을 내지 않습니다. 유료 판매, 후원 유도, 광고 수익 등 어떤 수익 창출도 하지 않고, 다른 사람이 이 모드로 수익을 내는 것도 허락하지 않습니다.

No redistribution or re-creation without permission. This mod is free and non-commercial: no paywall, donations or ad revenue, and no commercial use by others. Fan-made project, not affiliated with the developer of Defilade.
