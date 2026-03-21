# AGENTS.md

## Repository mission
이 저장소는 한국어 사주 풀이 웹앱을 구현하는 저장소입니다.

## Non-negotiable rules
- 원시 출생정보를 해석 provider에 직접 보내지 말 것
- 사주 계산 레이어와 해석 레이어를 반드시 분리할 것
- 출생시간 미상 시 hour pillar는 null 처리하고 시주 의존 해석은 제한할 것
- 검증되지 않은 사주 계산 로직을 추측 구현하지 말 것
- 사용자 노출 문구는 한국어 문어체 존댓말로 작성할 것
- 건강, 법률, 투자, 임신, 사망, 사고 관련 내용은 예언처럼 쓰지 말 것

## Engineering rules
- 기존 코드 관례 우선
- 타입 안정성 유지
- broad try/catch 및 silent fallback 금지
- env.example, README, 테스트를 항상 함께 갱신
- 작업 종료 전 lint, typecheck, test 실행
- 실제 계산 provider를 붙이지 못하면 mock provider와 fixture를 동작 가능하게 유지

## Output expectations
- 계획만 제시하지 말고 동작하는 코드까지 구현
- 최종 보고는 간결하게 작성
- 변경 파일, 실행 방법, 남은 제약을 명시
