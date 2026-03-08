# Claude API — Tool Use

For the conceptual overview of tool definitions, tool choice, and tips see the shared Anthropic docs. This file covers implementation patterns.

---

## Tool Definition Structure

```json
{
  "name": "get_weather",
  "description": "Get current weather for a location",
  "input_schema": {
    "type": "object",
    "properties": {
      "location": {"type": "string", "description": "City and state, e.g., San Francisco, CA"},
      "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
    },
    "required": ["location"]
  }
}
```

---

## Tool Runner (Recommended — Beta)

The SDK tool runner handles the agentic loop automatically: calls API, executes tools, feeds results back, repeats until done.

### Python — `@beta_tool` decorator
```python
import anthropic
from anthropic import beta_tool

client = anthropic.Anthropic()

@beta_tool
def get_weather(location: str, unit: str = "celsius") -> str:
    """Get current weather for a location.

    Args:
        location: City and state, e.g., San Francisco, CA.
        unit: Temperature unit, either "celsius" or "fahrenheit".
    """
    return f"72°F and sunny in {location}"

runner = client.beta.messages.tool_runner(
    model="claude-opus-4-6",
    max_tokens=4096,
    tools=[get_weather],
    messages=[{"role": "user", "content": "What's the weather in Paris?"}],
)

for message in runner:
    print(message)
```

### TypeScript — `betaZodTool` with Zod
```typescript
import Anthropic from "@anthropic-ai/sdk";
import { betaZodTool } from "@anthropic-ai/sdk/helpers/beta/zod";
import { z } from "zod";

const client = new Anthropic();

const getWeather = betaZodTool({
  name: "get_weather",
  description: "Get current weather for a location",
  inputSchema: z.object({
    location: z.string().describe("City and state, e.g., San Francisco, CA"),
    unit: z.enum(["celsius", "fahrenheit"]).optional(),
  }),
  run: async (input) => `72°F and sunny in ${input.location}`,
});

const finalMessage = await client.beta.messages.toolRunner({
  model: "claude-opus-4-6",
  max_tokens: 4096,
  tools: [getWeather],
  messages: [{ role: "user", content: "What's the weather in Paris?" }],
});

console.log(finalMessage.content);
```

---

## Manual Agentic Loop

Use when you need fine-grained control: custom logging, human-in-the-loop approval, or conditional execution.

### Python
```python
messages = [{"role": "user", "content": user_input}]

while True:
    response = client.messages.create(
        model="claude-opus-4-6",
        max_tokens=4096,
        tools=tools,
        messages=messages
    )

    if response.stop_reason == "end_turn":
        break

    if response.stop_reason == "pause_turn":
        # Server-side loop hit limit — re-send to continue
        messages = [{"role": "user", "content": user_input},
                    {"role": "assistant", "content": response.content}]
        continue

    tool_use_blocks = [b for b in response.content if b.type == "tool_use"]
    messages.append({"role": "assistant", "content": response.content})

    tool_results = []
    for tool in tool_use_blocks:
        result = execute_tool(tool.name, tool.input)   # your implementation
        tool_results.append({
            "type": "tool_result",
            "tool_use_id": tool.id,
            "content": result
        })

    messages.append({"role": "user", "content": tool_results})

final_text = next(b.text for b in response.content if b.type == "text")
```

### TypeScript
```typescript
let messages: Anthropic.MessageParam[] = [{ role: "user", content: userInput }];

while (true) {
  const response = await client.messages.create({
    model: "claude-opus-4-6",
    max_tokens: 4096,
    tools,
    messages,
  });

  if (response.stop_reason === "end_turn") break;

  if (response.stop_reason === "pause_turn") {
    messages = [{ role: "user", content: userInput },
                { role: "assistant", content: response.content }];
    continue;
  }

  const toolUseBlocks = response.content.filter(
    (b): b is Anthropic.ToolUseBlock => b.type === "tool_use"
  );

  messages.push({ role: "assistant", content: response.content });

  const toolResults: Anthropic.ToolResultBlockParam[] = [];
  for (const tool of toolUseBlocks) {
    const result = await executeTool(tool.name, tool.input);
    toolResults.push({ type: "tool_result", tool_use_id: tool.id, content: result });
  }

  messages.push({ role: "user", content: toolResults });
}
```

---

## Tool Choice Options

```python
# Force a specific tool
tool_choice={"type": "tool", "name": "get_weather"}

# Require at least one tool
tool_choice={"type": "any"}

# Claude decides (default)
tool_choice={"type": "auto"}

# Disable tools
tool_choice={"type": "none"}

# Prevent parallel tool calls
tool_choice={"type": "auto", "disable_parallel_tool_use": True}
```

---

## Error Handling in Tool Results

```python
tool_result = {
    "type": "tool_result",
    "tool_use_id": tool_use_id,
    "content": "Error: Location not found. Provide a valid city name.",
    "is_error": True
}
```

---

## Code Execution Tool (Server-Side)

Claude runs code in a sandboxed container. No client-side execution needed.

```python
response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=4096,
    messages=[{"role": "user", "content": "Calculate mean and std of [1,2,3,4,5]"}],
    tools=[{"type": "code_execution_20260120", "name": "code_execution"}]
)

for block in response.content:
    if block.type == "text":
        print(block.text)
    elif block.type == "bash_code_execution_tool_result":
        print(f"stdout: {block.content.stdout}")
```

**Container reuse** (maintains state across requests):
```python
response2 = client.messages.create(
    container=response1.container.id,   # reuse environment
    model="claude-opus-4-6",
    max_tokens=4096,
    messages=[{"role": "user", "content": "Now plot the results"}],
    tools=[{"type": "code_execution_20260120", "name": "code_execution"}]
)
```

**Security:** Always sanitize filenames before writing downloaded files:
```python
import os
safe_name = os.path.basename(metadata.filename)
output_path = os.path.join(OUTPUT_DIR, safe_name)
```

---

## Structured Outputs

### Python — Pydantic (recommended)
```python
from pydantic import BaseModel
from typing import List

class ContactInfo(BaseModel):
    name: str
    email: str
    plan: str
    interests: List[str]
    demo_requested: bool

response = client.messages.parse(
    model="claude-opus-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Extract: Jane Doe (jane@co.com) wants Enterprise..."}],
    output_format=ContactInfo,
)

contact = response.parsed_output
print(contact.name)   # "Jane Doe"
```

### TypeScript — Zod (recommended)
```typescript
import { z } from "zod";
import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";

const ContactSchema = z.object({
  name: z.string(),
  email: z.string(),
  plan: z.string(),
  interests: z.array(z.string()),
  demo_requested: z.boolean(),
});

const response = await client.messages.parse({
  model: "claude-opus-4-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Extract: Jane Doe (jane@co.com) wants Enterprise..." }],
  output_config: { format: zodOutputFormat(ContactSchema) },
});

console.log(response.parsed_output.name);   // "Jane Doe"
```

Use `output_config: {format: {...}}` — the deprecated `output_format` parameter on `messages.create()` should not be used.

---

## When to Use Tool Runner vs Manual Loop

| Scenario | Use |
|----------|-----|
| Standard tool use, no special requirements | Tool runner |
| Need streaming per iteration | Manual loop + `stream().get_final_message()` |
| Human-in-the-loop approval before each tool | Manual loop |
| Custom logging or conditional execution | Manual loop |
| MCP tools (Python) | Tool runner with `async_mcp_tool()` helper |
