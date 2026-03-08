---
name: claude-api
description: Builds LLM-powered applications using the Anthropic Claude API and SDKs. Use when code imports anthropic, @anthropic-ai/sdk, or claude_agent_sdk, or when asked to integrate Claude models, implement tool use, streaming, structured outputs, or agentic workflows with the Anthropic API.
license: MIT
metadata:
  author: https://github.com/Jeffallan
  version: "1.0.0"
  domain: api-architecture
  triggers: anthropic, claude api, @anthropic-ai/sdk, claude_agent_sdk, tool use, streaming, agentic loop, structured outputs, extended thinking, claude model
  role: specialist
  scope: implementation
  output-format: code
  related-skills: python-pro, typescript-pro, mcp-developer
---

# Claude API

Specialist for building production-grade applications with the Anthropic Claude API and Agent SDK across Python, TypeScript, Java, Go, Ruby, C#, and PHP.

## When to Use This Skill

- Code imports `anthropic`, `@anthropic-ai/sdk`, or `claude_agent_sdk`
- Building chat apps, agents, pipelines, or tools powered by Claude models
- Implementing tool use, agentic loops, or multi-step workflows
- Adding streaming, structured outputs, or extended thinking to Claude calls
- Using the Agent SDK for file/web/terminal access or subagents
- Batch processing or file uploads via the Anthropic API

## Core Workflow

1. **Detect language** — Check project files (`.py`, `package.json`, `go.mod`, etc.) to select the right SDK
2. **Choose surface** — Single API call, workflow with tool use, or Agent SDK (built-in tools + MCP)
3. **Select model** — Default to `claude-opus-4-6` with `thinking: {type: "adaptive"}`; use streaming for large outputs
4. **Implement** — Write idiomatic SDK code with proper error handling and typed exceptions
5. **Validate** — Confirm stop reasons, tool loops terminate, and structured output schemas are correct

## Reference Guide

| Topic | Reference | Load When |
|-------|-----------|-----------|
| Basics & models | `references/basics.md` | Client init, messages, system prompts, vision, caching |
| Streaming | `references/streaming.md` | Real-time output, `get_final_message()`, event types |
| Tool use | `references/tool-use.md` | Tool runner, manual agentic loop, code execution, memory |
| Agent SDK | `references/agent-sdk.md` | Built-in tools, MCP, hooks, subagents, permissions |
| Advanced | `references/advanced.md` | Batches, Files API, structured outputs, extended thinking |

## Which Surface to Use

| Need | Use |
|------|-----|
| Classification, summarization, Q&A | Claude API — single call |
| Multi-step pipeline with your own tools | Claude API + tool use |
| Agent needing file/web/shell access | Agent SDK |
| Batch processing at lower cost | Batches API (50% off) |

## Constraints

### MUST DO
- Default model: `claude-opus-4-6` — never downgrade without user request
- Use `thinking: {type: "adaptive"}` on Opus 4.6 / Sonnet 4.6 (not `budget_tokens`)
- Stream when `max_tokens` is large or output may be long
- Use SDK typed exceptions (`anthropic.RateLimitError`, not string matching)
- Append full `response.content` (not just text) in multi-turn and compaction flows
- Sanitize filenames with `os.path.basename()` when writing code execution outputs
- Use SDK types (`Anthropic.MessageParam`, `Anthropic.Tool`, etc.) — don't redefine them

### MUST NOT DO
- Use `budget_tokens` on Opus 4.6 or Sonnet 4.6 (deprecated)
- Hardcode API keys — always use environment variables
- Silently truncate long inputs — notify the user and discuss options
- Use `output_format` on `messages.create()` — use `output_config: {format: {...}}`
- Use assistant message prefills on Opus 4.6 (returns 400)
- Wrap `.on()` events in `new Promise()` — use `stream.finalMessage()` instead
- Reimplement what the SDK tool runner already handles automatically

## Model Quick Reference

| Model | ID | Best For |
|-------|----|----------|
| Opus 4.6 | `claude-opus-4-6` | Agents, complex reasoning, coding (default) |
| Sonnet 4.6 | `claude-sonnet-4-6` | Balanced speed/quality, high-volume |
| Haiku 4.5 | `claude-haiku-4-5` | Simple tasks, low latency |

## Language SDK Support

| Language | Tool Runner | Agent SDK | Notes |
|----------|-------------|-----------|-------|
| Python | Yes (beta `@beta_tool`) | Yes | Full support |
| TypeScript | Yes (beta `betaZodTool`) | Yes | Full support |
| Java | Yes (beta annotated classes) | No | `BetaToolRunner` |
| Go | Yes (beta `BetaToolRunner`) | No | `jsonschema` struct tags |
| Ruby | Yes (beta `BaseTool`) | No | `tool_runner` in beta |
| C# / PHP | No | No | Official SDK, manual loop |

## Quick Start

### Python
```python
import anthropic

client = anthropic.Anthropic()   # reads ANTHROPIC_API_KEY

response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=1024,
    thinking={"type": "adaptive"},
    messages=[{"role": "user", "content": "Explain recursion with an example"}]
)
print(response.content[-1].text)
```

### TypeScript
```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const response = await client.messages.create({
  model: "claude-opus-4-6",
  max_tokens: 1024,
  thinking: { type: "adaptive" },
  messages: [{ role: "user", content: "Explain recursion with an example" }],
});
console.log(response.content.at(-1)?.text);
```
