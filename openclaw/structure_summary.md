# OpenClaw 구조 정리 (Discord 채널 기준)

> 목적: 업무/사이드 프로젝트 적용을 위해, 내가 정리한 흐름을 OpenClaw 공식 문서와 GitHub 기준으로 검증한 버전.

## 검증 요약

- 전체 흐름은 **큰 틀에서 맞음**: `채널 수신 -> Gateway -> 라우팅(bindings) -> 선택된 agent 실행 -> 응답 채널로 회신`
- 다만 OpenClaw 공식 용어로는 `Session Manager`, `Router`가 분리 컴포넌트라기보다 **Gateway 내부에서 세션/라우팅을 담당**함
- 라우팅 규칙은 `#assistant` 같은 텍스트 이름보다, 공식적으로는 `bindings.match`의 `channel/accountId/peer/guildId/teamId` 기준이 핵심

## 내가 정리한 흐름 (공식 용어 반영)

```text
[User on Discord]
  -> [Discord Provider Adapter]
  -> [Gateway]
       - 세션 키 계산/조회 (session key)
       - 라우팅 규칙 적용 (bindings)
  -> [Selected Agent Runtime]
       - (옵션) skills/tools 로딩
       - 모델 추론 + tool 호출
  -> [Discord로 응답 반환]
```

## 검증된 구조 (Mermaid)

```mermaid
flowchart TD
    A[User in Discord] --> B[Discord Channel Adapter]
    B --> C[Gateway]
    C --> C1[Session Key 결정/조회]
    C --> C2[Routing via bindings]
    C2 --> D[Agent Runtime: team-agent]
    D --> E{LLM 판단}

    E -->|Skill/Tool 사용 가능| F[Skill Invocation]
    F --> G[Tool Calls]
    G --> H[Discord Reply]

    E -->|권한/정책 제약| I[Policy/Sandbox Check]
    I --> J[Fallback]
    J --> J1[sessions_spawn / sessions_send]
    J --> J2[대체 채널 안내]
```

## 항목별 정확성 체크

| 항목 | 판단 | 근거 |
|---|---|---|
| Discord -> Channel Adapter -> Gateway | 맞음 | Discord 채널이 Gateway를 통해 연결/처리됨 |
| `session_id = discord:channel:<channel_id>` 형태 | 부분 일치 | 공식 문서는 `session key` 개념을 설명하며, DM/그룹/채널별 canonical key 형태를 사용 |
| Session Manager 별도 컴포넌트 | 표현 보정 필요 | 세션 관리는 Gateway가 source of truth로 담당 |
| Router(규칙 기반) | 맞음 | `bindings` 기반의 결정적 라우팅 순서 존재 |
| `if channel == discord && channel_name == #assistant` | 부분 일치 | 공식 라우팅은 `channel/accountId/peer/guildId/teamId` 중심. 이름 기반은 보조/운영 구현 레벨 |
| Agent Attach (세션과 에이전트 바인딩) | 맞음 | 라우팅 결과로 특정 agent workspace/session store 사용 |
| Skill Registry 로딩 | 대체로 맞음 | OpenClaw는 Skills/Tools 구조를 공식 지원 |
| 권한/정책으로 차단 | 맞음 | tool allow/deny, sandbox, per-agent policy 존재 |
| 다른 에이전트로 넘김 (`sessions_spawn`, `sessions_send`) | 맞음 | 공식 도구로 지원 |
| "이 채널에서는 불가, DM으로 요청" 안내 | 추정 가능 | 제품 정책/운영 UX로 흔하지만 문서의 고정 플로우는 아님 |

## 실무 적용 관점에서 핵심 포인트

- 라우팅의 핵심은 **채널명 문자열 매칭이 아니라 bindings 설계**
- 세션 분리는 **agent + channel + peer/group/thread key 설계**로 결정됨
- 보안/권한은 **agent별 sandbox + tools allow/deny**로 강제
- 불가 작업 fallback은 **(1) agent-to-agent 위임 (`sessions_spawn`) (2) 사용자 안내**의 2단으로 설계하는 게 안정적

## 참고 소스

- Getting Started: https://docs.openclaw.ai/start/getting-started
- GitHub README: https://github.com/openclaw/openclaw
- Gateway Architecture: https://docs.openclaw.ai/architecture
- Gateway Configuration (multi-agent/bindings): https://docs.openclaw.ai/gateway/configuration
- Channel Routing: https://docs.openclaw.ai/channels/channel-routing
- Session Management: https://docs.openclaw.ai/session
- Discord Channel Docs: https://docs.openclaw.ai/channels/discord
- Tools (`sessions_spawn`, `sessions_send`): https://docs.openclaw.ai/tools
