# How Claude Code Works: Inside Anthropic's Single-Loop Coding Agent Architecture

![How Claude Code works: one agent loop inside a harness of context, subagents and permission gates](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/01-cover.jpg)

## Introduction

Claude Code is Anthropic's coding agent. It runs in the terminal, in IDEs, in a desktop app, on the web and in CI. You give it a task in plain language and it reads your code, edits files, runs commands and tests, and checks its own work before handing you a diff.

For developers who build agents, Claude Code is worth studying for one reason: its shape. At the centre is a single tool-using loop. Around that loop sits a careful harness that decides what the model sees, what it is allowed to do and how mistakes get undone. Anthropic's docs describe the harness as "the layer around the model", and that layer is where most of the interesting engineering lives. Many production agents now share this shape, so it is a good reference point before you look at anything more complex.

This post walks through the architecture as Anthropic documents it, traces one task step by step and shows a minimal version you can build with the OpenAI Agents SDK.

**[Get the free Claude Code deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Claude Code at a glance

| Question | Answer |
|---|---|
| **What** | A coding agent that works inside your repo. It reads code, edits files, runs commands and tests, and verifies its own work. |
| **Who** | Built by Anthropic. Used by individual developers, teams and CI pipelines. Anthropic says the same harness now powers many of its own agent loops, which is why the SDK was renamed the Claude Agent SDK. |
| **When** | Research preview on 24 Feb 2025, generally available on 22 May 2025, Claude Agent SDK on 29 Sep 2025, Claude Code on the web on 20 Oct 2025. |
| **Where** | On your machine by default, in Anthropic-managed or self-hosted cloud VMs, or on your machine driven from a browser (Remote Control). |
| **Why** | A chatbot sees one pasted file and cannot run anything. Real fixes need the whole project, a shell and a test run. |
| **How** | One loop with three phases: gather context, take action, verify results. The model picks a tool, the harness checks permission and runs it, and the result goes back to the model. |
| **Which pattern** | Single agent loop at the core, plus context engineering, read-only subagents, permission gates and plan mode. |

A few numbers from the [Claude Code docs](https://code.claude.com/docs/en/how-claude-code-works): the loop has **3 phases**, there are **4 permission modes** (Auto, Manual, Accept edits, Plan), and the first **200 lines (or 25KB) of MEMORY.md** load at the start of each session. On the business side, [Constellation Research reports](https://constellationr.com/insights/news/anthropics-claude-code-revenue-doubled-jan-1) a $2.5B annual run-rate for Claude Code by February 2026. That figure comes from press, not from Anthropic.

## The problem it solves

A chat assistant can describe a fix, but it cannot do the work. It sees only what you paste, cannot run your tests and cannot tell whether its suggestion compiles. Real bug fixes need the whole project, the shell and a test run, plus a way to keep the developer in control of anything risky.

The deep-dive uses a simple analogy: **Claude Code works like pairing with a senior developer at one shared screen.** You say what you want. They read around the codebase, check the team notes, try a fix, run the tests, and only do risky things after asking you.

Each part of that picture maps to a part of the architecture:

| Pairing with a senior dev | Inside Claude Code |
|---|---|
| The senior dev thinks and decides | The Claude model plus the agent loop |
| Team notes and their own notebook | CLAUDE.md and auto memory, loaded every session |
| Keyboard, terminal, search | Tools: files, search, shell, web, MCP |
| "Can you check how auth works?" | Subagents that explore and return a short answer |
| Running the tests before saying "done" | The verify phase |
| "Stop, try X" or "undo that" | Esc, mid-turn steering and checkpoints |
| "Mind if I drop this table?" | The permission gate and hooks |

The point of the analogy: the model is the smart part, but the harness around it is what makes it trustworthy enough to touch your repo.

## The architecture

![Claude Code architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/01-arch.jpg)

The diagram has an inner loop (model, gate, tools, results) inside a harness that decides what the model sees, what it may do and where the work runs. Here are the 17 components in plain words:

1. **You.** Set the goal, steer mid-task, approve risky steps, rewind mistakes.
2. **Interfaces.** Terminal, IDE, desktop app, web and CI. They are thin; the logic lives in the harness.
3. **Agent harness loop.** Model, then tool, then result, repeated until the model stops calling tools.
4. **Claude model.** Reads the context and picks the next tool call or the final answer.
5. **CLAUDE.md / AGENTS.md.** Your project rules, loaded at the start of every session.
6. **Auto memory.** Notes Claude saves as it works. The first 200 lines or 25KB of MEMORY.md load.
7. **Skills.** Packaged workflows. Only their one-line descriptions load at first; the full body loads on use.
8. **MCP servers.** External tools. Tool names are listed; full schemas load on demand.
9. **Context assembler.** Builds every request to the model from the pieces above.
10. **Tools.** Read, edit, search, shell, web and MCP tools.
11. **Permission gate.** Rules in `settings.json` are checked in the order deny, then ask, then allow. First match wins.
12. **Auto classifier.** In Auto mode, a classifier approves routine actions and blocks risky ones.
13. **Hooks.** Your own scripts at fixed events such as `PreToolUse` and `PostToolUse`. A `PreToolUse` hook that exits with code 2 blocks the call.
14. **Subagents.** Helpers with their own context window, prompt, tools and model. Only a summary comes back.
15. **Auto-compactor.** Summarises the conversation when the context window is nearly full.
16. **Session log.** History plus file checkpoints, so you can rewind edits.
17. **Execution environment.** Local machine, a cloud VM, or local execution driven remotely.

Two ideas tie these together. First, **progressive disclosure**: names and one-line descriptions go into context first and details load only when needed, so you can install many skills and MCP servers without filling the window. Second, **safety outside the model**: the model only proposes tool calls; rules, modes, the classifier and hooks decide whether they run.

## A task, step by step

![Claude Code walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/01-walk.jpg)

You type: *"The discount test is failing. Fix it."* The trace below is illustrative, built from documented behaviour (our interpretation), not a captured log.

**Phase 1: gather context**

1. Your message arrives from the terminal (or IDE, web, CI).
2. The harness builds the request: system prompt, CLAUDE.md (for example, "run tests with `pytest -q`"), memory, skill descriptions, the tool list and your message.
3. The model wants to see the failure first, so it asks to run the test.
4. `Bash(pytest *)` matches an allow rule in `.claude/settings.json`, so nobody is asked.
5. The output comes back: `assert 100 == 90` in `test_cart.py`.
6. A broad search would be noisy, so the model delegates to an Explore subagent: "find where discounts are applied".
7. The subagent greps and reads a dozen files in its own context window. None of that enters the main one.
8. A few lines come back: "`cart.py:42` `total()` ignores the discount argument".

**Phase 2: take action**

9. The model proposes a one-line edit to `total()`.
10. In Auto mode a classifier approves a normal in-repo edit. In Manual mode you would see a prompt instead.
11. Before the edit lands, the file is snapshotted, so pressing Esc twice can rewind it later.
12. The edit is applied. A `PostToolUse` hook, if you set one, runs your formatter.

**Phase 3: verify results**

13. The model re-runs the whole suite through the same gate. Every test passes.
14. No more tool calls means the turn is over.
15. You get the diff and a short explanation. You review, commit or rewind.

The thing to notice: the model never touches a file or a shell directly. Every action is a tool call that passes the same gate.

## Key design decisions and trade-offs

The deep-dive lists eight choices. Here are the main ones, with Anthropic's stated reasons and the costs.

- **One main loop, one writer.** Instead of a team of agents in a graph, there is one thread doing the work. One context and one writer are easy to follow and debug. The cost is that parallelism only comes from subagents.
- **Agentic search instead of a vector index.** Claude Code finds code with glob, grep and read. Anthropic calls semantic search "less accurate, more difficult to maintain, and less transparent" as a default. The cost is more tool calls on very large repos.
- **Progressive disclosure.** Tool schemas and skills load on use, not up front. This scales to many MCP servers, at the cost of an extra hop and a dependence on good one-line descriptions.
- **Subagents return a summary only.** This keeps the main loop focused. The cost is lost detail and more total tokens. Our interpretation is that it is worth it when reading far outweighs writing.
- **Safety in code, not in the prompt.** Rules, modes, a classifier and hooks sit outside the model. This is deterministic and auditable, and a broad deny cannot be overridden by a narrow allow. The cost is friction, and a classifier can block legitimate work.
- **Auto-compaction plus rules in files.** Compaction keeps goals and key code. The documented trade-off is that detailed instructions from early in a session may be lost, which is why lasting rules belong in CLAUDE.md.

Our reading of the docs: keep the loop simple, and make the harness smart.

## When not to use this pattern, and how it fails

### When not to use it

The deep-dive includes a decision flowchart. In short:

- **The steps are known in advance.** Use a fixed workflow (a LangGraph `StateGraph`, for example). Monthly invoice PDFs need a script plus one LLM step, not an agent loop.
- **Nothing can prove the result is right.** Build the check first: tests, validators or a judge.
- **Actions are irreversible.** Refunds and payments need code to check policy and a human to approve. The agent can only draft.
- **Sub-second latency or very tight token budgets.** A loop that reads, acts and verifies is not cheap or instant.

Good fits are bug fixes and refactors in repos with good tests, migrations made of many similar checkable edits, and research tasks that read a lot and then write a little.

### Failure modes

| Failure | What the design does | What to add in your own build |
|---|---|---|
| Destructive command (`rm -rf`, force-push) | Deny-first rules, permission modes, the Auto classifier, blocking hooks | A deny list, a sandbox, approval on writes outside the repo |
| Prompt injection from a README or web page | Gated actions still pass the gate. The docs warn that Bash rules are not a security boundary. | Treat tool output as data, keep secrets out of the sandbox, allow-list network access |
| Irreversible remote effect | Checkpoints cover local files only; permissions control remote actions | Always "ask" for deploys and database writes, dry-run first |
| Lost instructions after long sessions | Compaction keeps requests and key code; Compact Instructions guide it | Put lasting rules in the rules file |
| Gaming the tests | Plan mode, reviewed diffs, hooks that block protected paths | Deny edits to `tests/` or flag them in review |
| Doom loop | Esc to stop; type a correction mid-turn | A turn limit and a retry budget |

The rule of thumb from the PDF: if a mistake can be undone, let the agent try. If it can't, make code, not the model, decide whether it runs.

## Build a mini version yourself

Here is the core of the pattern, condensed from the deep-dive's kit. It uses the OpenAI Agents SDK: a read-only explorer subagent exposed as a tool, an edit tool that always needs approval, a shell tool gated by a rule function, and the pause-approve-resume loop.

```python
from agents import Agent, Runner, function_tool

SAFE_CMDS = ("pytest", "git status", "git diff", "ls")

@function_tool(needs_approval=True)            # every edit asks a human first
def edit_file(path: str, old: str, new: str) -> str:
    """Replace one exact, unique occurrence of `old` with `new`."""
    ...

async def risky(_ctx, args: dict, _call_id: str) -> bool:
    return not args.get("cmd", "").strip().startswith(SAFE_CMDS)

@function_tool(needs_approval=risky)          # the permission gate as a rule
def run_command(cmd: str) -> str: ...

explorer = Agent(name="explorer", tools=[read_file, search],
    instructions="Read-only. Reply with file paths, line numbers, findings.")

coder = Agent(name="coder", tools=[read_file, search, edit_file, run_command,
    explorer.as_tool(tool_name="explore", tool_description="Read-only investigation.")],
    instructions="Loop: gather context, act, verify. Run tests after any edit.")

async def run_turn(history):
    result = await Runner.run(coder, history, max_turns=40)
    while result.interruptions:                 # paused on a gated tool
        state = result.to_state()
        for item in result.interruptions:
            ok = input(f"Allow {item.name}? [y/N] ") == "y"
            state.approve(item) if ok else state.reject(item)
        result = await Runner.run(coder, state, max_turns=40)
    return result
```

The full 136-line runnable kit adds path locking to the project folder, capped tool output, lazy skill loading, an audit hook (like `PostToolUse`) and a compaction step. The PDF also includes copy-paste templates for `AGENTS.md`, `.claude/settings.json` and a path-protection hook, a rollout checklist and three adapt-it recipes (an internal ops agent, a data-cleanup agent and a support macro agent).

**[Get the free Claude Code deep-dive with the full kit →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. What is an "agentic harness", and why does it matter as much as the model?**
The harness is everything around the model: tools, the context it sees, permissions, memory and compaction. Claude Code's docs describe it as "the layer around the model". With the same model, a better harness gives fewer wasted steps, safer actions and longer tasks.

**2. Why is the main loop single-threaded instead of a team of agents?**
One context and one writer keep decisions consistent and easy to debug. Parallelism is used where it is safe, in read-only subagents. Multi-agent setups pay off for parallel reading; for writing code they mostly add conflicts and tokens.

**3. How would you design the permission system?**
Put rules in code with a fixed order: deny, then ask, then allow, with first match winning. Add modes for trust levels, from plan-only to auto with a classifier. Scope the rules so org policy beats project, which beats personal, and log every decision.

**4. What can't checkpoints undo, and how do you design around it?**
Checkpoints cover local file edits only, not databases, APIs or deploys. Make remote writes "ask" or deny, and dry-run them first. Make external actions idempotent and reversible where you can.

The PDF has 22 questions with model answers across fundamentals, design, trade-offs, scaling, safety and behavioural rounds, plus a whiteboard walkthrough for "Design a coding agent like Claude Code".

## Key takeaways

- Claude Code is one tool-using loop (gather context, act, verify) inside a carefully built harness.
- Context is loaded lazily: rules files always, skill bodies and MCP schemas only when used.
- Subagents do the heavy reading in their own context and return only a summary. One loop does the writing.
- Safety lives in code: deny-first rules, permission modes, an Auto classifier and hooks.
- Checkpoints make local edits cheap to undo. Remote effects need permission rules instead.
- If you can write a `Runner` loop, you can build the core. The harness is the hard part.

## FAQ

### Is Claude Code a multi-agent system?

Not in the main loop. One loop does all the writing. Subagents such as Explore and Plan are read-only helpers that run in their own context and return a summary. Custom subagents can nest up to three layers by default, according to the docs.

### What are the four permission modes?

Auto (a classifier approves routine actions and blocks risky ones), Manual (asks you), Accept edits, and Plan (explore and propose, no edits). The docs say Auto is the starting mode from v2.1.283; they give no date for that change.

### Can I build the same pattern with the OpenAI Agents SDK?

Yes. The deep-dive's kit uses `Runner.run()`, `needs_approval` for gated tools, `as_tool()` for a read-only subagent, `RunHooks` for an audit log and a summariser agent for compaction. It was tested on `openai-agents` 0.27.

### Is the deep-dive free?

Yes. The Claude Code deep-dive is free on the Wingman AI shop as part of the free 30-PDF pack, 30 Agentic Architectures: The Deep-Dive Pack.

## Sources

- [Claude Code docs: How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) (loop, tools, context, compaction, modes, environments)
- [Claude Code docs: Configure permissions](https://code.claude.com/docs/en/permissions)
- [Claude Code docs: Hooks reference](https://code.claude.com/docs/en/hooks)
- [Claude Code docs: Subagents](https://code.claude.com/docs/en/sub-agents)
- [Anthropic: Claude 3.7 Sonnet and Claude Code (24 Feb 2025)](https://www.anthropic.com/news/claude-3-7-sonnet)
- [Anthropic: Introducing Claude 4 (22 May 2025)](https://www.anthropic.com/news/claude-4)
- [Claude blog: Building agents with the Claude Agent SDK (29 Sep 2025)](https://claude.com/blog/building-agents-with-the-claude-agent-sdk)
- [Anthropic: Claude Code on the web (20 Oct 2025)](https://www.anthropic.com/news/claude-code-on-the-web)
- [OpenAI Agents SDK: Human-in-the-loop](https://openai.github.io/openai-agents-python/human_in_the_loop/)
- [Constellation Research: Claude Code revenue](https://constellationr.com/insights/news/anthropics-claude-code-revenue-doubled-jan-1) (reported)

## Conclusion

Claude Code shows that a production coding agent does not need a complex multi-agent graph. It needs one clear loop and a harness that controls context, permissions and undo. If you are building an agent at work, start with the loop, add read-only subagents only for heavy reading, and put every risky decision in code.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

For what we found across all 30 systems, read the overview: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack).
