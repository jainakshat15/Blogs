# How Kiro Works: Inside AWS's Spec-Driven Coding Agent Architecture

![How Kiro works: requirements, design and tasks files feeding a task executor](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/06-cover.jpg)

## Introduction

Most coding agents start from a chat message and go straight to code. Kiro, the agentic IDE from Amazon Web Services, adds a step in between. In spec mode, your prompt first becomes three Markdown files: requirements, a design and a task list. You review and approve each one. Only then do agents implement the tasks, one at a time, while hooks run your linter and tests in the background.

Kiro launched in preview in July 2025 and is now also a CLI and a web app. For developers who already build agents with LangGraph, the OpenAI Agents SDK or CrewAI, it is a clear, well-documented example of the plan-and-execute pattern with human gates, plus deterministic hooks that do not rely on the model remembering anything.

**[Get the free Kiro deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

This post walks through how Kiro is put together, based on Kiro's own docs and blog posts. Where a step is our reading of the docs rather than something Kiro states, we say so.

## Kiro at a glance

| Question | Answer |
|---|---|
| **What** | An agentic IDE that plans in files. It turns a prompt into requirements, a design and tasks, then agents implement the tasks. You can also just chat; specs are for work worth planning. |
| **Who** | Built by AWS, used by individual developers and teams from the IDE, the terminal (Kiro CLI) or the web. Kiro says 100,000+ developers tried it in its first five days ([Kiro blog, company figure](https://kiro.dev/blog/one-year/)). |
| **When** | Preview in July 2025, generally available in November 2025. A shared harness for every client followed in August 2026, then model cascading and LLM-reviewed approvals in November 2026. |
| **Where** | The IDE is built on Code OSS, so VS Code settings and Open VSX plugins work. The same harness runs locally or in a cloud sandbox for the CLI and web. |
| **Why** | A long chat hides decisions. Writing requirements and design down makes intent reviewable and reusable. |
| **How** | `requirements.md` → `design.md` → `tasks.md`, each approved by you. Then the executor runs tasks in order and ticks them off, while hooks run checks. |
| **Which pattern** | Plan-and-execute with three human gates, event-driven hooks that run code on file and tool events, and steering files plus the spec itself as durable memory. |

## The problem it solves

Prompts lose the "why". After a long chat session with an agent, the decisions that shaped the code are buried in a transcript. A few weeks later, nobody knows what was agreed, and the next agent session starts from scratch.

The deep-dive uses a building analogy. Nobody builds a house extension by telling a builder "make it nice" and walking off. You agree what you need, sign the plans, and the builder works through numbered work orders while an inspector checks each change. Kiro maps onto that directly:

- The client's brief is your feature prompt in spec mode.
- The list of needs is `requirements.md`, with user stories and acceptance criteria.
- The architect's plans are `design.md`, built from the approved requirements and your codebase.
- The numbered work orders are `tasks.md`, each linked back to a requirement.
- The client's signature is the approval gate on each file.
- The house rules are steering files.
- The inspector is agent hooks.

The core idea is to move the plan out of the chat and into versioned files. Then people can review it, agents can follow it, and the next session can pick it up.

## The architecture

![Kiro architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/06-arch.jpg)

The diagram has 14 numbered components. The layout is our interpretation of Kiro's docs. Kiro has not documented its internal prompts or how the harness splits work between sub-agents, so those are not drawn.

1. **You.** Describe the feature, then edit and approve each spec file.
2. **Clients.** The IDE, CLI, web and mobile. Since August 2026 they only render; the logic lives in the harness ([Kiro blog](https://kiro.dev/blog/one-agent/)).
3. **Models.** Your choice of model, or "Auto", which starts on an efficient model and hands stalled sessions to a stronger one ([model cascading](https://kiro.dev/blog/model-cascade/)).
4. **Steering.** Markdown files in `.kiro/steering/`. Three foundation files (`product.md`, `tech.md`, `structure.md`) load every time. Others load by inclusion mode: `always`, `fileMatch`, `manual` or `auto`. Kiro also reads `AGENTS.md` ([steering docs](https://kiro.dev/docs/steering/)).
5. **Agent harness.** One server shared by every client, so sessions can move between laptop, cloud and phone.
6. **requirements.md.** User stories with acceptance criteria in EARS form ("WHEN &lt;event&gt; THE SYSTEM SHALL &lt;response&gt;"). Bugs get a `bugfix.md` with a bug analysis instead.
7. **design.md.** Architecture, data flow, interfaces, error handling and a testing strategy, generated from the approved requirements and an analysis of your code.
8. **tasks.md.** A checklist of tasks and sub-tasks in dependency order, each linked to the requirements it serves.
9. **Task executor.** Runs one task, or a "wave" of independent tasks when you choose "run all", and ticks each box when done ([specs docs](https://kiro.dev/docs/specs/)).
10. **Permission gate.** Permission rules first (deny always wins), then an optional LLM review for actions the rules don't cover, then you.
11. **Tools.** File edits, shell commands and MCP servers.
12. **Codebase.** Your repo, where the edits land.
13. **Checkpoints.** Restore points that revert both files and conversation context.
14. **Agent hooks.** JSON files in `.kiro/hooks/` that pair a trigger (such as `PostFileSave`, `PreToolUse`, `PostToolUse` or `Stop`) with an action: a shell `command` or an `agent` prompt ([hooks docs](https://kiro.dev/docs/hooks/)).

## A task, step by step

![Kiro walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/06-walk.jpg)

Here is one feature traced through the diagram. In spec mode you type: "Let users export a report as CSV." This is an illustrative trace we built from Kiro's docs, not a captured session.

**Phase 1: requirements and design**

1. You pick Spec and describe the feature in one sentence.
2. Steering loads: `product.md`, `tech.md` ("FastAPI, pytest"), `structure.md`, plus a scan of the reports code.
3. The harness writes three user stories with EARS criteria, for example "WHEN a user clicks Export THE SYSTEM SHALL download the visible rows as CSV."
4. You review and add one: "WHEN a report has over 50,000 rows THE SYSTEM SHALL email a link instead."
5. The harness writes `design.md`: a streaming endpoint, the email fallback, error cases and a test strategy.
6. You approve the design as written.

**Phase 2: tasks**

7. The harness writes five tasks, each tagged with the requirement it serves: serializer, endpoint, fallback, tests, docs.
8. You approve the list and start task 1 (or "run all" to go in dependency waves).

**Phase 3: execute**

9. The executor reads task 1 together with the design and steering.
10. It writes `reports/csv.py`. In Supervised mode you see the hunk; in "Accept file changes" mode it just lands.
11. Running `pytest` matches an allow rule. An unknown command would go to LLM review or to you.
12. A `PostFileSave` hook runs the linter and the unit tests. One test fails.
13. The failure comes back to the executor, which fixes an off-by-one error in the header row.
14. Task 1 is ticked in `tasks.md`. The next task starts from the same spec.
15. At the end you get code, tests and the spec, committed together for the next session.

Five of the fifteen steps happen before any code is written, and three of those are you. That is the trade: more reading up front, fewer surprises in the diff.

## Key design decisions and trade-offs

The deep-dive covers eight choices. The reasons mix Kiro's stated goals with our interpretation.

- **The plan lives in versioned spec files, not the chat.** It is reviewable, diffable and survives the session. The cost is more files to keep current.
- **EARS acceptance criteria instead of free text.** A fixed sentence shape exposes edge cases and maps to tests. Since general availability, Kiro can also turn criteria into property-based tests ([Kiro GA post](https://kiro.dev/blog/general-availability/)). The cost is that it reads stiffly and takes time to check.
- **A gate per file, optional.** You catch a wrong "what" before a wrong "how". The cost is a slower start, which is why Quick spec exists.
- **One task at a time, or waves.** Small diffs and a clear "done". Waves need tasks that don't touch the same files.
- **Hooks on events, not reminders in the prompt.** A hook always runs, and a command hook is plain code. Badly scoped hooks can fire too often or loop.
- **Steering with inclusion modes.** Only relevant rules load. An `auto` rule depends on a good description to be picked.
- **Rules, then LLM review, then you.** Fewer prompts without "trust all tools". Kiro reports that in one sampled internal week, about 70% of actions were settled by permission rules and the rest went to LLM review ([Kiro blog, internal figure](https://kiro.dev/blog/introducing-approve-for-me/)). An LLM judge can be wrong, so deny rules stay on top.
- **One harness server for every client.** Features are built once and sessions move between surfaces. The cost is a protocol layer to maintain.

Our one-line reading of all eight: make intent a file, make checks automatic, make trust adjustable.

## When not to use this pattern, and how it fails

### When not to use it

Specs pay off when intent needs to outlive the chat. For small, obvious changes they are just paperwork. Poor fits include:

- One-line fixes and renames
- Spikes where you don't yet know what you want
- UI polish judged by eye rather than criteria
- Teams that will rubber-stamp every gate

Good fits are new features that span several files and people, and regulated work where the "why" must be on record. Adding SSO to an admin app, for example, suits a design-first spec, because the architecture is the risk.

### Failure modes

Plan-first systems fail differently from plain agent loops, because the plan itself can be wrong, stale or ignored.

- **Rubber-stamp gates (high).** Every spec is approved in seconds and bugs trace back to bad criteria. Name a reviewer per gate.
- **Spec drift (high).** The code changes but the spec still describes last month. Kiro can refresh specs from code changes; a CI check that flags code edits with no spec update helps.
- **Risky commands (high).** A task runs a destructive shell command. Rules come first and deny wins; add deny rules for deletes, deploys and database writes. Approval is not containment, so a sandbox is a separate layer.
- **Wrong criteria (medium).** Tests pass but test the wrong behaviour. Have someone other than the author approve requirements.
- **Hook loops (medium).** A save hook edits a file, which fires the hook again. Kiro has matchers and per-hook timeouts (60 seconds by default); exclude a hook's own outputs.

## Build a mini version yourself

The core of the pattern is a stage machine with a human gate after each stage. Here it is condensed from the LangGraph kit in the PDF (tested on `langgraph` 1.3). `llm()`, `ROOT`, `SPEC` and the executor nodes are defined in the full file.

```python
from langgraph.graph import START, StateGraph
from langgraph.types import Command, interrupt

STAGES = {
    "requirements": "Write requirements.md: user stories with EARS criteria: "
                    "WHEN <event> THE SYSTEM SHALL <response>.",
    "design": "Write design.md from the approved requirements and the code map.",
    "tasks": "Write tasks.md as a checklist: '- [ ] 1. <task> (Req 1.2)'.",
}
ORDER = list(STAGES)

def make_writer(stage):
    def write(state):
        earlier = "".join((SPEC / f"{s}.md").read_text() for s in ORDER[:ORDER.index(stage)])
        text = llm(STAGES[stage], f"{FEATURE}\n{earlier}\nFeedback: {state.get('feedback')}")
        (SPEC / f"{stage}.md").write_text(text)
        return {"feedback": ""}
    return write

def make_gate(stage, next_node):
    def gate(state):
        answer = interrupt({"review": f"{stage}.md"})        # pause for a human
        if answer.strip().lower() in ("y", "yes"):
            return Command(goto=next_node)
        return Command(goto=f"write_{stage}", update={"feedback": answer})  # redo
    return gate

graph = StateGraph(State)
for i, stage in enumerate(ORDER):
    nxt = f"write_{ORDER[i + 1]}" if i + 1 < len(ORDER) else "implement"
    graph.add_node(f"write_{stage}", make_writer(stage))
    graph.add_node(f"review_{stage}", make_gate(stage, nxt))
    graph.add_edge(f"write_{stage}", f"review_{stage}")
```

Anything other than "y" at a gate is treated as feedback, and the stage is rewritten with it. The executor that follows picks the first unticked task, asks for approval before writing, runs file-save hooks, and ticks the box. It is not allowed to write inside `.kiro/`, so specs change only through gated stages.

The full 138-line runnable kit, steering and hook templates, an EARS requirements example, a build checklist, a rollout plan and three adapt-it recipes (data pipelines, policy-driven changes, support runbooks) are in the free PDF.

**[Get the free Kiro deep-dive →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. What is spec-driven development, and how is it different from prompting an agent?**
The agent writes the plan as files (requirements, design, tasks) before writing code, and a human reviews each file. The code then follows the approved plan. With plain prompting, the plan lives in the chat, where it is hard to review or reuse.

**2. What is EARS, and why use it for agent-written requirements?**
EARS is a fixed sentence shape: "WHEN &lt;event&gt; THE SYSTEM SHALL &lt;response&gt;". It forces edge cases into the open and is easy to check. Each criterion maps to a test, so "done" is defined up front.

**3. How would you model the spec workflow in LangGraph?**
One node per stage writes a file, and a gate node after each uses `interrupt()`. The gate routes with `Command`: on to the next stage on approval, or back to the same stage with feedback. Add a checkpointer so the run can pause for days and resume.

**4. Hooks or instructions in the prompt for things like linting?**
A prompt is a request, and the model may forget it under a long context. A hook always runs and returns a real exit code. Use agent-prompt hooks only for judgment tasks, like updating docs.

The PDF has 22 questions with model answers across fundamentals, design, trade-offs, scaling and cost, safety and behavioural rounds, plus a six-step whiteboard walkthrough for "Design a spec-driven coding agent like Kiro".

## Key takeaways

- **Intent is a file.** Requirements, design and tasks are reviewable and versioned with the code.
- **One sentence shape.** EARS criteria turn "done" into tests.
- **Put gates where mistakes are cheap.** Catch the wrong "what" before the wrong "how".
- **One task at a time.** Small diffs and ticked boxes; run waves only when tasks don't share files.
- **Hooks are guarantees.** Lint and tests run on every save, not on request.
- **Pick the ceremony per task.** Chat, Quick spec or a full spec.

## FAQ

### Is Kiro only an IDE?

No. It started as an IDE built on Code OSS, and now also runs as the Kiro CLI and a web app. Since August 2026 all clients share one agent harness, according to Kiro's blog.

### Do I have to approve three files for every change?

No. You can just chat for small work, and a Quick spec writes all three files in one pass without approval gates.

### What is the difference between steering and hooks?

Steering files shape the context the model sees, so they are a request. Hooks run a shell command or inject a prompt on an event such as a file save, so they always happen.

### Which framework does the starter kit use?

LangGraph. The spec stages are nodes, the approval gates use `interrupt()`, and a checkpointer lets the run resume.

### Is the deep-dive free?

Yes. It is free on the Wingman AI shop as part of the 30 Agentic Architectures pack, which has 30 PDFs.

## Sources

- [Kiro: Introducing Kiro (14 July 2025)](https://kiro.dev/blog/introducing-kiro/)
- [Kiro docs: Specs](https://kiro.dev/docs/specs/)
- [Kiro docs: Hooks](https://kiro.dev/docs/hooks/)
- [Kiro docs: Steering](https://kiro.dev/docs/steering/)
- [Kiro docs: Accept file changes and Supervised modes](https://kiro.dev/docs/ide/chat/autopilot/)
- [Kiro: Generally available (November 2025)](https://kiro.dev/blog/general-availability/)
- [Kiro: One agent, every surface (3 August 2026)](https://kiro.dev/blog/one-agent/)
- [Kiro: Model cascading (6 November 2026)](https://kiro.dev/blog/model-cascade/)
- [Kiro: Introducing Approve for me (10 November 2026)](https://kiro.dev/blog/introducing-approve-for-me/)
- [Kiro: One year of Kiro (14 July 2026)](https://kiro.dev/blog/one-year/)
- [Amazon press release: AWS unveils frontier agents (2 December 2025)](https://press.aboutamazon.com/2025/12/aws-unveils-frontier-agents-a-new-class-of-ai-agents-that-work-as-an-extension-of-your-software-development-team)

## Conclusion

Kiro's main idea is simple to copy: before an agent writes code, make it write down what it will build and how, and have a person sign off. Hooks then make the checks automatic, and adjustable permissions decide how much the agent can do on its own. You can build the same shape in LangGraph with a stage machine, `interrupt()` gates and a task executor that reads a checklist.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

Read the overview of all 30 systems: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack)
