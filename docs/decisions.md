# 제작 결정과 참조 원칙

## 사용자 결정
- 기존 포켓몬처럼 필드를 탐사하고 턴제 배틀을 하는 2D 게임.
- RPG Maker XP를 추후 구매하고 Pokémon Essentials를 기반으로 제작.
- 설정과 데이터를 저장하여 이후 작업에서 재사용.
- 울트라홀을 통해 기존 포켓몬도 다른 차원으로 유입된다는 설정.

## 원본 참조
- RPG Maker XP: https://www.rpgmakerweb.com/products/rpg-maker-xp
- Pokémon Essentials: https://github.com/Maruno17/pokemon-essentials
- 확인한 README: https://github.com/Maruno17/pokemon-essentials/blob/master/README.md
- 확인 시점: 2026-12-04
- README 파일 SHA: 01f6dcaec0213cccad94497c81f9eeaac60cfdd9

현재 master README는 v22 기반이라고 설명한다. 이는 최신 안정 배포판 여부를 단정하는 기록이 아니다.
README의 사용 절차는 전체 Essentials v22 패키지를 별도로 확보한 뒤 저장소 파일을 그 안에 배치하는 방식이다.
이 저장소는 Audio, Graphics 등 일부 실행 자료를 포함하지 않으므로 저장소만 내려받아 완전한 게임이 준비된다고 가정하지 않는다.
실제 기반 버전은 전체 배포본과 필요한 플러그인의 호환성을 확인한 뒤 고정한다.

## 저장과 변경
- 사용자 지정 전용 저장소: https://github.com/star0905/ultra-raiders (2026-12-05).
- 원본 Essentials 저장소와 다른 과제 저장소를 이 프로젝트의 저장 대상으로 사용하지 않는다.
- 이 저장소의 docs에 기획, data에 기획 데이터, CHANGELOG에 변경 이유를 기록한다.
- 사용자가 명시한 내용은 confirmed, 검토 질문은 under_review, 응답에서 나온 아이디어는 proposal, 정해지지 않은 사항은 undecided로 구분한다.
- 매번 자동 동기화되는 시스템은 아직 구성하지 않았다.
