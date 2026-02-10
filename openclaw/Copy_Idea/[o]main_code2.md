# 2) "가능"이면 코드에서 무엇을 하나?

`plan.kind`가 `tool` 또는 `skill`이면 바로 실행기로 보낸다.

** 미리 등록된 메서드 리스트에서 List<Skill>, List<Tool> name으로 찾아서 메서드 실행시켜준다. **

---
# 예시

```ts
async function executePlannedAction(ctx: AgentContext, plan: Plan): Promise<ActionResult> {
  if (plan.kind === "tool") {
    return toolRunner.run({
      toolName: plan.toolName,
      args: plan.args,
      sessionId: ctx.sessionId,
    });
  }

  if (plan.kind === "skill") {
    return skillRunner.run({
      skillName: plan.skillName,
      input: plan.input,
      sessionId: ctx.sessionId,
    });
  }

  return { ok: false, error: "No executable action" };
}
```

요약:
- 가능 판정이면 `toolRunner`/`skillRunner`로 즉시 실행
- 실행 결과(`stdout`, 구조화 응답, 에러)를 다음 턴 LLM 입력으로 다시 합성할 수 있음

질문:
- 이거야말로 그냥 switch문으로 분기해서 skill, tool 로 보내는 분기 역할이구나?

답변:
- 맞다. 본질적으로는 `plan.kind` 기준 분기(switch/if)로 실행 경로를 정하는 디스패처 역할이다.
- 다만 실제 구현에서는 분기 전에 정책 재검증, 실행 후 결과 정규화/에러 변환까지 같이 붙는 경우가 많다.

추가 예시: `toolRunner`, `skillRunner` 메서드 형태

```ts
type ToolRunInput = {
  toolName: string;
  args: Record<string, unknown>;
  sessionId: string;
};

type SkillRunInput = {
  skillName: string;
  input: string;
  sessionId: string;
};

type ActionResult =
  | { ok: true; output: string; data?: unknown }
  | { ok: false; error: string; code?: string };

class ToolRunner {
  constructor(
    private toolRegistry: Map<string, (args: Record<string, unknown>, sessionId: string) => Promise<unknown>>
  ) {}

  async run(input: ToolRunInput): Promise<ActionResult> {
    const fn = this.toolRegistry.get(input.toolName);
    if (!fn) return { ok: false, error: `Tool not found: ${input.toolName}`, code: "TOOL_NOT_FOUND" };

    try {
      const data = await fn(input.args, input.sessionId);
      return { ok: true, output: `Tool ${input.toolName} executed`, data };
    } catch (e) {
      return { ok: false, error: String(e), code: "TOOL_EXECUTION_ERROR" };
    }
  }
}

class SkillRunner {
  constructor(
    private skillRegistry: Map<string, (input: string, sessionId: string) => Promise<string>>
  ) {}

  async run(input: SkillRunInput): Promise<ActionResult> {
    const fn = this.skillRegistry.get(input.skillName);
    if (!fn) return { ok: false, error: `Skill not found: ${input.skillName}`, code: "SKILL_NOT_FOUND" };

    try {
      const text = await fn(input.input, input.sessionId);
      return { ok: true, output: text };
    } catch (e) {
      return { ok: false, error: String(e), code: "SKILL_EXECUTION_ERROR" };
    }
  }
}
```
