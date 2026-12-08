**English** · [中文](https://github.com/tercel/tercel/blob/main/README-zh.md)

# Tercel

**Define once. Govern every call. Zero-I/O, protocol-neutral governance microkernel for code & AI agents. One contract → Code, CLI, MCP, A2A. (Py · TS · Rust)**

I work on the boundary where an agent stops reasoning and starts *causing things to happen*.

> **MCP tells an agent what it can call. [apcore](https://github.com/apstack/apcore) decides whether this call — with these arguments, in this environment, by this identity — should happen at all, and leaves evidence that it did.**

Most of the agent-tooling stack today is a discovery problem solved twice and an authorization problem solved zero times. A tool schema tells a model how to format a call. It says nothing about who may make it, what it may touch, whether a human must approve it first, or what record survives afterwards. Those questions do not belong in the model's reasoning loop — they belong at the execution boundary, enforced identically no matter which protocol carried the request.

That is the position [**apcore**](https://github.com/apstack/apcore) takes:

```text
                  ┌──────────────────────────────────────────┐
                  │     Agent  ·  Human  ·  Application       │
                  └────────────────────┬─────────────────────┘
                                       │
          ┌──────────┬──────────┬──────┴────┬──────────┬──────────┐
          ▼          ▼          ▼           ▼          ▼          ▼
       ┌─────┐   ┌───────┐  ┌───────┐   ┌──────┐   ┌───────┐  ┌────────┐
       │ MCP │   │  A2A  │  │  CLI  │   │ HTTP │   │OpenAI │  │ direct │
       └──┬──┘   └───┬───┘  └───┬───┘   └──┬───┘   └───┬───┘  └───┬────┘
          └──────────┴──────────┴─────┬────┴───────────┴──────────┘
                                      ▼
              ╔═══════════════════════════════════════════════╗
              ║              apcore runtime                   ║
              ║   schema · ACL · approval gate · middleware    ║
              ║          observability · audit trail          ║
              ╚═══════════════════════┬═══════════════════════╝
                                      ▼
                  ┌──────────────────────────────────────────┐
                  │      your existing business logic        │
                  │           (unchanged)                    │
                  └──────────────────────────────────────────┘
```

Define a governed capability once. Expose it through any surface. The guarantees do not change when the transport does.

---

## The ecosystem

Everything below lives under [**@apstack**](https://github.com/apstack).

**Core standard** — a protocol specification with three independent implementations, held together by cross-language conformance fixtures rather than by a shared codebase. [Full documentation →](https://apcore.apstack.org/)


## Developer tooling

Separately, a set of Claude Code skills for the parts of engineering that reward a checklist over improvisation:

| | |
|---|---|
| [**code-forge**](https://github.com/tercel/code-forge) | TDD-driven implementation — plan, execute, debug, review, worktree and branch lifecycle, parallel agent dispatch |
| [**spec-forge**](https://github.com/tercel/spec-forge) | PRD, SRS, technical design, and test plans — standalone, or as one traceability chain |
| [**theory-forge**](https://github.com/tercel/theory-forge) | Academic rigor auditing — citation truth, falsifiability, Toulmin argument structure, scope discipline, counter-argument engagement |
| [**research-forge**](https://github.com/tercel/research-forge) | Technical and business due diligence on open-source projects and products |
| [**prompt-coach**](https://github.com/tercel/prompt-coach) | Real-time prompt and target-language coaching, as a `UserPromptSubmit` hook |
| [**agent-skill-bundler**](https://github.com/tercel/agent-skill-bundler) | Port Claude Code skills to other agent platforms |
| [**tercel-claude-plugins**](https://github.com/tercel/tercel-claude-plugins) | The marketplace that ships them |

---

## Elsewhere

[apstack.com](https://apstack.com/) · [@tercelyi](https://x.com/tercelyi) · [LinkedIn](https://www.linkedin.com/in/tercel-yi)

Issues and design discussions are welcome on any repository above — particularly the hard parts: authorization semantics, cross-language conformance, and what an agent is entitled to assume when a call comes back denied.
