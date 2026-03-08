# Claude API — Streaming

Use streaming when: output may be long, `max_tokens` is large, or you want real-time display. Use `.get_final_message()` / `.finalMessage()` to get the complete response without handling individual events.

---

## Quick Start

### Python
```python
with client.messages.stream(
    model="claude-opus-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Write a story"}]
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)

    final = stream.get_final_message()
    print(f"\nTokens: {final.usage.output_tokens}")
```

### TypeScript
```typescript
const stream = client.messages.stream({
  model: "claude-opus-4-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Write a story" }],
});

for await (const event of stream) {
  if (event.type === "content_block_delta" && event.delta.type === "text_delta") {
    process.stdout.write(event.delta.text);
  }
}

const final = await stream.finalMessage();
console.log(`Tokens: ${final.usage.output_tokens}`);
```

---

## Async (Python)

```python
async with async_client.messages.stream(
    model="claude-opus-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Write a story"}]
) as stream:
    async for text in stream.text_stream:
        print(text, end="", flush=True)
```

---

## Streaming with Extended Thinking

Use `thinking: {type: "adaptive"}` on Opus 4.6 / Sonnet 4.6 (not `budget_tokens`).

### Python
```python
with client.messages.stream(
    model="claude-opus-4-6",
    max_tokens=16000,
    thinking={"type": "adaptive"},
    messages=[{"role": "user", "content": "Analyze this problem"}]
) as stream:
    for event in stream:
        if event.type == "content_block_start":
            if event.content_block.type == "thinking":
                print("\n[Thinking...]")
            elif event.content_block.type == "text":
                print("\n[Response:]")
        elif event.type == "content_block_delta":
            if event.delta.type == "thinking_delta":
                print(event.delta.thinking, end="", flush=True)
            elif event.delta.type == "text_delta":
                print(event.delta.text, end="", flush=True)
```

### TypeScript
```typescript
const stream = client.messages.stream({
  model: "claude-opus-4-6",
  max_tokens: 16000,
  thinking: { type: "adaptive" },
  messages: [{ role: "user", content: "Analyze this problem" }],
});

for await (const event of stream) {
  if (event.type === "content_block_start") {
    if (event.content_block.type === "thinking") console.log("\n[Thinking...]");
    else if (event.content_block.type === "text") console.log("\n[Response:]");
  } else if (event.type === "content_block_delta") {
    if (event.delta.type === "thinking_delta") process.stdout.write(event.delta.thinking);
    else if (event.delta.type === "text_delta") process.stdout.write(event.delta.text);
  }
}
```

---

## Streaming in a Tool Use Loop

Use `stream()` + `get_final_message()` per iteration instead of `.create()`.

### Python
```python
while True:
    with client.messages.stream(
        model="claude-opus-4-6",
        max_tokens=4096,
        tools=tools,
        messages=messages
    ) as stream:
        for text in stream.text_stream:
            print(text, end="", flush=True)
        response = stream.get_final_message()

    if response.stop_reason == "end_turn":
        break

    # handle tool_use blocks...
```

### TypeScript
```typescript
// Don't wrap .on() in new Promise() — use stream.finalMessage() instead
while (true) {
  const stream = client.messages.stream({ model: "claude-opus-4-6", max_tokens: 4096, tools, messages });

  stream.on("text", (delta) => process.stdout.write(delta));

  const message = await stream.finalMessage();
  if (message.stop_reason === "end_turn") break;

  // handle tool_use blocks...
}
```

---

## Stream Event Types

| Event | Description | When |
|-------|-------------|------|
| `message_start` | Message metadata | Once at start |
| `content_block_start` | New text/tool_use block begins | Per block |
| `content_block_delta` | Token chunk or tool input chunk | Per token |
| `content_block_stop` | Block complete | Per block |
| `message_delta` | Stop reason + usage | Near end |
| `message_stop` | Message complete | Once at end |

---

## Best Practices

- Always use `flush=True` (Python) or `process.stdout.write()` (TS) for real-time display
- Use `.get_final_message()` / `.finalMessage()` — don't manually wire `.on()` events into a Promise
- For 128K max_tokens on Opus 4.6, streaming is required to avoid HTTP timeouts
- Handle `message_delta` event to capture token usage and stop reason
