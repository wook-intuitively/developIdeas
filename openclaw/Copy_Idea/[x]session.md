# 세션 분리 정리 (OpenClaw 관점)

## 1. 세션이란?

- 네가 인터넷에서 보던 "로그인 세션"과 완전히 같은 개념은 아니고, **대화/작업 컨텍스트를 묶는 단위**에 더 가깝다.
- OpenClaw에서는 Gateway가 `session key`를 기준으로 대화 상태를 조회/저장한다.
- 즉, "하나의 동작 스레드"라는 이해는 맞다. 다만 핵심은 인증 토큰이 아니라:
  - 누가(account/peer)
  - 어디서(channel/guild/thread)
  - 어떤 agent에 연결되어 있는지
  를 기준으로 컨텍스트를 분리하는 것이다.

요약하면:  
**웹 로그인 세션(인증 중심)** + **대화 스레드(문맥 중심)** 중에서, OpenClaw는 문맥 중심 세션에 더 가깝다.

## 2. 세션 분리

### 보통 세션 분리에서 선택하는 기준

- 사용자 단위: user/account별 분리
- 채널 단위: Discord channel/DM/thread별 분리
- 에이전트 단위: agent(workspace, tool policy)별 분리
- 테넌트 단위: guild/team/project별 분리

### 최근 기술/운영 트렌드

- 단순 "로그인 세션"보다 **컨텍스트 격리 + 권한 격리**가 중요해짐
- 멀티 에이전트 환경에서 `routing + session key`를 조합해 **결정적 분기**를 구성
- 보안 측면에서 agent별 tool allow/deny + sandbox 정책을 세션 경계와 같이 설계

### OpenClaw에서 왜 이렇게 했을까?

- 구조 요약 기준으로 OpenClaw는 Gateway가 세션/라우팅 source of truth다.
- `bindings.match (channel/accountId/peer/guildId/teamId)` 기반으로 어떤 agent가 처리할지 먼저 결정하고,
- 그 뒤 session key로 상태를 이어가므로:
  - 잘못된 컨텍스트 혼입을 줄이고
  - 멀티 에이전트 분기를 일관되게 유지할 수 있다.

## 3. 여기서 채택한 방식의 이점

- 컨텍스트 오염 방지: 채널/사용자/agent 경계를 명확히 나눠 대화가 섞이지 않음
- 운영 안정성: Gateway에서 세션/라우팅을 함께 관리해 디버깅 포인트가 명확함
- 보안 강화: agent별 sandbox, tool allow/deny를 세션 경계와 맞물려 적용 가능
- 확장성: Discord 외 채널이 늘어나도 key/bindings 규칙으로 동일 패턴 확장 가능
- 위임/협업 용이: `sessions_spawn`, `sessions_send` 같은 방식으로 다른 agent에게 안전하게 컨텍스트 전달 가능

## 내가 차용할 아이디어

- 세션 분리 기준을 최소 3축으로 설계: `channel + peer/user + agent`
- 라우팅은 채널명 하드코딩보다 `bindings` 같은 선언형 규칙으로 관리
- fallback 표준화:
  - 1차: 다른 agent로 위임 (`sessions_spawn`류)
  - 2차: 사용자에게 가능한 채널/방식 안내
