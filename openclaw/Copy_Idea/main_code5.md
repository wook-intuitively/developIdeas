# 5) 결과 회신은 어디 주소로 어떻게 보내나?

Gateway에서 이미 채널 이벤트 메타데이터(`channel`, `accountId`, `peer`, `thread`)를 갖고 있고,  
이걸 `replyTarget`으로 세션 상태에 보관한 뒤 provider adapter로 보낸다.

```ts
type ReplyTarget = {
  channel: "discord" | "telegram";
  accountId: string;
  peer: string;      // DM user, channel id, thread id 등
  threadId?: string;
};

async function sendReply(ctx: AgentContext, text: string) {
  const target = ctx.session.replyTarget; // 세션에 저장된 회신 대상
  await channelAdapter.sendMessage(target, { text });
}
```

요약:
- "어디로 보낼지"는 세션/이벤트 메타데이터에 이미 있음
- agent는 보통 `sendReply()`만 호출
- 실제 전송은 Discord/Telegram adapter가 API 호출로 처리
