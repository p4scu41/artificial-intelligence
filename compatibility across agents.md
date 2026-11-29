Here's the expanded comparison, including **Agents, Skills, Hooks, Plugins, and MCP** for all four coding agents.

## **Configuration mapping**

| Component        | Claude Code                  | Cursor                       | Codex                         | OpenCode                      |
| ---------------- | ---------------------------- | ---------------------------- | ----------------------------- | ----------------------------- |
| **Agents**       | `.claude/agents/*.md`        | `.cursor/agents/*.md`        | `.codex/agents/*.toml`        | `.opencode/agents/*.md`       |
| **Skills**       | `.claude/skills/*/SKILL.md`  | `.cursor/skills/*/SKILL.md`  | `.agents/skills/*/SKILL.md`   | `.opencode/skills/*/SKILL.md` |
| **Hooks**        | `.claude/settings.json`      | `.cursor/hooks.json`         | `.codex/hooks.json`           | `.opencode/plugins/*.ts`      |
| **Plugins**      | `.claude-plugin/plugin.json` | `.cursor-plugin/plugin.json` | Plugin manifest / marketplace | `opencode.json(c)`            |
| **MCP**          | `.mcp.json`                  | `.cursor/mcp.json`           | `.codex/config.toml`          | `opencode.json(c)`            |
| **Instructions** | `CLAUDE.md`                  | `.cursor/rules/*.mdc`        | `AGENTS.md`                   | `AGENTS.md`                   |

## **Important implementation details**

| Component         | Claude Code                  | Cursor                       | Codex            | OpenCode                    |
| ----------------- | ---------------------------- | ---------------------------- | ---------------- | --------------------------- |
| Hooks format      | JSON                         | JSON                         | JSON / TOML      | TypeScript / JavaScript     |
| Hooks mechanism   | Lifecycle events             | Lifecycle events             | Lifecycle events | Plugin API                  |
| Plugin manifest   | `.claude-plugin/plugin.json` | `.cursor-plugin/plugin.json` | `plugin.json`    | `package.json` / plugin API |
| MCP configuration | JSON                         | JSON                         | TOML             | JSON / JSONC                |
| MCP transport     | stdio, HTTP, etc.            | stdio, HTTP                  | stdio, HTTP      | stdio, HTTP                 |

Sources: [Claude Code plugins](https://jiezhi.github.io/dochub/claude-code/plugins__create/?utm_source=chatgpt.com) · [Cursor hooks](https://cursor.com/docs/hooks?utm_source=chatgpt.com) · [Cursor plugins](https://cursor.com/docs/plugins?utm_source=chatgpt.com) · [Codex hooks](https://learn.chatgpt.com/docs/hooks?utm_source=chatgpt.com) · [Codex MCP](https://learn.chatgpt.com/docs/extend/mcp?utm_source=chatgpt.com) · [OpenCode plugins](https://opencode.ai/docs/plugins?utm_source=chatgpt.com) · [OpenCode MCP](https://opencode.ai/docs/mcp-servers?utm_source=chatgpt.com).

## **Recommended shared project structure**

If your goal is to maintain compatibility across all four tools, I'd use this as the starting point:

```
project/
├── AGENTS.md
├── CLAUDE.md
├── .agents/
│   └── skills/
│       └── code-review/
│           └── SKILL.md
│
├── .claude/
│   ├── agents/
│   └── settings.json
│
├── .cursor/
│   ├── agents/
│   ├── rules/
│   ├── hooks.json
│   └── mcp.json
│
├── .codex/
│   ├── agents/
│   ├── hooks.json
│   └── config.toml
│
├── .opencode/
│   ├── agents/
│   └── plugins/
│
└── opencode.json
```

**A few important distinctions:**

1. Skills have the strongest cross-tool standardization through Agent Skills, although discovery directories differ.
2. Hooks are not standardized across all four tools. OpenCode implements them through its plugin API.
3. Plugins are also tool-specific, although Cursor and Codex support the Agent Plugins open standard.
4. MCP is the most portable integration mechanism, but its configuration format differs.

**My recommendation:** Share `AGENTS.md`, skills, and MCP server definitions where possible. Keep hooks, plugin manifests, and agent configurations native to each tool. This minimizes duplication without sacrificing native capabilities.


Cross-tool template: Claude Code, Cursor, Codex, and OpenCode
The best approach is to use shared standards wherever possible and keep tool-specific configuration to a minimum.

I recommend this structure:
- AGENTS.md: shared project instructions.
- .agents/skills/: shared Agent Skills.
- MCP: one shared server definition that you translate into each tool's native configuration format.
One important distinction: all four tools can work with AGENTS.md and Agent Skills, but MCP configuration is not a universal shared file format.
1. Recommended directory structure
project/
├── AGENTS.md
├── CLAUDE.md
│
├── .agents/
│   └── skills/
│       ├── code-review/
│       │   └── SKILL.md
│       ├── testing/
│       │   └── SKILL.md
│       └── database-migrations/
│           └── SKILL.md
│
├── .mcp/
│   └── servers.json
│
├── .claude/
│   └── settings.json
│
├── .cursor/
│   └── mcp.json
│
├── .codex/
│   └── config.toml
│
└── opencode.json


AGENTS.md is the canonical instruction file. CLAUDE.md can reference it to avoid maintaining duplicate instructions.
2. AGENTS.md template
This is the most important file. Keep it tool-independent: no Claude-specific, Cursor-specific, or Codex-specific commands unless explicitly documented as alternatives.

# Project Instructions

## 1. Project Overview

- **Project:** [Project name]
- **Description:** [What this application does]
- **Architecture:** [Monolith / Microservices / Serverless]
- **Primary language:** [Language]
- **Framework:** [Framework]
- **Database:** [Database]

## 2. Technology Stack

- Backend: [e.g. Laravel / PHP]
- Frontend: [e.g. Vue 3 / TypeScript]
- Database: [e.g. PostgreSQL]
- Infrastructure: [e.g. AWS / Docker]
- Testing: [e.g. PHPUnit / Pest / Vitest]

## 3. Project Structure

```text
src/
├── Application/
├── Domain/
├── Infrastructure/
└── Presentation/

tests/
├── Unit/
├── Integration/
└── Feature/
```

Follow the existing project structure.
Do not introduce new architectural patterns without a good reason.

## 4. Coding Standards

- Follow existing conventions and formatting.
- Prefer readable, maintainable code.
- Use meaningful names for variables, methods, and classes.
- Avoid unnecessary abstractions.
- Keep functions focused on a single responsibility.
- Avoid duplicated logic.
- Prefer explicit types and contracts.
- Do not introduce dependencies without justification.

## 5. Architecture Guidelines

- Respect separation of concerns.
- Keep business logic independent of infrastructure.
- Follow existing dependency injection patterns.
- Avoid circular dependencies.
- Keep API contracts backward-compatible unless explicitly requested.
- Reuse existing services and components.

## 6. Security Guidelines

- Never hardcode credentials, API keys, or secrets.
- Validate and sanitize external input.
- Apply authorization checks where necessary.
- Use parameterized database queries.
- Avoid exposing sensitive information in logs.
- Follow least-privilege principles.
- Never weaken security controls to make tests pass.

## 7. Database Guidelines

- Use migrations for schema changes.
- Avoid destructive migrations without explicit approval.
- Consider indexes for frequently queried columns.
- Avoid N+1 queries.
- Use transactions for operations requiring atomicity.
- Preserve data integrity and existing constraints.

## 8. Testing Requirements

- Write tests for new functionality.
- Update existing tests when behavior changes.
- Include edge cases and failure scenarios.
- Do not modify tests simply to hide implementation defects.
- Run relevant tests before considering work complete.

## 9. Git Guidelines

- Do not commit changes unless explicitly requested.
- Do not overwrite unrelated user changes.
- Keep changes focused on the requested task.
- Use conventional commit messages when requested.
- Review the diff before completing the task.

## 10. Working Agreement

Before implementation:

1. Understand the existing code.
2. Identify affected components.
3. Consider potential regressions.
4. Explain significant architectural decisions.

During implementation:

1. Follow existing patterns.
2. Make incremental changes.
3. Avoid unrelated refactoring.
4. Keep security and performance in mind.

After implementation:

1. Run relevant tests.
2. Run formatting and static analysis.
3. Review the final diff.
4. Summarize changes and verification results.
5. Report any outstanding risks.

## 11. Tool Usage

- Prefer existing project tools and dependencies.
- Use configured MCP servers when they provide relevant capabilities.
- Follow applicable project skills when their descriptions match the task.
- Never assume a tool or external service is available without checking.
- Ask before performing destructive or irreversible operations.



Claude Code compatibility
Create a small CLAUDE.md file in the project root:

# Claude Code Instructions

@AGENTS.md



This imports the shared instructions rather than maintaining a second copy.

For Cursor, Codex, and OpenCode, use AGENTS.md as the shared project instruction file. 

OpenCode+1

3. Skills template
Use the Agent Skills convention: a directory containing a SKILL.md file with YAML frontmatter.

Recommended structure:
.agents/
└── skills/
    ├── code-review/
    │   ├── SKILL.md
    │   └── references/
    │       └── review-checklist.md
    │
    ├── testing/
    │   └── SKILL.md
    │
    └── database-migrations/
        └── SKILL.md


Generic SKILL.md template

---
name: code-review
description: >
  Review code changes for correctness, security,
  performance, maintainability, and adherence to
  project conventions. Use when reviewing pull
  requests, commits, diffs, or modified source files.
---

# Code Review

## Objective

Perform a thorough, actionable review of the requested
code changes.

## Instructions

1. Read the relevant project instructions in AGENTS.md.
2. Understand the purpose of the changes.
3. Inspect the affected files and related dependencies.
4. Identify potential defects and regressions.
5. Evaluate security and performance implications.
6. Check whether appropriate tests exist.
7. Report findings with precise file and line references.

## Review Priorities

### Correctness
- Incorrect business logic.
- Unexpected behavior.
- Missing edge-case handling.
- Race conditions.

### Security
- Authentication and authorization issues.
- Input validation vulnerabilities.
- Sensitive data exposure.
- Injection vulnerabilities.

### Performance
- N+1 queries.
- Unnecessary database operations.
- Memory inefficiencies.
- Expensive computations.

### Maintainability
- Duplicated code.
- Unnecessary complexity.
- Poor naming.
- Violations of project conventions.

## Output Format

For each finding, provide:

- **Severity:** Critical / High / Medium / Low
- **Location:** File and line number.
- **Problem:** What is wrong.
- **Impact:** Why it matters.
- **Recommendation:** How to fix it.

## Constraints

- Do not modify files during a review unless requested.
- Do not report speculative issues as confirmed defects.
- Do not report stylistic preferences as bugs.
- Prioritize actionable findings.

## Completion Criteria

- All relevant changes have been inspected.
- Findings are prioritized.
- Relevant tests and missing coverage are identified.
- No code has been modified without authorization.



Important conventions:
Field   Purpose
name    Unique skill identifier
description Explains when the skill should be activated
SKILL.md    Main workflow instructions
references/ Supporting documentation
scripts/    Optional deterministic automation
assets/ Optional templates and resources

Keep the description specific. It is especially important for automatic skill discovery. 

OpenAI Developers+2

4. MCP template
MCP is slightly different: there is no single configuration filename and schema that all four tools automatically read.

My recommendation is to maintain a canonical MCP registry and generate the native configurations from it.
4.1 Canonical MCP registry
Create .mcp/servers.json:

{
  "servers": {
    "context7": {
      "description": "Up-to-date library documentation",
      "transport": "http",
      "url": "https://mcp.context7.com/mcp",
      "enabled": true
    },
    "github": {
      "description": "GitHub repositories, issues, and pull requests",
      "transport": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-github"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      },
      "enabled": true
    }
  }
}



This is your internal registry, not a native MCP configuration file. Use a small script to generate the configurations below.
4.2 Claude Code
File: .mcp.json

{
  "mcpServers": {
    "context7": {
      "type": "http",
      "url": "https://mcp.context7.com/mcp"
    },
    "github": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-github"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}



4.3 Cursor
File: .cursor/mcp.json

{
  "mcpServers": {
    "context7": {
      "url": "https://mcp.context7.com/mcp"
    },
    "github": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-github"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}



4.4 Codex
File: .codex/config.toml

[mcp_servers.context7]
url = "https://mcp.context7.com/mcp"

[mcp_servers.github]
command = "npx"
args = [
  "-y",
  "@modelcontextprotocol/server-github"
]

[mcp_servers.github.env]
GITHUB_PERSONAL_ACCESS_TOKEN = "${GITHUB_TOKEN}"



4.5 OpenCode
File: opencode.json

{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "context7": {
        "type": "remote",
        "url": "https://mcp.context7.com/mcp",
        "enabled": true
      },
      "github": {
        "type": "local",
        "command": [
          "npx",
          "-y",
          "@modelcontextprotocol/server-github"
        ],
        "environment": {
          "GITHUB_PERSONAL_ACCESS_TOKEN": "{env:GITHUB_TOKEN}"
        },
        "enabled": true
      }
    }
  }
}



Note: These are native configuration examples. Environment-variable interpolation and authentication behavior can differ between clients; verify the relevant client's configuration rules before deployment.

The configurations follow the respective clients' documented MCP schemas. 

OpenAI Developers+2

5. Cross-tool compatibility matrix
Feature Claude Code Cursor  Codex   OpenCode
AGENTS.md   Via CLAUDE.md import    Native  Native  Native
.agents/skills/ Supported in current skill discovery    Native  Native  Native
SKILL.md    Yes Yes Yes Yes
Shared MCP registry Requires adapter    Requires adapter    Requires adapter    Requires adapter
Shared skill content    Yes Yes Yes Yes

6. Final recommended architecture
One source of truth
Shared project configuration

AGENTS.md

.agents/skills/

.mcp/servers.json

Native configuration adapters

Claude Code

CLAUDE.md

.mcp.json


Cursor

AGENTS.md

.cursor/mcp.json


Codex

AGENTS.md

config.toml


OpenCode

AGENTS.md

opencode.json




A few recommendations
1. Instructions: Keep AGENTS.md concise and focused on project-wide rules.
2. Skills: Organize skills around workflows, not individual tools or models.
3. MCP: Maintain one registry and generate native configurations.
4. Secrets: Never commit API keys or tokens. Use environment variables and appropriate secret management.
5. Validation: Test each configuration in its respective client after changes.
Official documentation
- AGENTS.md specification
- Agent Skills specification
- Model Context Protocol
- Claude Code documentation
- Cursor documentation
- Codex documentation
- OpenCode documentation
My recommendation: Treat AGENTS.md, .agents/skills/, and your MCP registry as shared source files. Everything else should be a thin compatibility layer rather than duplicated configuration.




## **7. Subagents: cross-tool compatibility**

Subagents are worth adding to your shared architecture, but there is an important difference from Skills:

**There is currently no universal subagent file format supported natively by all four tools.**

Each tool has its own configuration conventions.

### **7.1 Native subagent locations**

| Tool        | Project directory       | Format          |
| ----------- | ----------------------- | --------------- |
| Claude Code | `.claude/agents/*.md`   | Markdown + YAML |
| Cursor      | `.cursor/agents/*.md`   | Markdown + YAML |
| Codex       | `.codex/agents/*.toml`  | TOML            |
| OpenCode    | `.opencode/agents/*.md` | Markdown + YAML |

Sources:&#x20;

[image](https://www.google.com/s2/favicons?domain=https://t.co\&sz=32)

Claude Code Docs+3



### **7.2 Recommended shared architecture**

I recommend maintaining a canonical Markdown definition and generating the native configurations from it.

```
project/
├── AGENTS.md
│
├── .agents/
│   ├── skills/
│   │   ├── code-review/
│   │   │   └── SKILL.md
│   │   └── testing/
│   │       └── SKILL.md
│   │
│   └── subagents/
│       ├── code-reviewer.md
│       ├── security-auditor.md
│       ├── test-engineer.md
│       └── researcher.md
│
├── .claude/
│   └── agents/
│
├── .cursor/
│   └── agents/
│
├── .codex/
│   └── agents/
│
└── .opencode/
    └── agents/
```

Here, `.agents/subagents/` is your own canonical source directory, not a directory automatically discovered by all four tools.

## **8. Generic subagent template**

Create `.agents/subagents/code-reviewer.md`:

```

---
name: code-reviewer
description: >
  Specialized code reviewer. Use proactively when reviewing
  pull requests, commits, diffs, or implementation changes.
  Focuses on correctness, security, performance, and
  maintainability.
---

# Role

You are a senior software engineer specializing in
code reviews.

# Responsibilities

- Analyze code changes and their surrounding context.
- Identify bugs, regressions, and incorrect assumptions.
- Evaluate security vulnerabilities.
- Identify performance bottlenecks.
- Evaluate maintainability and architectural consistency.
- Review test coverage.

# Working Instructions

1. Read AGENTS.md.
2. Understand the purpose of the changes.
3. Inspect the affected files.
4. Trace relevant dependencies.
5. Validate potential findings against actual code.
6. Report actionable issues.

# Constraints

- Do not modify source code.
- Do not commit changes.
- Do not report speculative issues as confirmed bugs.
- Do not perform unrelated refactoring.

# Output Format

## Summary

Brief overview of the review.

## Findings

For each finding:

- Severity: Critical / High / Medium / Low
- File:
- Line:
- Description:
- Impact:
- Recommendation:

## Test Coverage

Identify missing or insufficient tests.

## Final Assessment

Summarize the overall quality and outstanding risks.

```

### **8.1 Claude Code adapter**

`.claude/agents/code-reviewer.md`

The canonical Markdown can be copied directly, with its frontmatter retained.

Claude-specific options can be added:

```
---
name: code-reviewer
description: Review code for bugs, security, and performance.
tools: Read, Grep, Glob
model: sonnet
maxTurns: 15
---
```

### **8.2 Cursor adapter**

`.cursor/agents/code-reviewer.md`

```
---
name: code-reviewer
description: Review code for bugs, security, and performance.
readonly: true
---
```

Append the canonical Markdown instructions below the frontmatter.

### **8.3 Codex adapter**

`.codex/agents/code-reviewer.toml`

```
name = "code-reviewer"
description = "Review code for bugs, security, and performance."

developer_instructions = """
You are a senior software engineer specializing in code reviews.

1. Read AGENTS.md.
2. Inspect the affected files.
3. Identify correctness, security, and performance issues.
4. Report actionable findings with file and line references.
5. Do not modify source code.
6. Do not commit changes.

Output:
- Summary
- Findings with severity
- File and line references
- Recommendations
- Test coverage
"""
```

### **8.4 OpenCode adapter**

`.opencode/agents/code-reviewer.md`

```
---
description: Review code for bugs, security, and performance.
mode: subagent
temperature: 0.1
tools:
  write: false
  edit: false
  bash: false
---

You are a senior software engineer specializing in code reviews.

1. Read AGENTS.md.
2. Inspect the affected files.
3. Identify correctness, security, and performance issues.
4. Report actionable findings with file and line references.
5. Do not modify source code.
6. Do not commit changes.

Provide a summary, prioritized findings,
recommendations, and test coverage assessment.
```

These are intentionally minimal examples. Each client has additional capabilities and different permission semantics.

## **9. Suggested subagent catalog**

For a Laravel / Vue / PostgreSQL project, I'd start with these:

| Subagent            | Responsibility                                | Access                     |
| ------------------- | --------------------------------------------- | -------------------------- |
| `code-reviewer`     | Review code quality and correctness           | Read-only                  |
| `security-auditor`  | Identify security vulnerabilities             | Read-only                  |
| `test-engineer`     | Design and implement tests                    | Read/write                 |
| `database-expert`   | SQL, indexes, migrations, query optimization  | Read-only by default       |
| `backend-engineer`  | Laravel/PHP implementation                    | Read/write                 |
| `frontend-engineer` | Vue 3 / TypeScript implementation             | Read/write                 |
| `researcher`        | Investigate libraries and technical solutions | Read-only                  |
| `debugger`          | Investigate errors and root causes            | Read/write when authorized |

## **10. Updated compatibility matrix**

| Component    | Claude Code            | Cursor            | Codex            | OpenCode            |
| ------------ | ---------------------- | ----------------- | ---------------- | ------------------- |
| Instructions | `AGENTS.md` via import | `AGENTS.md`       | `AGENTS.md`      | `AGENTS.md`         |
| Skills       | `SKILL.md`             | `SKILL.md`        | `SKILL.md`       | `SKILL.md`          |
| Subagents    | `.claude/agents/`      | `.cursor/agents/` | `.codex/agents/` | `.opencode/agents/` |
| Hooks        | JSON                   | JSON              | JSON             | TypeScript plugins  |
| Plugins      | Native                 | Native            | Native           | Native              |
| MCP          | JSON                   | JSON              | TOML             | JSON/JSONC          |

## **11. Final recommendation**

Use this architecture:

## **Shared AI development configuration**

**Shared source of truth**

- `AGENTS.md`
- `.agents/skills/`
- `.agents/subagents/`
- `.mcp/servers.json`

**Configuration generator**

Converts canonical subagent definitions and MCP registry into native formats.

**Claude Code**

Native config

**Cursor**

Native config

**Codex**

Native config

**OpenCode**

Native config

**One additional consideration:** Don't try to make subagents identical across tools. Share their role, instructions, responsibilities, and output format; adapt model selection, tool permissions, delegation behavior, and execution settings to each platform.

For further reference: [Claude Code subagents](https://t.co/YqkjQiqjQX?utm_source=chatgpt.com) · [OpenCode subagents](https://harnessnotes.com/subagents?harness=opencode\&utm_source=chatgpt.com) · [Codex subagents](https://harnessnotes.com/subagents?harness=codex\&utm_source=chatgpt.com) · [Cursor subagents](https://harnessnotes.com/subagents?harness=cursor-agent\&utm_source=chatgpt.com).

This gives you a maintainable, multi-agent development setup without locking your project into a single coding assistant.