# Claude API — Advanced Features

## Extended Thinking

Use `thinking: {type: "adaptive"}` on Opus 4.6 and Sonnet 4.6. `budget_tokens` is deprecated on these models.

### Python
```python
response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=16000,
    thinking={"type": "adaptive"},
    output_config={"effort": "high"},   # low | medium | high | max
    messages=[{"role": "user", "content": "Solve this step by step..."}]
)

for block in response.content:
    if block.type == "thinking":
        print(f"Thinking: {block.thinking}")
    elif block.type == "text":
        print(f"Response: {block.text}")
```

### TypeScript
```typescript
const response = await client.messages.create({
  model: "claude-opus-4-6",
  max_tokens: 16000,
  thinking: { type: "adaptive" },
  output_config: { effort: "high" },
  messages: [{ role: "user", content: "Solve this step by step..." }],
});

for (const block of response.content) {
  if (block.type === "thinking") console.log("Thinking:", block.thinking);
  else if (block.type === "text") console.log("Response:", block.text);
}
```

**Effort levels** (inside `output_config`, not top-level):

| Level | Use |
|-------|-----|
| `low` | Subagents, simple tasks |
| `medium` | Balanced cost/quality |
| `high` | Default — most tasks |
| `max` | Deepest reasoning (Opus 4.6 only) |

**Older models only** (e.g., Sonnet 4.5): Use `thinking: {type: "enabled", budget_tokens: N}` where N < `max_tokens` and N ≥ 1024.

---

## Batches API

Async processing at **50% of standard prices**. Up to 100,000 requests or 256 MB per batch. Results available for 29 days.

### Python
```python
import anthropic
import time
from anthropic.types.message_create_params import MessageCreateParamsNonStreaming
from anthropic.types.messages.batch_create_params import Request

client = anthropic.Anthropic()

# Create batch
batch = client.messages.batches.create(
    requests=[
        Request(
            custom_id="item-1",
            params=MessageCreateParamsNonStreaming(
                model="claude-opus-4-6",
                max_tokens=1024,
                messages=[{"role": "user", "content": "Summarize climate change"}]
            )
        ),
        Request(
            custom_id="item-2",
            params=MessageCreateParamsNonStreaming(
                model="claude-opus-4-6",
                max_tokens=1024,
                messages=[{"role": "user", "content": "Explain quantum computing"}]
            )
        ),
    ]
)

# Poll for completion
while True:
    batch = client.messages.batches.retrieve(batch.id)
    if batch.processing_status == "ended":
        break
    time.sleep(60)

# Retrieve results
for result in client.messages.batches.results(batch.id):
    match result.result.type:
        case "succeeded":
            print(f"[{result.custom_id}] {result.result.message.content[0].text[:100]}")
        case "errored":
            print(f"[{result.custom_id}] Error")
        case "expired":
            print(f"[{result.custom_id}] Expired - resubmit")
```

### TypeScript
```typescript
const batch = await client.messages.batches.create({
  requests: [
    { custom_id: "item-1", params: { model: "claude-opus-4-6", max_tokens: 1024,
        messages: [{ role: "user", content: "Summarize climate change" }] } },
    { custom_id: "item-2", params: { model: "claude-opus-4-6", max_tokens: 1024,
        messages: [{ role: "user", content: "Explain quantum computing" }] } },
  ],
});

// Poll
let b;
while (true) {
  b = await client.messages.batches.retrieve(batch.id);
  if (b.processing_status === "ended") break;
  await new Promise(r => setTimeout(r, 60_000));
}

// Results
for await (const result of await client.messages.batches.results(batch.id)) {
  if (result.result.type === "succeeded") {
    console.log(`[${result.custom_id}] ${result.result.message.content[0].text.slice(0, 100)}`);
  }
}
```

---

## Files API (Beta)

Upload files once, reference by `file_id` across multiple requests. Pass `betas=["files-api-2025-04-14"]`.

### Upload and Use (Python)
```python
# Upload
uploaded = client.beta.files.upload(
    file=("report.pdf", open("report.pdf", "rb"), "application/pdf"),
)

# Use in messages
response = client.beta.messages.create(
    model="claude-opus-4-6",
    max_tokens=1024,
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "Summarize this report."},
            {"type": "document", "source": {"type": "file", "file_id": uploaded.id},
             "citations": {"enabled": True}}
        ]
    }],
    betas=["files-api-2025-04-14"],
)

# Clean up
client.beta.files.delete(uploaded.id)
```

### Upload and Use (TypeScript)
```typescript
import Anthropic, { toFile } from "@anthropic-ai/sdk";
import fs from "fs";

const uploaded = await client.beta.files.upload({
  file: await toFile(fs.createReadStream("report.pdf"), undefined, { type: "application/pdf" }),
  betas: ["files-api-2025-04-14"],
});

const response = await client.beta.messages.create({
  model: "claude-opus-4-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: [
    { type: "text", text: "Summarize this report." },
    { type: "document", source: { type: "file", file_id: uploaded.id } },
  ]}],
  betas: ["files-api-2025-04-14"],
});
```

**Key facts:**
- Max file size: 500 MB | Total storage: 100 GB/org
- File operations are free; content in messages billed as input tokens
- Not available on Bedrock or Vertex AI

---

## Compaction (Long Conversations)

Beta, Opus 4.6 only. Automatically summarizes earlier context when approaching the 200K token limit. Requires beta header `compact-2026-01-12`.

**Critical:** Append `response.content` (not just text) — compaction blocks must be preserved.

### Python
```python
messages = []

def chat(user_message: str) -> str:
    messages.append({"role": "user", "content": user_message})

    response = client.beta.messages.create(
        betas=["compact-2026-01-12"],
        model="claude-opus-4-6",
        max_tokens=4096,
        messages=messages,
        context_management={"edits": [{"type": "compact_20260112"}]}
    )

    messages.append({"role": "assistant", "content": response.content})  # full content, not just text
    return next(b.text for b in response.content if b.type == "text")
```

### TypeScript
```typescript
const messages: Anthropic.Beta.BetaMessageParam[] = [];

async function chat(userMessage: string): Promise<string> {
  messages.push({ role: "user", content: userMessage });

  const response = await client.beta.messages.create({
    betas: ["compact-2026-01-12"],
    model: "claude-opus-4-6",
    max_tokens: 4096,
    messages,
    context_management: { edits: [{ type: "compact_20260112" }] },
  });

  messages.push({ role: "assistant", content: response.content }); // full content
  const textBlock = response.content.find(b => b.type === "text");
  return textBlock?.text ?? "";
}
```

---

## Token Counting

Estimate cost before making requests:

```python
count = client.messages.count_tokens(
    model="claude-opus-4-6",
    messages=messages,
    system=system
)
estimated_cost = count.input_tokens * 0.000005   # $5/1M input tokens
print(f"Estimated input cost: ${estimated_cost:.4f}")
```

```typescript
const count = await client.messages.countTokens({
  model: "claude-opus-4-6",
  messages,
  system,
});
const estimatedCost = count.input_tokens * 0.000005;
console.log(`Estimated input cost: $${estimatedCost.toFixed(4)}`);
```

---

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Using `budget_tokens` on Opus 4.6 / Sonnet 4.6 | Use `thinking: {type: "adaptive"}` |
| Using `output_format` on `messages.create()` | Use `output_config: {format: {...}}` |
| Extracting only `.text` in compaction flows | Append full `response.content` |
| Assistant prefill on Opus 4.6 | Use `output_config.format` or system prompt instead |
| Writing files from code execution without sanitizing names | Use `os.path.basename()` first |
| Truncating long inputs silently | Notify user and discuss chunking/summarization |
