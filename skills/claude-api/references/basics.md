# Claude API — Basics

## Client Initialization

### Python
```python
import anthropic

client = anthropic.Anthropic()                          # uses ANTHROPIC_API_KEY env var
async_client = anthropic.AsyncAnthropic()              # async variant
```

### TypeScript
```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();                         // uses ANTHROPIC_API_KEY env var
```

Never hardcode API keys — always read from environment variables.

---

## Basic Message Request

### Python
```python
response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "What is the capital of France?"}]
)
print(response.content[0].text)
```

### TypeScript
```typescript
const response = await client.messages.create({
  model: "claude-opus-4-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: "What is the capital of France?" }],
});
console.log(response.content[0].text);
```

---

## System Prompts

```python
response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=1024,
    system="You are a helpful coding assistant. Always provide examples in Python.",
    messages=[{"role": "user", "content": "How do I read a JSON file?"}]
)
```

---

## Multi-Turn Conversations

The API is stateless — send full conversation history each time. Messages must alternate `user` / `assistant`; first message must be `user`.

```python
messages = [
    {"role": "user", "content": "My name is Alice."},
    {"role": "assistant", "content": "Hello Alice! Nice to meet you."},
    {"role": "user", "content": "What's my name?"},
]

response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=1024,
    messages=messages
)
```

---

## Vision (Images)

### URL source
```python
response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=1024,
    messages=[{
        "role": "user",
        "content": [
            {"type": "image", "source": {"type": "url", "url": "https://example.com/img.png"}},
            {"type": "text", "text": "What's in this image?"}
        ]
    }]
)
```

### Base64 source
```python
import base64

with open("image.png", "rb") as f:
    image_data = base64.standard_b64encode(f.read()).decode("utf-8")

response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=1024,
    messages=[{
        "role": "user",
        "content": [
            {"type": "image", "source": {"type": "base64", "media_type": "image/png", "data": image_data}},
            {"type": "text", "text": "Describe this image"}
        ]
    }]
)
```

---

## Prompt Caching

Reduces costs up to 90% for repeated large context. Use top-level `cache_control` for automatic caching (simplest approach):

```python
# Automatic — caches the last cacheable block
response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=1024,
    cache_control={"type": "ephemeral"},
    system=large_document_text,
    messages=[{"role": "user", "content": "Summarize the key points"}]
)
```

Manual fine-grained control:
```python
response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=1024,
    system=[{
        "type": "text",
        "text": large_document_text,
        "cache_control": {"type": "ephemeral", "ttl": "1h"}
    }],
    messages=[{"role": "user", "content": "Summarize the key points"}]
)
```

---

## Error Handling

Use SDK typed exception classes — never check error messages with string matching.

```python
import anthropic

try:
    response = client.messages.create(...)
except anthropic.BadRequestError as e:
    print(f"Bad request: {e.message}")
except anthropic.AuthenticationError:
    print("Invalid API key")
except anthropic.RateLimitError as e:
    retry_after = int(e.response.headers.get("retry-after", "60"))
    print(f"Rate limited. Retry after {retry_after}s.")
except anthropic.APIStatusError as e:
    if e.status_code >= 500:
        print(f"Server error ({e.status_code}). Retry later.")
```

```typescript
import Anthropic from "@anthropic-ai/sdk";

try {
  const response = await client.messages.create({...});
} catch (error) {
  if (error instanceof Anthropic.RateLimitError) {
    console.error("Rate limited - retry later");
  } else if (error instanceof Anthropic.APIError) {
    console.error(`API error ${error.status}:`, error.message);
  }
}
```

The SDK automatically retries rate limit (429) and server errors (5xx) with exponential backoff (`max_retries=2` by default).

---

## Stop Reasons

| Value | Meaning |
|-------|---------|
| `end_turn` | Claude finished naturally |
| `max_tokens` | Hit the limit — increase `max_tokens` or use streaming |
| `tool_use` | Claude wants to call a tool — execute it and continue |
| `pause_turn` | Server-side loop hit iteration limit — re-send to continue |
| `refusal` | Claude refused — output may not match schema |

---

## Models

| Model | ID | Input $/1M | Output $/1M |
|-------|----|------------|-------------|
| Opus 4.6 | `claude-opus-4-6` | $5.00 | $25.00 |
| Sonnet 4.6 | `claude-sonnet-4-6` | $3.00 | $15.00 |
| Haiku 4.5 | `claude-haiku-4-5` | $1.00 | $5.00 |

Always default to `claude-opus-4-6`. Never downgrade without explicit user request.
