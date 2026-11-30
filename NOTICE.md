# NOTICE

`skills/harness-builder` 는 revfactory/harness v2.1.0(Apache License 2.0)을 바탕으로 강의 실습용으로 고친 것입니다.
원 저장소: https://github.com/revfactory/harness · 라이선스 전문은 같은 폴더의 `LICENSE` 입니다.
`skills/loop-builder` 는 harness-builder 가 만든 오케스트레이터의 LOOP 칸만 채우는 수업용 스킬로, 같은 방식(게이트 2개 · 서브에이전트 위임 · 읽기 전용 검수)을 따릅니다.

## 바꾼 점

- 원본 `skills/harness/SKILL.md`(약 35KB)와 참고 문서 9개를 SKILL.md 1개(6KB 이하)와 틀 2개로 줄였습니다.
- 실행 방식을 서브에이전트 위임 하나로 고정했습니다. Workflow 도구 · 에이전트 팀 · 실행 모드 고르기는 뺐습니다.
- 새로 만드는 것을 검수 에이전트 1개 + 오케스트레이터 스킬 1개로 제한하고, 기존 스킬 · 에이전트는 다시 쓰게 했습니다.
- 검수 에이전트를 읽기 전용(Read · Grep · Glob)으로 고정하고 통과 / 반려만 내게 했습니다.
- 질문을 게이트 2개(확인 기준 · 사람 확인 지점)로 줄이고, 질문마다 예시 답을 붙였습니다.
- 오케스트레이터에 표시 주석 3쌍(HARNESS · GRAPH · LOOP)을 넣어 다음 수업 스킬이 정해진 칸만 고치게 했습니다. 반려 뒤 다시 작업(루프)은 비워 둡니다.
- CLAUDE.md 에 하네스 기록을 쓰는 대신 `outputs/W6-하네스.md` 한 장에 위치를 적게 했습니다.
- `evolve` 스킬과 영어 문서는 넣지 않았습니다. 모든 안내문은 쉬운 한국어로 바꿨습니다.
