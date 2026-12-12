# How Gemini Deep Research Works: Inside Google's Plan-First Research Agent Architecture

![How Gemini Deep Research works: an editable plan, then an async task manager running sub-tasks](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/09-cover.jpg)

## Introduction

Gemini Deep Research does something most research agents skip: before it spends any real compute, it shows you its plan. You ask a question, Gemini drafts a multi-point research plan, you edit it and press Start. Only then does an asynchronous task manager run the sub-tasks, in parallel where it can, while keeping shared state so one failed step doesn't restart the job.

Google launched it in the Gemini app in December 2024, and since December 2025 developers can call the same agent through the Gemini Interactions API. For anyone who has used LangGraph's `interrupt()` or a checkpointer, it is the clearest public example of plan-and-execute with a human gate and durable execution.

**[Get the free Gemini Deep Research deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

This post is based on Google's overview page, its December 2025 API blog post and the Gemini API docs. Google doesn't say whether the "task models" are separate agents, and the order of the flow below is our interpretation.

## Gemini Deep Research at a glance

| Question | Answer |
|---|---|
| **What** | A research agent that plans first. It drafts a multi-point plan you can edit, browses up to hundreds of sites, and writes a cited report you can turn into Canvas content or an audio overview. |
| **Who** | Built by Google, for users in the Gemini app (150 countries and 45+ languages, per Google) and, since December 2025, for developers through the Gemini Interactions API. |
| **When** | Launched in December 2024 on Gemini 1.5 Pro, then moved to 2.0 Flash Thinking, 2.5 Pro and Gemini 3. The developer agent arrived in December 2025. |
| **Where** | Runs in Google's cloud as a background job: you can close the app and get notified. With opt-in it can also read Gmail, Drive and Chat. |
| **Why** | A long run on the wrong angle wastes minutes of compute. Showing the plan first lets you steer cheaply, and durable state means one failed step doesn't restart everything. |
| **How** | Plan, approve, async tasks, report. A planner splits the job, you approve, a task manager runs sub-tasks in parallel or in order with shared state, and Gemini reasons over the findings to write the report. |
| **Which pattern** | Plan-and-execute with a human-approved plan, orchestrator-workers (a task manager dispatching task models), and retrieval using a 1M-token context plus a RAG setup for follow-ups. |

## The problem it solves

The cheapest moment to fix a research job is before it runs. A plan is short, readable and cheap to change; a 10-minute run is not. And a long job touches hundreds of pages, so some fetches will fail. If one failure means starting over, the whole job becomes fragile.

The deep-dive compares Gemini Deep Research to a well-run renovation. The contractor writes a plan, you mark it up and sign. A site manager books the trades: some work at the same time, some wait for others. A job binder tracks every step, so a no-show doesn't restart the job, and you get a call when it's done.

| A well-run renovation | Inside Gemini Deep Research |
|---|---|
| The contractor writes a plan | The planner turns your prompt into a multi-point plan |
| You mark it up and sign | Editable plan plus Start: the human gate before heavy compute |
| A site manager books the trades | Async task manager: decides what runs in parallel and what in order |
| Trades do the actual work | Task models and tools: search, browse, read files, find gaps |
| The job binder | Shared state: failures are retried without restarting the task |
| "Why did you move that wall?" | 1M-token context plus RAG for follow-up questions |
| A call, then a handover pack | Notification plus a cited report |

## The architecture

![Gemini Deep Research architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/09-arch.jpg)

The diagram has 15 components, taken from Google's overview page, API blog and docs.

1. **You.** Ask, edit the plan, press Start.
2. **Gemini app or API.** The app, or the Interactions API for developers.
3. **Planner.** Splits the job into sub-tasks, producing what Google calls a "personalized multi-point research plan" ([Google](https://gemini.google/overview/deep-research/)).
4. **Research plan.** Shown to you before research starts; you can refine it.
5. **Async task manager.** Google describes a "novel asynchronous task manager" that keeps shared state between the planner and the task models, so errors can be handled without restarting the whole task.
6. **Shared state.** Saved progress that the planner and tasks can both read.
7. **Task models.** Run sub-tasks in parallel or in order. Google says Deep Research "intelligently determines which sub-tasks can be tackled simultaneously and which need to be done sequentially", but doesn't publish how that is decided or how many run at once.
8. **Google Search.** Search plus deeper navigation into sites.
9. **Your sources.** Uploads, File Search stores and Workspace data (opt-in).
10. **MCP servers.** Your own tools, in preview in the API.
11. **Context plus RAG.** Gemini's 1M-token context window, "complemented with a RAG setup", so follow-ups can use what the session learned.
12. **Report writer.** Gemini reasons over the findings, flags inconsistencies and runs several self-review passes.
13. **Thinking panel.** Shows what it has learned and what it will do next.
14. **Cited report.** Opens in Canvas, as an audio overview, or as an export.
15. **Notification.** Close the app and come back later.

Inside each task, the December 2025 agent uses Gemini 3 Pro as its reasoning core, "trained using multi-step reinforcement learning for search" ([Google blog](https://blog.google/technology/developers/deep-research-agent-gemini-api/)). It formulates queries, reads results, identifies knowledge gaps and searches again. The gap check is what makes it research rather than retrieval.

For developers, the agent is reached through the Interactions API with `background=True`: the call returns at once, and you poll the interaction id until it is `completed` or `failed`. Follow-ups use `previous_interaction_id`. In the API, `collaborative_planning` returns the plan instead of a report so you can refine and approve it over turns ([Gemini API docs](https://aistudio.google.com/docs/deep-research)). Since April 2026 there are two agent versions in preview: a faster one and a "max" one for depth.

## A task, step by step

![Gemini Deep Research walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/09-walk.jpg)

You type: "How can data centres cut water use, and what does each option cost?" This is an illustrative trace of documented behaviour (our interpretation), not a captured log.

**Phase 1: plan**

1. You choose Deep Research and send the question.
2. Gemini drafts a plan: cooling options, water data, costs, rules.
3. The plan appears in the app before any heavy research starts.
4. You drop "rules", add "focus on Europe" and press Start.

**Phase 2: execute**

5. The plan becomes sub-tasks, and the model decides which can run in parallel.
6. Wave 1: "options" and "water data" run at the same time.
7. Each task writes queries, reads results, finds a gap and searches again.
8. Findings and their sources build up in the session's memory.
9. One fetch fails. The task manager retries that step from shared state; the other task keeps its results.
10. Wave 2: "costs" runs after wave 1, because it needs the list of options.
11. Cost figures land in memory next to the earlier findings.

**Phase 3: report and follow up**

12. Gemini reasons over everything, flags conflicts and runs self-review passes.
13. You get a cited report, and a notification even if you closed the app.
14. You ask a follow-up: "Which option is cheapest below 5 MW?"
15. It is answered from the session's context and RAG store, with no new research run.

Only one step needs you (step 4), and it comes before the expensive part. After that, the task manager owns scheduling and recovery, and the model owns the reading.

## Key design decisions and trade-offs

- **An editable plan before the run.** Steering is cheapest before compute is spent. The cost is an extra step, and some users approve without reading.
- **An async task manager with shared state.** Failures retry one step, and users can leave. The cost is a state store, retries and idempotent steps to build and run. Our interpretation: this is the same idea as a checkpointer in LangGraph or a durable workflow engine.
- **The model decides parallel versus sequential.** It adapts to each question, but run time and cost are harder to predict (our interpretation). Parallel tasks can also overlap or disagree, so the writer has to reconcile them.
- **A 1M-token context plus RAG.** Long context lets the writer see the whole picture; RAG keeps follow-ups cheap and focused. The cost is two systems to keep consistent, and very long contexts are expensive and can bury details.
- **A model trained with multi-step RL for search.** Google says this gives better gap-finding and fewer hallucinations. It needs training at scale. Google also reports that letting the agent explore parallel trajectories improves answer verification (pass@8 versus pass@1).
- **A background job with a notification.** It fits minutes-long work, but means polling, reconnects and a "come back later" experience. Google's docs note a stream can drop (for example after 600 seconds), so clients should check status and reconnect.
On numbers: Google reports 46.4% on Humanity's Last Exam for the December 2025 agent on Gemini 3 Pro, and released DeepSearchQA, an open benchmark of 900 hand-made tasks across 17 fields ([Google blog](https://blog.google/technology/developers/deep-research-agent-gemini-api/)). These are vendor-run figures, and we don't compare them with other research agents. Google doesn't publish usage counts for Deep Research.

Our one-line reading: agree on the plan, then make the run survivable.

## When not to use this pattern, and how it fails

### When not to use it

A plan gate and a durable task manager add real machinery. They pay off for long, costly jobs that split into parts. Poor fits:

- Quick factual questions like "Who is the CEO of X?" Plain search is faster.
- Tasks where every step depends on the last, such as debugging why a build fails. Use a single tool-using loop.
- Chat experiences where users expect an answer in seconds.
- Tiny jobs, where the plan costs more than the run.

A cheap middle ground is to estimate size from the draft plan and skip the gate below a threshold, say two sub-tasks.

### Failure modes

- **Rubber-stamp plan (high).** Users press Start without reading. Highlight assumptions and ask one question about the riskiest one.
- **Injected instructions (high).** A page or email tries to steer the agent. Workspace access is opt-in and tools can be restricted in the API. Treat pages and mail as data, keep write tools out, and screen tool output.
- **Duplicate side effects on retry (high).** A retried step repeats a write. Make steps idempotent and keep research read-only.
- **Plan too broad (medium).** Ten sub-tasks and a huge bill. Cap sub-tasks and tool calls, and show an estimate.
- **Parallel tasks disagree (medium).** Keep sources per finding and make the writer name conflicts.
- **Dropped connection (medium).** Store the job id and reconnect; never restart.

Rule of thumb from the PDF: put the human where reading takes seconds (the plan), and put code where failures happen (state, retries, budgets).

## Build a mini version yourself

The core is a planner, an `interrupt()` gate for plan approval, and waves of parallel workers fanned out with `Send`, all saved by a checkpointer. Condensed from the LangGraph kit in the PDF (tested on `langgraph` 1.3 with the SQLite checkpointer); `plan`, `worker`, `next_wave` and `synthesize` are in the full file.

```python
import operator
from typing import Annotated, TypedDict
from langgraph.graph import START, StateGraph
from langgraph.types import RetryPolicy, Send, interrupt

class State(TypedDict, total=False):
    question: str
    plan: list[dict]          # [{"id": "t1", "question": "...", "wave": 0}, ...]
    wave: int
    findings: Annotated[list[dict], operator.add]   # parallel workers append safely
    report: str

def review_plan(state: State) -> State:
    approved = interrupt({"plan": state["plan"]})   # pause; resume with the edited plan
    return {"plan": approved}

def dispatch(state: State):
    tasks = [t for t in state["plan"] if t["wave"] == state["wave"]]
    if not tasks:
        return "synthesize"
    return [Send("worker", {"task": t}) for t in tasks]   # one wave, in parallel

g = StateGraph(State)
g.add_node("plan", plan)
g.add_node("review_plan", review_plan)
g.add_node("worker", worker, retry_policy=RetryPolicy(max_attempts=3))
g.add_node("next_wave", next_wave)
g.add_node("synthesize", synthesize)
g.add_edge(START, "plan")
g.add_edge("plan", "review_plan")
g.add_conditional_edges("review_plan", dispatch, ["worker", "synthesize"])
g.add_edge("worker", "next_wave")                    # waits for the whole wave
g.add_conditional_edges("next_wave", dispatch, ["worker", "synthesize"])
```

Google says the model decides what runs in parallel. In the kit, the planner proposes wave numbers in the plan the user approves, and code runs them. That keeps the model's choice visible and the scheduling testable. Each worker runs a bounded search, read, find-the-gap loop, and the writer replaces any citation that points at an unknown source. With `SqliteSaver`, a crash mid-run resumes from the last saved step.

The full 134-line runnable kit, a planner prompt and plan format, an Interactions API snippet for plan, approve and poll, a build checklist, a rollout plan and three adapt-it recipes (vendor shortlists, a weekly market brief, a literature map) are in the free PDF.

**[Get the free Gemini Deep Research deep-dive →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. What does the async task manager do?**
It schedules sub-tasks, in parallel where possible and in order where needed. It keeps shared state between the planner and the task models. It handles failures without restarting the whole job, and it lets users leave while the job runs.

**2. Why combine a 1M-token context with RAG?**
Long context lets the writer see all findings together. RAG retrieves the relevant findings for follow-up questions cheaply. Each covers the other's weakness: completeness on one side, cost and focus on the other.

**3. How would you represent a plan so code can schedule it?**
As a list of sub-tasks with ids, one question each, and dependencies or wave numbers. Validate it: no cycles, a cap on tasks, every dependency exists. The same JSON is what the user edits and what the scheduler reads.

**4. Plan-and-execute or a single ReAct loop?**
Plan-first is reviewable, parallelisable and more predictable in cost, but weak when steps depend on surprises. A single loop adapts every step but is harder to review or parallelise. A hybrid plans the big parts and lets each task loop inside, which is what Gemini does.

The PDF has 22 questions with model answers across fundamentals, design, trade-offs, scaling and cost, evaluation, safety and behavioural rounds, plus a six-step whiteboard walkthrough for "Design a plan-first research agent".

## Key takeaways

- **Plan before you spend.** An editable plan is the cheapest human gate.
- **The plan is data.** Tasks and waves that code can check and schedule.
- **Make the run survivable.** Save state per step; retry one step, never the job.
- **Parallel inside, ordered between.** Independent tasks run together; dependent ones wait.
- **Remember for follow-ups.** Long context to write, RAG to answer later.
- **Jobs, not requests.** Background runs with ids, polling and notifications.

## FAQ

### Does Gemini Deep Research use multiple agents?

Google describes a task manager that dispatches "task models", but doesn't say whether they are separate agents. The deep-dive draws them as task models for that reason.

### Can developers use Gemini Deep Research?

Yes. Since December 2025 it is available as an agent in the Gemini Interactions API, run as a background job you poll by interaction id. The agent ids are previews and change, so check the current docs.

### Which framework does the starter kit use?

LangGraph, with `interrupt()` for the plan gate, `Send` for parallel workers, `RetryPolicy` for flaky steps and a SQLite checkpointer for resume.

### Is the deep-dive free?

Yes. It is free on the Wingman AI shop as part of the 30 Agentic Architectures pack, which has 30 PDFs.

## Sources

- [Google: Gemini Deep Research overview](https://gemini.google/overview/deep-research/)
- [Google: Deep Research agent in the Gemini API (11 December 2025)](https://blog.google/technology/developers/deep-research-agent-gemini-api/)
- [Gemini API docs: Deep Research agent](https://aistudio.google.com/docs/deep-research)
- [Gemini API changelog](https://aistudio.google.com/docs/changelog)
- [Google: Interactions API (December 2025)](https://blog.google/technology/developers/interactions-api)
- [Google: Interactions API generally available (2026)](https://blog.google/innovation-and-ai/technology/developers-tools/interactions-api-general-availability)
- [Google: Deep Research on Gemini 2.5 Pro (April 2025)](https://blog.google/products-and-platforms/products/gemini/deep-research-gemini-2-5-pro-experimental/)
- [LangGraph: Human-in-the-loop](https://langchain-ai.github.io/langgraph/concepts/human_in_the_loop/)
- [LangGraph: Persistence](https://langchain-ai.github.io/langgraph/concepts/persistence/)
- [LangGraph: Send API](https://langchain-ai.github.io/langgraph/concepts/low_level/#send)

## Conclusion

Gemini Deep Research has changed models three times while keeping the same shape: plan, approve, run durably, write, answer follow-ups. That shape is easy to copy. Make the plan a small piece of data a person can read in seconds, gate the expensive part behind it, save state after every step so failures cost one retry, and treat the model as a part you will swap.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

Read the overview of all 30 systems: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack)
