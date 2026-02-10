# OpenClaw Main Code Notes

- 1번: `main_code1.md` (가능 여부 판단: planner + capabilities)
- 2번: `main_code2.md` (가능 시 실행 경로: toolRunner/skillRunner)
- 3번: `main_code3.md` (불가 시 재계획: replan + fallback)
---
- 4번: `main_code4.md` (정책 체크 시점: pre-plan/pre-exec/post-exec)
- 5번: `main_code5.md` (결과 회신: session.replyTarget + channel adapter)
---

## 최종 IDEA 정리 ##
- openClaw에서 스킬/툴/대안 을 찾아가는 과정은
**사람과 llm이 대화하면서 결과를 얻어내는 도출 과정**을 요약해둔 것이다.

1. 스킬/툴
 - 내가 가진 프로그램으로 해결할 수 있는 경우
2. 대안
 - 그렇지 않은 경우
   1) 새로운 스킬/툴을 설치, 생성, 다운로드 할 것인가?
   2) 직접 조작하여 할 것인가?
    - 웹 조작
    - cli 명령어 조작
    - 각 프로그램들을 조작하는 방법