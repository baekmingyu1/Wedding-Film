# PHASE 08 — 고급 모션그래픽

## 공통 실행 절차
1. AGENTS.md, PROJECT_STATE.json, HANDOFF.md, DECISIONS.md, REQUIREMENTS.json, PROJECT_PLAN.md 및 MASTER_BRIEF.md의 관련 절을 읽는다. 선행 단계와 사용자 승인 상태를 확인한다.
2. 적용할 요구사항 ID와 완료 조건을 명시하고 이 단계만 실제 수행한다. 원본과 기존 승인 결과를 보존한다.
3. 산출물을 실제 생성하고 요구사항별 구현 파일 및 검증 증거(경로, 프레임/타임코드)를 기록한다. 시각 미검수는 VERIFIED 금지.
4. 누락을 수정하고 REQUIREMENTS.json 및 MATRIX, PROJECT_STATE.json, HANDOFF.md, 필요시 DECISIONS.md를 갱신한다. PASS/FAIL/BLOCKED/AWAITING_APPROVAL 및 남은 항목을 보고한다. 다음 단계는 시작하지 않는다.

## 작업 범위
MASTER_BRIEF 5절 중 패럴랙스, 가상 카메라, 레이어 구성, 그리드 모핑, 전경 깊이, 키네틱 타이포, 손글씨, 두들, 종이 콜라주, 에디토리얼 모션을 구현한다. 프레임 기반 이징, 시간차, 보조 모션, 방향성 블러 검증.

## 필수 산출물
MOTION_COMPONENT_CATALOG.md, 코드, 효과별 3~5초 테스트, 연속 프레임, 기존 대비 비교

## 완료 조건
효과별 고유 동작 검증. 동일 scale/opacity/translate 이름만 변경 금지. 실패/대체 기록.
