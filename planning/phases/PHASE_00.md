# PHASE 00 — 관리 체계 구축

## 공통 실행 절차
1. AGENTS.md, PROJECT_STATE.json, HANDOFF.md, DECISIONS.md, REQUIREMENTS.json, PROJECT_PLAN.md 및 MASTER_BRIEF.md의 관련 절을 읽는다. 선행 단계와 사용자 승인 상태를 확인한다.
2. 적용할 요구사항 ID와 완료 조건을 명시하고 이 단계만 실제 수행한다. 원본과 기존 승인 결과를 보존한다.
3. 산출물을 실제 생성하고 요구사항별 구현 파일 및 검증 증거(경로, 프레임/타임코드)를 기록한다. 시각 미검수는 VERIFIED 금지.
4. 누락을 수정하고 REQUIREMENTS.json 및 MATRIX, PROJECT_STATE.json, HANDOFF.md, 필요시 DECISIONS.md를 갱신한다. PASS/FAIL/BLOCKED/AWAITING_APPROVAL 및 남은 항목을 보고한다. 다음 단계는 시작하지 않는다.

## 작업 범위
기존 명세·코드·사용자 정보·승인 기록을 조사하고 기존 파일과 이번 패키지를 비교한다. 원문이 있다면 모든 실질 요구사항을 대조해 ID를 추가한다. 기존 상태를 실제 증거로 복원하고 없는 항목만 초기화한다. 프로젝트 루트 AGENTS.md 병합 및 경로 확인.

## 필수 산출물
REQUIREMENTS.json, REQUIREMENTS_MATRIX.csv, PROJECT_STATE.json, HANDOFF.md, DECISIONS.md, PROJECT_PLAN.md

## 완료 조건
원문과 요구사항 매핑 및 충돌 보고, 실제 상태 복원 완료. 영상 제작 금지.
