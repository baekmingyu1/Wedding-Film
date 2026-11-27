# PHASE 04 — 음악 분석

## 공통 실행 절차
1. AGENTS.md, PROJECT_STATE.json, HANDOFF.md, DECISIONS.md, REQUIREMENTS.json, PROJECT_PLAN.md 및 MASTER_BRIEF.md의 관련 절을 읽는다. 선행 단계와 사용자 승인 상태를 확인한다.
2. 적용할 요구사항 ID와 완료 조건을 명시하고 이 단계만 실제 수행한다. 원본과 기존 승인 결과를 보존한다.
3. 산출물을 실제 생성하고 요구사항별 구현 파일 및 검증 증거(경로, 프레임/타임코드)를 기록한다. 시각 미검수는 VERIFIED 금지.
4. 누락을 수정하고 REQUIREMENTS.json 및 MATRIX, PROJECT_STATE.json, HANDOFF.md, 필요시 DECISIONS.md를 갱신한다. PASS/FAIL/BLOCKED/AWAITING_APPROVAL 및 남은 항목을 보고한다. 다음 단계는 시작하지 않는다.

## 작업 범위
실제 음원 길이, BPM, 비트, 다운비트, 프레이즈, 악기 변화, 에너지, 클라이맥스 및 아웃트로를 분석한다. 30fps 프레임 매핑과 신뢰도 기록. 장면별 음악 큐와 챕터 경계 초안을 제안한다.

## 필수 산출물
AUDIO_ANALYSIS.json, BEAT_MAP.json, MUSIC_CUE_SHEET.csv, 에너지 그래프

## 완료 조건
실제 음원 근거와 초/프레임 일치. 247초와 길이 차이가 있으면 승인 없이 자르거나 반복하지 않는다.
