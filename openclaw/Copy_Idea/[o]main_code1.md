# 1) "허용된 Tool/Skill로 가능한지"는 어디서 판단하나?

핵심은 `planner` 단계다.  
LLM에게 "현재 사용 가능한 tool/skill 목록"을 컨텍스트로 주고, 다음 액션을 고르게 만든다.

```ts
type Plan =
  | { kind: "tool"; toolName: string; args: Record<string, unknown> }
  | { kind: "skill"; skillName: string; input: string }
  | { kind: "no_capability"; reason: string };

async function planNextAction(ctx: AgentContext, userInput: string): Promise<Plan> {
  const capabilities = {
    tools: ctx.allowedTools,   // policy + allowlist 통과된 목록
    skills: ctx.loadedSkills,  // 현재 로드된 skill 목록
  };

  return llm.plan({
    system: "You are an OpenClaw-style planner.",
    userInput,
    capabilities,
    session: ctx.sessionState,
  });
}
```

요약:
- "가능/불가"를 코드에서 하드코딩하기보다
- LLM planner가 `capabilities` 목록을 보고 `tool/skill/no_capability` 중 하나를 반환한다.

질문:
- llm.plan이라는 메서드는 llm모델에서 제공하는 함수인가?, 무엇을 사용할 지 선택하게 하는?

답변:
- `llm.plan`은 보통 모델 SDK의 "기본 제공 함수"라기보다, OpenClaw/에이전트 코드에서 만든 래퍼 메서드다.
- 내부적으로는 LLM 호출(예: responses/chat completion)을 수행하고, 출력 형식을 `Plan` 타입으로 파싱한다.
- 맞다. 이 단계의 목적은 "다음에 tool을 쓸지, skill을 쓸지, 아니면 불가인지"를 선택하게 만드는 것이다.

질문:
- llm이 그럼 대답을 줄거고, plan이라는 메서드는 어떻게 짜여있어?

답변:
- 핵심은 3단계다: `프롬프트 구성 -> LLM 호출 -> JSON/스키마 파싱`.
- 즉, LLM의 자유 텍스트를 그대로 쓰지 않고, `Plan` 구조로 강제 변환해서 반환한다.

예시:

```ts
type Plan =
  | { kind: "tool"; toolName: string; args: Record<string, unknown> }
  | { kind: "skill"; skillName: string; input: string }
  | { kind: "no_capability"; reason: string };

const PLAN_SCHEMA = {
  type: "object",
  properties: {
    kind: { enum: ["tool", "skill", "no_capability"] },
    toolName: { type: "string" },
    args: { type: "object" },
    skillName: { type: "string" },
    input: { type: "string" },
    reason: { type: "string" },
  },
  required: ["kind"],
} as const;

async function plan(userInput: string, capabilities: CapabilitySet, session: SessionState): Promise<Plan> {
  const prompt = [
    "Choose next action as JSON only.",
    `tools=${JSON.stringify(capabilities.tools)}`,
    `skills=${JSON.stringify(capabilities.skills)}`,
    `session=${JSON.stringify(session)}`,
    `user=${userInput}`,
  ].join("\n");

  const raw = await llmClient.generate(prompt); // 모델 호출
  const parsed = parseAndValidateJson<Plan>(raw, PLAN_SCHEMA); // 스키마 검증
  return parsed;
}
```

질문3:
- 아 그럼, promp로 저렇게 []를 이용하여 context를 llm에게 보내고, 그 중에 선택하게끔만 하는구나?
근데 자연어가 나올텐데, parseAndValidateJson<Plan> 에서 파싱해주나? 어떤식으로 해주지?

답변3:
- 맞아. 컨텍스트를 넣고 "선택 결과를 구조화해서 내라"는 방식으로 유도하는 게 핵심이야.
- 자연어가 섞일 수 있어서 보통 2가지를 같이 쓴다:
  - 모델 단계: `response_format=json_schema` 같은 구조화 출력 강제
  - 코드 단계: `parseAndValidateJson<Plan>`로 최종 검증
- `parseAndValidateJson<Plan>`은 보통 이렇게 동작한다:  
  1. 텍스트에서 JSON 블록 추출  
  2. `JSON.parse`  
  3. schema validator(예: zod/ajv)로 `Plan` 형태 검사  
  4. 실패 시 재시도(reprompt) 또는 `no_capability`로 fallback

간단 예시:

```ts
function parseAndValidateJson<T>(raw: string, schema: object): T {
  const jsonText = extractFirstJsonObject(raw); // 자연어 섞여도 첫 JSON만 추출
  const data = JSON.parse(jsonText);
  const ok = validateWithAjv(schema, data);
  if (!ok) throw new Error("Invalid plan schema");
  return data as T;
}
```

자세한 예시 (실제 데이터 흐름):

사용자 입력:
- "애플 캘린더에다가 23일 오후 2시에 일정 있음 등록해줘"

가정된 현재 시각/타임존:
- `now`: `2026-02-10T09:00:00+09:00`
- `timezone`: `Asia/Seoul`

planner에 전달되는 payload 예시:

```json
{
  "system": "You are an OpenClaw-style planner. Return JSON only.",
  "instruction": "Pick exactly one: tool | skill | no_capability",
  "userInput": "애플 캘린더에다가 23일 오후 2시에 일정 있음 등록해줘",
  "session": {
    "sessionId": "discord:channel:123456",
    "timezone": "Asia/Seoul",
    "now": "2026-02-10T09:00:00+09:00"
  },
  "capabilities": {
    "tools": [
      {
        "name": "calendar_create_event",
        "description": "Create calendar event",
        "argsSchema": {
          "title": "string",
          "startAt": "ISO-8601 string",
          "endAt": "ISO-8601 string",
          "calendar": "string"
        }
      },
      {
        "name": "calendar_list_events",
        "description": "List events by date range"
      }
    ],
    "skills": [
      {
        "name": "schedule-helper",
        "description": "Extract date/time from Korean natural language"
      }
    ]
  },
  "outputSchema": {
    "kind": ["tool", "skill", "no_capability"],
    "toolName": "string?",
    "args": "object?",
    "skillName": "string?",
    "input": "string?",
    "reason": "string?"
  }
}
```

LLM 예상 응답(성공 케이스, JSON):

```json
{
  "kind": "tool",
  "toolName": "calendar_create_event",
  "args": {
    "title": "일정 있음",
    "startAt": "2026-02-23T14:00:00+09:00",
    "endAt": "2026-02-23T15:00:00+09:00",
    "calendar": "Apple"
  }
}
```

파싱 후 코드에서 받는 값:

```ts
const plan: Plan = {
  kind: "tool",
  toolName: "calendar_create_event",
  args: {
    title: "일정 있음",
    startAt: "2026-02-23T14:00:00+09:00",
    endAt: "2026-02-23T15:00:00+09:00",
    calendar: "Apple",
  },
};
```

LLM이 자연어를 섞어 준 경우(실패 케이스) 예:

```text
좋아요, 애플 캘린더에 등록할게요.
{"kind":"tool","toolName":"calendar_create_event","args":{"title":"일정 있음","startAt":"2026-02-23T14:00:00+09:00","endAt":"2026-02-23T15:00:00+09:00","calendar":"Apple"}}
```

이 경우 처리:
- `extractFirstJsonObject(raw)`가 JSON 부분만 잘라냄
- `parseAndValidateJson<Plan>`가 스키마 검증
- 통과하면 동일하게 `Plan` 객체 반환, 실패하면 reprompt 또는 `no_capability`
