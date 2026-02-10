# OpenClaw 핵심 정리

## 먼저 결론: OpenClaw의 핵심

OpenClaw의 본질은 단순 "LLM에 MCP 툴 몇 개 연결"이 아니라,  
**Gateway 중심으로 세션/라우팅/권한을 통제하고, 에이전트가 Skills + Tools를 조합해 실행하는 운영 시스템**이라는 점이다.

핵심 축:
- Gateway가 세션/라우팅의 source of truth
- Binding으로 멀티 에이전트 분기
- Agent별 tool allow/deny + sandbox 정책
- Skill(행동 지침) + Tool(실행 함수)의 결합 운용

## 네가 적은 1~6 항목 점검

1. 기존 MCP 틀을 벗어남  
-> **대체로 맞음.** MCP를 완전히 부정한다기보다, OpenClaw는 Gateway/채널/세션/라우팅/정책까지 포함한 상위 운영 레이어를 제공한다.

2. 툴만 단순히 호출해주는 구조가 아님  
-> **맞음.** 라우팅/세션 문맥/정책/스킬 지침까지 반영해 행동한다.

3. LLM에게 상황을 인식시키고 필요한 tool, skill들을 동적으로 활용  
-> **맞음.** 시스템 프롬프트 + 세션 컨텍스트 + 로드된 스킬/툴 목록 기반으로 런타임 선택한다.

4. 특히 skill은 동적으로 생성 가능  
-> **맞음(운영 관점).** 새 `SKILL.md`를 추가/설치하고 refresh/restart하면 로드되어 사용 가능하다.

5. tool도 동적으로 생성 가능?  
-> **부분적으로 맞음.**  
- 런타임 중 LLM이 "즉석에서 새로운 타입드 툴"을 바로 발명해 등록하는 모델은 아님  
- 대신 플러그인 설치/활성화로 새 tool을 등록해 확장 가능  
- 일부는 skill frontmatter/설정으로 보강 가능하나, 안정적인 "새 툴 정의"는 플러그인 경로가 정석

6. OpenClaw 스스로 스킬과 툴 생성 가능?  
-> **구분이 필요함.**  
- 스킬: 파일 생성/수정 권한이 있으면 에이전트가 `SKILL.md`를 작성하게 해서 사실상 "생성" 가능  
- 툴: 코드(플러그인) 작성 + 설치/활성화 + 재시작/설정 반영 단계가 필요해서, 완전 자동이라기보다 **승인/운영 절차 포함 반자동 생성**에 가깝다

## 네가 제시한 흐름이 맞는가?

제시한 흐름:
`LLM -> Tool 없어? -> Skill 없어? -> LLM -> 이렇게 하면 될 것 같은데? -> 설치/검색/조작`

판정:
- **방향은 맞다.**
- 다만 실제로는 아래가 더 정확하다.

```text
LLM
 -> 현재 허용된 Tool/Skill로 해결 가능한가?
    -> 가능: 바로 실행
    -> 불가: 대안 탐색(설치/위임/다른 채널/사용자 승인 요청)
 -> 정책(allow/deny, sandbox, 권한) 통과 시만 실행
 -> 결과 회신
```

즉, OpenClaw는 "없으면 알아서 다 깔아버리는 자동 실행기"라기보다  
**정책 경계 안에서 필요한 확장을 제안/수행하는 에이전트 운영 플랫폼**에 가깝다.

## 한 줄 요약

OpenClaw의 강점은 "툴 호출"이 아니라, **세션-라우팅-정책-확장(Skills/Plugins)을 하나의 운영 모델로 묶은 것**이다.

## 참고

- https://docs.openclaw.ai/concepts/system-prompt
- https://docs.openclaw.ai/tools
- https://docs.openclaw.ai/tools/skills
- https://docs.openclaw.ai/tools/creating-skills
- https://docs.openclaw.ai/plugins
- https://docs.openclaw.ai/plugins/agent-tools
