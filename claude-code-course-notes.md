# 🤖 Claude Code — Course Notes

> **About this page:** Notes from a video course on working with the Claude language model and Claude Code. Use the toggles below to explore each topic.

---

## 📚 Table of Contents

1. [What is a Coding Assistant?](#what-is-a-coding-assistant)
2. [Claude Code in Action](#claude-code-in-action)
3. [Adding Context](#adding-context)
4. [Making Changes](#making-changes)
5. [Controlling Context](#controlling-context)
6. [Custom Commands](#custom-commands)
7. [Extending Claude Code with MCP Servers](#extending-with-mcp-servers)
8. [GitHub Integration](#github-integration)
9. [Hooks — Introduction](#hooks-introduction)
10. [Hooks — Defining & Implementing](#hooks-defining--implementing)
11. [Useful Hooks](#useful-hooks)
12. [The Claude Code SDK](#the-claude-code-sdk)

---

## What is a Coding Assistant?

> A **Coding Assistant** is a tool that uses language models to write code and complete development tasks.

### Core Process

1. Receives a task (e.g., fix a bug from an error message)
2. Language model gathers context (reads files, understands codebase)
3. Formulates a plan to solve the issue
4. Takes action (updates files, runs tests)

### ⚠️ Key Limitation

Language models only process **text input/output** — they cannot directly read files, run commands, or interact with external systems.

### Tool Use System

The method that enables language models to perform real actions:

- Assistant appends instructions to the user request
- Instructions specify formatted responses for actions (e.g., `"read file: filename"`)
- Language model responds with a formatted action request
- Assistant executes the actual action (reads file, runs command)
- Results are sent back to the language model for a final response

### Why Claude?

| Advantage | Detail |
|---|---|
| Superior tool use | Better at understanding tool functions and combining them |
| Extensibility | Easy to add new tools to Claude Code |
| Better security | Direct code search vs indexing (no codebase sent to external servers) |

---

## Claude Code in Action

> Claude Code = AI assistant with tool-based capabilities for code tasks.

### Default Tools

- File reading/writing
- Command execution
- Basic development operations

### Demo Highlights

**Performance Optimization**
- Analyzed the Chalk JavaScript library (5th most downloaded JS package — 429M weekly downloads)
- Used benchmarks, profiling tools, and todo lists
- Identified bottlenecks and implemented fixes
- Result: **3.9x throughput improvement** 🚀

**Data Analysis**
- Performed churn analysis on a video streaming platform CSV
- Used Jupyter notebooks, executed code cells iteratively
- Customized analyses based on intermediate findings

**Browser Automation (via Playwright MCP)**
- Claude opened a browser, took screenshots
- Updated UI styling and iterated on design improvements

**GitHub PR Review**
- Claude detected a **PII exposure risk** in a pull request
- Developer added user email to Lambda output shared with an external partner
- Claude automatically identified the data flow risk

### 💡 Key Principle
Claude Code is a **flexible assistant that grows with team needs** through tool expansion rather than fixed functionality.

---

## Adding Context

> Context management is **critical** for Claude Code effectiveness. Too much irrelevant info decreases performance.

### `/init` Command

- Analyzes the entire codebase on first run
- Creates a `Claude.md` file with project summary, architecture, and key files
- File contents are included in **every** request

### Three Types of Claude.md Files

| Type | Scope | Committed to Source Control? |
|---|---|---|
| Project level | Shared with team | ✅ Yes |
| Local level | Personal instructions | ❌ No |
| Machine level | Global, all projects | ❌ No |

### Shortcuts

- **`#` symbol** — Memory mode: edit `Claude.md` files intelligently with natural language
- **`@` symbol** — Mention specific files to include targeted context in a request

### Best Practice

> Reference critical files (like database schemas) in `Claude.md` so they're always available as context. Provide **just enough** relevant information — not everything.

---

## Making Changes

### Screenshot Integration

- Use **Control-V** (not Command-V on macOS) to paste screenshots
- Helps Claude understand specific UI elements to modify

### Performance Boosting Modes

| Mode | How to Activate | Best For |
|---|---|---|
| **Plan Mode** | Shift + Tab (twice) | Multi-step tasks, wide codebase understanding (breadth) |
| **Thinking Mode** | Type "Ultra think" | Tricky logic, debugging specific issues (depth) |

> ⚠️ Both modes consume additional tokens — consider cost.

### Git Integration

Claude Code can stage/commit changes and write descriptive commit messages automatically.

### Workflow

```
Screenshot problematic area
  → Paste with Control-V
  → Describe desired change
  → Enable Plan/Thinking mode (optional, for complex tasks)
  → Review and accept implementation
```

---

## Controlling Context

> Tools for managing conversation history and keeping Claude focused.

### Key Controls

| Control | Action | When to Use |
|---|---|---|
| `Escape` | Stops Claude mid-response | Redirect conversation |
| `Escape + Memory (#)` | Stop + add memory about a mistake | Prevent repeated errors |
| `Double Escape` | Rewinds conversation | Skip irrelevant debugging history |
| `/compact` | Summarizes conversation history | Long sessions with accumulated clutter |
| `/clear` | Deletes entire conversation history | Switching to an unrelated task |

### Key Benefits

- Maintains focus
- Reduces distracting context
- Preserves relevant knowledge
- Prevents repeated errors

---

## Custom Commands

> User-defined automation commands accessed via `/` in Claude Code.

### Setup

- **Location:** `.Claude/commands/` folder in project directory
- **Naming:** Filename becomes the command name (`audit.md` → `/audit`)
- **Activation:** Restart Claude Code after creating command files

### Structure

- Commands are **Markdown files** containing instructions for Claude
- Use `$arguments` placeholder to accept runtime parameters
- Arguments can be any string: file paths, descriptive text, etc.

### Example Use Cases

- Automating dependency auditing
- Generating tests
- Fixing vulnerabilities

### Usage

```
/commandname optional-argument-string
```

---

## Extending with MCP Servers

> MCP servers = external tools that extend Claude Code capabilities. Run locally or remotely.

### Installation

```bash
claude mcp add [name] [start-command]
```

### Permission Management

- Initial tool usage requires approval
- Auto-approve by adding `"MCP__[servername]"` to `settings.local.json` allow array

### Popular Example: Playwright MCP

- Enables Claude to control browsers for web automation
- Example workflow:
  1. Claude navigates to `localhost:3000`
  2. Generates a UI component
  3. Analyzes styling quality visually
  4. Automatically updates generation prompts based on feedback
  5. Produces significantly better component styling ✨

### Key Benefit

MCP servers enable Claude to perform complex multi-step tasks involving external systems — expanding beyond code editing to **full development automation**.

---

## GitHub Integration

> Claude Code's official integration for running inside GitHub Actions.

### Setup Process

1. Run `/install GitHub app` command
2. Install the Claude Code app on GitHub
3. Add your API key
4. Auto-generated PR adds two GitHub Actions

### Default Actions

1. **Mention support** — Tag `@Claude` in issues/PRs to assign tasks
2. **PR review** — Automatic code review on new pull requests

### Customization

- Actions are customizable via `.github/workflows/` config files
- Add custom instructions directly to the action config
- Integrate MCP servers (e.g., Playwright for browser testing)

### Permission Requirements

> ⚠️ Must explicitly list **all** permissions for Claude Code in actions. MCP server tools require individual permission listing — no shortcuts.

### Example: Playwright Integration

- Development server spins up before Claude runs
- Claude visits the app in a browser, tests functionality, creates checklists
- Provides automated testing and issue verification

---

## Hooks — Introduction

> Hooks = commands that run **before** or **after** Claude executes tools.

### Hook Types

| Type | Timing | Can Block? |
|---|---|---|
| Pre-tool use | Before tool execution | ✅ Yes |
| Post-tool use | After tool execution | ❌ No |

### Configuration

Added to Claude settings file (global / project / personal) via manual editing or `/hooks` command.

### Hook Structure

Each hook has two sections:
1. **Matcher** — specifies which tools to target
2. **Commands** — what to execute

### Example Use Cases

- Auto-format files after creation
- Run tests after edits
- Block file access to sensitive files
- Code quality checks and type checking

---

## Hooks — Defining & Implementing

### Exit Codes

| Code | Meaning |
|---|---|
| `0` | Allow tool call to proceed |
| `2` | Block tool call (pre-tool use only) |

> When blocking (exit 2), stderr output is sent back to Claude as feedback.

### Tool Call Data (JSON via stdin)

```json
{
  "tool_name": "read",
  "input": {
    "path": "/path/to/file"
  }
}
```

### Example: Block `.env` File Access

**Config in `settings.local.json`:**
```json
{
  "pre-tool-use": [
    {
      "matcher": "read|grep",
      "command": "node ./hooks/read_hook.js"
    }
  ]
}
```

**Hook script (`read_hook.js`):**
```javascript
const input = JSON.parse(/* stdin */);
if (input.tool_input.path.includes('.env')) {
  console.error('Blocked: .env file access is not allowed.');
  process.exit(2);
}
process.exit(0);
```

> ⚠️ Must **restart Claude Code** after any hook changes.

---

## Useful Hooks

### Hook 1: TypeScript Type Checker

**Problem:** Claude edits function signatures but doesn't update call sites → type errors.

**Solution:** Post-tool-use hook that runs `tsc --no-emit` after TypeScript file edits.

```
File edited → tsc runs → errors fed back to Claude → Claude fixes call sites
```

✅ Works for any typed language with a type checker, or use tests for untyped languages.

---

### Hook 2: Duplicate Code Prevention

**Problem:** Claude creates new queries/functions instead of reusing existing ones — especially in complex tasks.

**Solution:** Hook monitors a directory → launches a separate Claude instance → reviews for duplicates → feeds back to original Claude.

```
Edit in queries/ folder
  → Secondary Claude analyzes existing queries
  → Reports duplicate found
  → Primary Claude removes duplicate and reuses existing code
```

**Trade-offs:**

| Pro | Con |
|---|---|
| Cleaner codebase, less duplication | Extra time and token cost |

> 💡 **Recommendation:** Only watch critical directories to minimize overhead.

---

## The Claude Code SDK

> Programmatic interface for Claude Code — available as CLI, TypeScript, and Python libraries.

### Primary Use Case

Integration into **larger pipelines and workflows** to add intelligence to existing processes.

### Key Characteristics

| Feature | Detail |
|---|---|
| Default permissions | Read-only (files, directories, grep) |
| Write permissions | Must be manually enabled via `allowTools` option or settings file |
| Output format | Raw conversation messages; final response is the last message |

### Enabling Write Permissions

```typescript
const response = await query({
  prompt: "...",
  options: {
    allowTools: ["edit"]
  }
});
```

### Best Applications

- Helper commands and scripts within existing projects
- Hooks that spawn secondary Claude instances
- Custom automation workflows

> **Not ideal** for standalone use — best as a component within a larger system.

---

*Notes compiled from video course on Claude Code.*
