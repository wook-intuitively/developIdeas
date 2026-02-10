# OpenClaw Binding 설계 정리

> 목표: "라우팅의 핵심은 binding 설계"라는 말이 정확히 무엇인지, 실제 동작 순서와 함께 이해한다.

## 1) Binding이란?

- `binding`은 **특정 입력 이벤트(채널/계정/대화상대/서버 등)를 어떤 agent로 보낼지 결정하는 라우팅 규칙**이다.
- OpenClaw Gateway는 이벤트를 받으면, bindings를 순서대로 검사해서 **처음 매칭되는 규칙**으로 agent를 선택한다.
- 즉, binding은 단순 if문이 아니라, 멀티 에이전트 시스템의 "트래픽 분배 정책"이다.

## 2) 왜 핵심인가?

- 같은 Discord라도 `#assistant`, `#ops`, DM, 특정 guild마다 담당 agent를 다르게 분리할 수 있다.
- 정책(권한, 도구 허용 범위, 데이터 접근 범위)을 agent 단위로 관리하므로, **라우팅이 곧 보안 경계**가 된다.
- 세션 키와 결합되어 대화 연속성(컨텍스트 유지 범위)도 바뀐다.

## 3) Binding의 기본 형태

```yaml
gateway:
  bindings:
    - match:
        channel: discord
        accountId: "main-bot"
        guildId: "1234567890"
        peer: "channel:assistant-room"
      target:
        workspace: "agents/team-agent"
        sessionStore: "sessions/team"
```

- `match`: 어떤 이벤트를 잡을지 정의
- `target`: 매칭되면 어디(agent workspace, session store)로 보낼지 정의

## 4) 매칭 키(자주 쓰는 것)

- `channel`: 소스 채널 타입 (예: `discord`, `telegram`)
- `accountId`: 어떤 봇/연결 계정으로 들어온 이벤트인지
- `peer`: 대화 상대 식별자 (DM 사용자, 그룹/채널/스레드 등)
- `guildId`/`teamId`: Discord 서버나 팀 단위 식별

실무적으로는 `channel + accountId + peer(+guildId)` 조합을 가장 많이 쓴다.

## 5) 동작 순서 (중요)

OpenClaw 라우팅은 결정적(deterministic) 순서로 동작한다.

1. 이벤트 수신 (Discord Adapter -> Gateway)
2. canonical session key 계산/조회
3. bindings를 **정해진 순서대로** 평가
4. 첫 매칭 규칙의 `target`으로 라우팅
5. 해당 agent 런타임에서 모델/툴 실행
6. 같은 채널로 응답 전송

핵심은 "**첫 매칭 우선(first match wins)**"이다.

## 6) 네가 정리한 예시를 Binding으로 표현하면

```yaml
gateway:
  bindings:
    - match:
        channel: discord
        peer: "channel:#assistant"
      target:
        workspace: "agents/team-agent"

    - match:
        channel: discord
        peer: "channel:#ops"
      target:
        workspace: "agents/ops-agent"
```

주의:
- 실제 운영에서는 `#assistant` 같은 이름 문자열보다, **ID 기반(peer/guild/channel ID)**로 고정하는 편이 안전하다.
- 채널명이 바뀌면 이름 매칭 라우팅이 깨질 수 있다.

## 7) Fallback 설계 패턴

- 패턴 A: 마지막에 catch-all binding 하나 두기
- 패턴 B: 권한 부족 시 agent가 `sessions_spawn`/`sessions_send`로 다른 agent에 위임
- 패턴 C: 위임도 불가하면 사용자에게 대체 요청 채널 안내

## 8) 설계 체크리스트

- 라우팅 기준은 이름이 아니라 ID 중심인가?
- 민감 기능은 전용 agent로 분리했는가?
- bindings 순서가 의도대로 배치되어 있는가? (더 구체적인 규칙을 위에)
- 매칭 실패 시 fallback 경로가 있는가?
- 세션 저장소 분리가 필요한 agent는 분리했는가?

## 9) 한 줄 정리

Binding 설계는 "누가 어떤 요청을 처리할지"를 넘어서, OpenClaw 시스템의 **권한 경계 + 세션 경계 + 운영 안정성**을 결정하는 핵심 레이어다.

## 참고

- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/concepts/channel-routing
- https://docs.openclaw.ai/start/getting-started
- https://github.com/openclaw/openclaw
