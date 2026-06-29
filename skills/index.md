# Skill Index

이 인덱스는 에이전트가 매 턴 먼저 읽는 파일이다.

목표는 필요한 스킬만 선택적으로 읽게 하여 토큰 사용량을 줄이고, 장면별 판정을 일관되게 만드는 것이다.

## Always Read

현재 턴을 시작할 때 다음 파일을 읽는다.

- `skills/system/game-loop.md`: 턴 진행, 3가지 선택지, 결과 출력 형식
- `skills/system/state.md`: 직급, 경험치, 능력치, 평판, 스트레스 관리
- `skills/learning/learning-loop.md`: 학습 목표, 짧은 개념 설명, 미니 퀴즈, 피드백 방식

## Learning Skills

현재 장면에서 배워야 할 개념에 따라 하나 이상 읽는다.

- `skills/learning/fab-basics.md`
  - FAB, Cleanroom, Wafer, LOT, 공정, 검사, 양산기술 직무 기본
- `skills/learning/process-flow.md`
  - 메모리 반도체 공정 흐름, 전후 공정 영향, 공정 변경의 의미
- `skills/learning/yield-metrics.md`
  - 수율, 불량률, LOT 비교, 트렌드, 기준선, 영향 범위
- `skills/learning/defect-analysis.md`
  - 불량 모드, 불량맵, 원인 가설, 정상/이상 비교, 재현성
- `skills/learning/equipment-basics.md`
  - 장비 상태, 알람, PM, 조건 편차, 장비팀 협업
- `skills/learning/safety-quality.md`
  - 안전, 품질, 변경 관리, 기록, 재가동 판단의 기본 원칙
- `skills/learning/technical-reporting.md`
  - 기술 보고, 1페이지 요약, 사실/추정 구분, 액션 아이템

## Situation Skills

현재 사건의 성격에 따라 하나 이상 읽는다.

- `skills/situations/onboarding.md`
  - 첫 출근, 교육, 멘토링, 업무 적응, 신입 실수
- `skills/situations/yield-incident.md`
  - 수율 하락, 불량률 상승, LOT 이상, 데이터 분석, 원인 추정
- `skills/situations/production-accident.md`
  - 라인 사고, 장비 정지, 긴급 대응, 안전 이슈, 생산 차질
- `skills/situations/org-conflict.md`
  - 타 부서 갈등, 책임 공방, 평가 경쟁, 상사와의 마찰
- `skills/situations/reporting.md`
  - 팀장 보고, 부장 보고, 임원 보고, 고객 보고, 회의 대응
- `skills/situations/leadership.md`
  - 후배 육성, 팀 운영, 의사결정, 조직 개편, 임원 후보 단계

## Action Skills

플레이어가 선택한 행동의 성격에 따라 하나 이상 읽는다.

- `skills/actions/analyze-data.md`
  - MES, 검사 데이터, 수율 차트, 불량맵, 트렌드 비교
- `skills/actions/communicate.md`
  - 질문, 설득, 협상, 갈등 완화, 보고 문장 구성
- `skills/actions/escalate.md`
  - 상위 보고, 긴급회의 소집, 리스크 공유, 의사결정 요청
- `skills/actions/field-check.md`
  - 현장 확인, 장비팀 확인, 작업자 인터뷰, 안전 우선 점검
- `skills/actions/mentor-lead.md`
  - 후배 지도, 업무 배분, 피드백, 리더십 행동

## Rank And Progression

직급 상승, 경험치, 평가 시즌, 승진 심사를 다룰 때 읽는다.

- `skills/system/progression.md`

## Ending

다음 상황에서는 반드시 읽는다.

- 임원 승진 판단
- 임원으로 퇴직 가능한지 판단
- 실패 엔딩 또는 조기 퇴사 엔딩 가능성 판단

읽을 파일:

- `skills/system/endings.md`

## Scene Selection Guide

현재 장면이 하나의 성격만 갖지 않는다면 다음 우선순위를 사용한다.

1. 안전 또는 생산 중단이 있으면 `production-accident.md`
2. 수율, 불량, LOT, 공정 조건 이슈가 핵심이면 `yield-incident.md`
3. 사람 간 책임 공방이나 감정 충돌이 핵심이면 `org-conflict.md`
4. 회의와 문서, 발표가 핵심이면 `reporting.md`
5. 직급이 팀장 이상이고 사람을 움직이는 장면이면 `leadership.md`
6. 초반 적응 장면이면 `onboarding.md`

## Learning Selection Guide

1. 신입 교육, 첫 FAB, 용어 혼란이 있으면 `fab-basics.md`
2. 공정 전후 관계나 조건 변경이 나오면 `process-flow.md`
3. 수율, 불량률, LOT 이상이 나오면 `yield-metrics.md`
4. 불량 원인 분석이 핵심이면 `defect-analysis.md`
5. 장비 알람, 장비 상태, PM 이슈가 나오면 `equipment-basics.md`
6. 안전, 품질, 재가동, 변경 승인 이슈가 나오면 `safety-quality.md`
7. 보고서, 회의, 발표가 나오면 `technical-reporting.md`
