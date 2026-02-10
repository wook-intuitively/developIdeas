# 3) "불가"이면 LLM에게 어떻게 다시 넘기나?

`no_capability`가 나오면, 부족한 점을 명시해서 LLM에게 "대안 계획"을 다시 요청한다.

```ts
async function replanWhenMissingCapability(
  ctx: AgentContext,
  userInput: string,
  missingReason: string
): Promise<Plan> {
  return llm.plan({
    system: "Capability missing. Propose fallback.",
    userInput,
    capabilities: {
      tools: ctx.allowedTools,
      skills: ctx.loadedSkills,
    },
    constraints: {
      canInstall: ctx.policy.allowInstall,
      canDelegate: ctx.policy.allowDelegation,
      allowedChannels: ctx.policy.allowedChannels,
    },
    hint: `missing: ${missingReason}`,
  });
}
```

재계획 결과 예:
- 설치 제안: "plugin X 설치 필요"
- 위임 제안: "`sessions_spawn`으로 ops-agent에 넘김"
- 채널 전환 제안: "이 작업은 DM에서만 허용"
- 사용자 승인 요청: "권한 상승 필요"

질문:
- 불가일 경우 코드에서 다시 llm에게 넘길 것 같은데, 어떻게 넘겨?

답변:
- `llm.plan()`을 한 번 더 호출한다. 이때 첫 시도 실패 사유(`missingReason`)와 정책 제약(`canInstall`, `canDelegate`, `allowedChannels`)을 같이 넣는다.
- 즉 "원래 요청 + 실패 이유 + 현재 가능한 대안 범위"를 묶어서 재질문(replan)하는 구조다.
- 재계획 결과는 보통 `설치`, `위임`, `채널 변경 안내`, `사용자 승인 요청` 중 하나로 떨어진다.
