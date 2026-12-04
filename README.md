# 포켓몬 LEGENDS 울트라 레이더즈 — 기획 자료
초기 기록: 2026-12-04. 저장소 등록: 2026-12-05. 제목은 기존 기획 문서의 작업명이며 변경 가능.

제작 방향은 RPG Maker XP + Pokémon Essentials이다. RPG Maker XP는 추후 구매할 예정이며 아직 설치·구매·프로젝트 실행을 완료한 상태는 아니다.

이 묶음은 대화에서 확인된 설정을 다음 제작 작업으로 전달하기 위한 자료다. 실행 가능한 게임이나 Essentials 배포본이 아니다.

프로젝트 저장소: https://github.com/star0905/ultra-raiders

## 포켓몬 설계실

[포켓몬 설정·능력치 관리 사이트](https://ultra-raiders-dex.crispgibbon.chatgpt.site)

이후 포켓몬 정보 추가·수정은 사이트의 최신 온라인 기록을 먼저 확인한다. 사이트와 GitHub는 자동 동기화되지 않는다. [관리 및 연결 안내](docs/design-archive.md)를 참고한다.

## 인물 기록실

[등장인물·소지 포켓몬 관리 사이트](https://ultra-raiders-cast.crispgibbon.chatgpt.site)

인물별 프로필·관계·파티와 합류 시점을 관리한다. 이후 인물 관련 정보 추가·수정은 사이트의 최신 온라인 기록을 먼저 확인한다. [인물 기록실 관리 안내](docs/character-archive.md).

## 전체 스토리 라인

[전체 줄거리·장·장면 관리 공간](https://ultra-raiders-cast.crispgibbon.chatgpt.site/story)

인물 기록실의 스토리 라인 메뉴에서 전체 개요, 차원별 장과 장면, 인물 연결, 이동 계기를 기록한다. 이후 스토리 수정은 이 공간의 최신 온라인 기록을 먼저 확인한다. [스토리 관리 안내](docs/storyline-workspace.md).

## 자료 위치
- docs/decisions.md: 제작 기반과 변경 기록 원칙
- docs/game-plan.md: 탐사 구조와 조난 튜토리얼
- docs/pokemon-designs.md: 자작 포켓몬과 변형 폼
- docs/battle-rules.md: 독자적인 전투 규칙과 미정 사항
- data/encounters.json: 차원별 기본 등장 포켓몬
- data/project.json: 프로젝트 상태 및 원본 참조
- CHANGELOG.md: 변경 이력

## 후속 작업 순서
1. RPG Maker XP 구매 및 실행 환경 확인.
2. Essentials 전체 배포본과 추가 플러그인 호환 버전 확정.
3. 이 저장소에서 기획과 이후 구현의 변경 이력을 관리.
4. 벌레 차원의 작은 맵 하나와 전투·포획·저장 기능부터 시제품 제작.
5. 코쿨루 한 종을 추가해 새 포켓몬 등록 과정을 검증한 뒤 확장.

## 데이터 주의
JSON은 기획 관리용이며 Essentials의 PBS 문법이 아니다. 엔진 버전을 정한 뒤 해당 버전의 데이터 구조로 변환한다.
사용자 확정과 제안·미정 사항을 구분한다. 수치가 명시되지 않은 종족값, 레벨, 출현율, 기술은 확정으로 취급하지 않는다.
