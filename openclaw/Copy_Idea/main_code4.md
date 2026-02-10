# 4) 정책 확인은 맨 마지막에 붙이면 되나?

완전 마지막 1회만 체크하면 늦다.  
실무적으로는 **3지점 체크**가 안전하다.

```ts
function prePlanPolicyFilter(ctx: AgentContext): CapabilitySet {
  // 계획 전에 노출 가능한 tool/skill만 LLM에 보여줌
  return filterByPolicy(ctx.allCapabilities, ctx.policy);
}

function preExecuteGuard(action: PlannedAction, policy: Policy): void {
  // 실행 직전 재검증 (TOCTOU 방지)
  enforceActionPolicy(action, policy);
}

function postExecuteGuard(result: ActionResult, policy: Policy): ActionResult {
  // 결과 마스킹/레드액션
  return sanitizeResult(result, policy);
}
```

요약:
- 너 말대로 "메서드로 붙이는 건 맞는데"
- 맨 마지막 한 번이 아니라 `계획 전 -> 실행 직전 -> 실행 후`가 일반적이다.
