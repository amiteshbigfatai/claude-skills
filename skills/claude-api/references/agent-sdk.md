# Claude API — Agent SDK

Use the Agent SDK when Claude itself needs to discover and access files, browse the web, or run shell commands. Don't use it when your app reads files and hands them to Claude — use the Claude API directly instead.

## Installation

```bash
# Python
pip install claude-agent-sdk

# TypeScript
npm install @anthropic-ai/claude-agent-sdk
```

---

## Quick Start

### Python
```python
import anyio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage

async def main():
    async for message in query(
        prompt="Explain this codebase",
        options=ClaudeAgentOptions(allowed_tools=["Read", "Glob", "Grep"])
    ):
        if isinstance(message, ResultMessage):
            print(message.result)

anyio.run(main)
```

### TypeScript
```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Explain this codebase",
  options: { allowedTools: ["Read", "Glob", "Grep"] },
})) {
  if ("result" in message) console.log(message.result);
}
```

---

## Built-in Tools

| Tool | Description |
|------|-------------|
| Read | Read files in the workspace |
| Write | Create new files |
| Edit | Make precise edits to existing files |
| Bash | Execute shell commands |
| Glob | Find files by pattern |
| Grep | Search files by content |
| WebSearch | Search the web |
| WebFetch | Fetch and analyze web pages |
| AskUserQuestion | Ask user clarifying questions |
| Agent | Spawn subagents |

---

## Permission Modes

```python
# Python
options=ClaudeAgentOptions(
    allowed_tools=["Read", "Edit"],
    permission_mode="acceptEdits"   # auto-accept file edits
)
```

```typescript
// TypeScript
options: { allowedTools: ["Read", "Edit"], permissionMode: "acceptEdits" }
```

| Mode | Behavior |
|------|----------|
| `default` | Prompt for dangerous operations |
| `plan` | Planning only, no execution |
| `acceptEdits` | Auto-accept file edits |
| `dontAsk` | No prompts (CI/CD) |
| `bypassPermissions` | Skip all prompts (requires explicit opt-in) |

---

## MCP Support

### External MCP server
```python
async for message in query(
    prompt="Open example.com and describe it",
    options=ClaudeAgentOptions(
        mcp_servers={"playwright": {"command": "npx", "args": ["@playwright/mcp@latest"]}}
    )
):
    if isinstance(message, ResultMessage):
        print(message.result)
```

### In-process custom tools (TypeScript)
```typescript
import { query, tool, createSdkMcpServer } from "@anthropic-ai/claude-agent-sdk";
import { z } from "zod";

const myTool = tool("my-tool", "Description", { input: z.string() }, async (args) => {
  return { content: [{ type: "text", text: "result" }] };
});

const server = createSdkMcpServer({ name: "my-server", tools: [myTool] });

for await (const message of query({
  prompt: "Use my-tool",
  options: { mcpServers: { myServer: server } },
})) {
  if ("result" in message) console.log(message.result);
}
```

---

## Hooks

```python
from claude_agent_sdk import query, ClaudeAgentOptions, HookMatcher, ResultMessage
from datetime import datetime

async def log_file_change(input_data, tool_use_id, context):
    file_path = input_data.get("tool_input", {}).get("file_path", "unknown")
    with open("./audit.log", "a") as f:
        f.write(f"{datetime.now()}: modified {file_path}\n")
    return {}

async for message in query(
    prompt="Refactor utils.py",
    options=ClaudeAgentOptions(
        allowed_tools=["Read", "Edit", "Write"],
        permission_mode="acceptEdits",
        hooks={"PostToolUse": [HookMatcher(matcher="Edit|Write", hooks=[log_file_change])]}
    )
):
    if isinstance(message, ResultMessage):
        print(message.result)
```

Available hook events: `PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `Notification`, `UserPromptSubmit`, `SessionStart`, `SessionEnd`, `Stop`, `SubagentStart`, `SubagentStop`, `PreCompact`, `PermissionRequest`

---

## Subagents

```python
from claude_agent_sdk import query, ClaudeAgentOptions, AgentDefinition, ResultMessage

async for message in query(
    prompt="Use the code-reviewer agent to review this codebase",
    options=ClaudeAgentOptions(
        allowed_tools=["Read", "Glob", "Grep", "Agent"],
        agents={
            "code-reviewer": AgentDefinition(
                description="Expert code reviewer for quality and security reviews.",
                prompt="Analyze code quality and suggest improvements.",
                tools=["Read", "Glob", "Grep"]
            )
        }
    )
):
    if isinstance(message, ResultMessage):
        print(message.result)
```

---

## Session Resumption

```python
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage, SystemMessage

session_id = None

# First query — capture session ID
async for message in query(
    prompt="Read the authentication module",
    options=ClaudeAgentOptions(allowed_tools=["Read", "Glob"])
):
    if isinstance(message, SystemMessage) and message.subtype == "init":
        session_id = message.session_id

# Resume with full context
async for message in query(
    prompt="Now find all places that call it",
    options=ClaudeAgentOptions(resume=session_id)
):
    if isinstance(message, ResultMessage):
        print(message.result)
```

---

## Common Options

| Option (Python / TS) | Description |
|----------------------|-------------|
| `cwd` / `cwd` | Working directory for file operations |
| `allowed_tools` / `allowedTools` | Tools the agent can use |
| `permission_mode` / `permissionMode` | Permission handling mode |
| `mcp_servers` / `mcpServers` | MCP servers to connect |
| `hooks` / `hooks` | Event hooks for customization |
| `system_prompt` / `systemPrompt` | Custom system prompt |
| `max_turns` / `maxTurns` | Max agent turns before stopping |
| `model` / `model` | Override default model |
| `agents` / `agents` | Subagent definitions |

---

## Error Handling (Python)

```python
from claude_agent_sdk import CLINotFoundError, CLIConnectionError, ResultMessage

try:
    async for message in query(...):
        if isinstance(message, ResultMessage):
            print(message.result)
except CLINotFoundError:
    print("Claude Code CLI not found. Install: pip install claude-agent-sdk")
except CLIConnectionError as e:
    print(f"Connection error: {e}")
```

---

## When to Use Agent SDK vs Claude API

| Agent SDK | Claude API |
|-----------|------------|
| Claude needs to discover/scan files | Your app reads files and passes content |
| Claude needs to browse the web | You fetch data and include in prompt |
| Claude needs to run shell commands | You run commands and include output |
| Need built-in permissions + MCP | Need custom tools or maximum control |
