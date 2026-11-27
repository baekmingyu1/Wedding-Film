# PHASE 14 — 독립 QA 및 개선

## 공통 실행 절차
1. AGENTS.md, PROJECT_STATE.json, HANDOFF.md, DECISIONS.md, REQUIREMENTS.json, PROJECT_PLAN.md 및 MASTER_BRIEF.md의 관련 절을 읽는다. 선행 단계와 사용자 승인 상태를 확인한다.
2. 적용할 요구사항 ID와 완료 조건을 명시하고 이 단계만 실제 수행한다. 원본과 기존 승인 결과를 보존한다.
3. 산출물을 실제 생성하고 요구사항별 구현 파일 및 검증 증거(경로, 프레임/타임코드)를 기록한다. 시각 미검수는 VERIFIED 금지.
4. 누락을 수정하고 REQUIREMENTS.json 및 MATRIX, PROJECT_STATE.json, HANDOFF.md, 필요시 DECISIONS.md를 갱신한다. PASS/FAIL/BLOCKED/AWAITING_APPROVAL 및 남은 항목을 보고한다. 다음 단계는 시작하지 않는다.

## 작업 범위
새 세션 권장. 기존 VERIFIED를 무조건 믿지 말고 원문/요구사항/실제 결과를 대조한다. MASTER_BRIEF 7절 기준으로 디자인·모션·전환·기술 오류를 중요도별로 분류하고 실제 수정 및 재렌더.

## 필수 산출물
INDEPENDENT_QA_REPORT.md, REQUIREMENT_GAP_REPORT.md, 수정 전후 비교, 수정된 미리보기

## 완료 조건
필수 증거 확보 및 심각 오류 해결. 승인된 디자인에 영향을 주는 수정은 재승인 필요.
