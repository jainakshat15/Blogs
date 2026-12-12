# How LinkedIn Hiring Assistant Works: Inside a Supervisor Agent, Experiential Memory and Messaging as Orchestrator

![LinkedIn Hiring Assistant architecture, deep dive 20 of 30](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/20-cover.jpg)

## Introduction

Hiring Assistant is LinkedIn's first production agent. It lives inside LinkedIn Recruiter and helps recruiters go from a hiring goal to a job description, search queries, a ranked shortlist and outreach drafts. The recruiter can start, stop, confirm or edit each step ([LinkedIn Engineering, October 2024](https://www.linkedin.com/blog/engineering/generative-ai/the-tech-behind-the-first-agent-from-linkedin-hiring-assistant)).

What makes it worth studying is the platform underneath. In September 2025 LinkedIn described how it extended its generative AI stack to run agents: agents as gRPC services, a skill registry, **its existing messaging system as the orchestrator**, and two kinds of memory ([LinkedIn Engineering, September 2025](https://www.linkedin.com/blog/engineering/generative-ai/the-linkedin-generative-ai-application-tech-stack-extending-to-build-ai-agents)). It is a clear example of a large company running long-lived, human-supervised agents on infrastructure it already had. It is also built on LangGraph, so if you know LangGraph, the patterns will look familiar.

Facts from LinkedIn's engineering posts are official. The supervisor and sub-agent split comes from conference talk summaries and is marked **reported**.

**[Get the free LinkedIn Hiring Assistant deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Hiring Assistant at a glance

| Question | Answer |
|---|---|
| **What** | A recruiter's agent inside LinkedIn Recruiter. It drafts the job description, turns requirements into searches, ranks candidates with reasons, learns from feedback and drafts outreach. |
| **Who** | Built by LinkedIn for recruiters and hiring teams. LinkedIn built a shared agent platform underneath it for other teams. |
| **When** | Introduced on 29 October 2024 with charter customers. LinkedIn's September 2025 post says it became globally available in English by the end of September 2025. |
| **Where** | In the Recruiter product on web and mobile. A client library pushes updates and syncs state across devices. |
| **Why** | Finding, reading and ranking hundreds of profiles takes days. The agent does the repetitive reading; the recruiter keeps every judgement call. |
| **How** | A supervisor plans the work and hands each step to a narrow sub-agent as a message (reported). Each result comes back to the recruiter to confirm, edit or stop. |
| **Which pattern** | Supervisor and sub-agents, plan then execute with replanning, conversation and experiential memory, and human checkpoints with trust defenses. |

LinkedIn's 2024 post names five workflow jobs: job description, search queries, ranking, refining from feedback, and pipeline. The platform has two memory types: conversation and experiential. LinkedIn has not published which models it uses, adoption counts or quality metrics, so this post has none.

## The problem it solves

Sourcing candidates is slow, repetitive and long-running. A single search can run over hours or days, across devices, with the recruiter dipping in and out. Most agent demos are a single synchronous call. Real hiring work is not.

The everyday version is a lead recruiter at an agency. You give them a hiring brief. They write a plan, hand each piece to a specialist, put every hand-off in a shared tray so nothing is lost, keep a notebook of your preferences, and come back to you before anything goes to a candidate.

- The lead recruiter planning the search is the **supervisor agent** (reported).
- Specialists doing one job each are the **intake, sourcing and evaluation sub-agents**.
- The shared tray of work orders is **messaging as the orchestrator**.
- The notebook of your tastes is **experiential memory**.
- The agency's phone book is the **skill registry**.
- "Can I send this to the candidate?" is the **recruiter checkpoints and trust defenses**.

The deep-dive's framing of the insight: for long, multi-step work, the hard part is not the model. It is keeping state across days: who asked, what was decided, what is waiting.

## The architecture

![LinkedIn Hiring Assistant architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/20-arch.jpg)

Messages reach the supervisor, which delegates to narrow sub-agents. Memory feeds it, skills and services sit beside it, and every proposal stops at the recruiter.

| # | Component | What it does |
|---|---|---|
| 1 | Recruiter | Sets the goal, edits, approves. |
| 2 | Client library | Push, streaming and cross-device sync. |
| 3 | Conversation memory | The chat so far, as recent turns plus summaries. |
| 4 | Experiential memory | What this recruiter prefers, learned over time. |
| 5 | Recruiter checkpoint | Start, stop, confirm or edit at each step. |
| 6 | Trust defenses | Block generated content that fails LinkedIn's standards. |
| 7 | Messaging orchestrator | FIFO threads, message history, retries. |
| 8 | Agent lifecycle service | Turns messages into gRPC calls to agents. |
| 9 | Supervisor agent | Plans and routes (reported). |
| 10 | Intake | Job description and qualifications. |
| 11 | Sourcing | Builds and runs search queries. |
| 12 | Evaluation | Ranks candidates with cited evidence. |
| 13 | Outreach | Drafts messages to candidates. |
| 14 | Traces and audit log | Every action, reviewable. |
| 15 | Skill registry | Who can do what, and how to call it. |
| 16 | LinkedIn services | Search, InMail and the Economic Graph. |

Three parts of the platform stand out:

- **Messaging as orchestrator.** LinkedIn split long-running tasks into a sequence of messages on its existing messaging system. That gives FIFO delivery, history lookup, parallel work as separate threads, and persistent retries through host outages. LinkedIn calls this "strong consistency with async delivery". A newer sync mode skips the queue for predictable latency in interactive moments.
- **Agents as services with a catalogue.** An agent is a standard gRPC service. Developers add platform proto3 options for metadata, and a build plugin registers it in a central skill registry. Skills can be RPCs, queries, prompts or other agents. LinkedIn says it is moving step by step towards MCP for tools and A2A for agent-to-agent work.
- **Siloed memory.** Conversation and experiential memory are kept in separate stores, with access through authenticated, policy-driven interfaces. If a recruiter favours leadership skills, the agent asks why and applies it to future sourcing.

For observability, LinkedIn uses LangSmith to trace runs before production and OpenTelemetry for privacy-safe spans in production. Persisted traces feed offline evals, regression tests and prompt tuning.

## A task, step by step

![LinkedIn Hiring Assistant walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/20-walk.jpg)

A recruiter types: "Find senior backend engineers in Toronto for our payments team." This is an illustrative trace built from LinkedIn's posts and talk summaries (our interpretation), not a captured log.

1. The goal arrives through the client library as a message on a new thread.
2. The supervisor reads the chat so far and this recruiter's memory, for example "prefers people who have led a team".
3. It plans: intake, sourcing, evaluation, outreach. The plan is data the app can show.
4. Each step becomes a message. FIFO order, history and retries come from messaging.
5. The lifecycle service turns the message into a gRPC call to the intake agent.
6. Intake drafts the job description and must-haves. The recruiter edits "7+ years" to "5+" and confirms.
7. With qualifications locked, the supervisor starts sourcing.
8. Sourcing finds the search skill in the registry, writes Recruiter queries and runs them.
9. Matching profiles (140 in this illustration) go to evaluation.
10. Each qualification is checked against profile evidence, with a citation per match.
11. The recruiter sees a ranked shortlist with reasons and can open the evidence.
12. The recruiter adds: "Prefer fintech experience." The agent asks why, then stores the preference for future searches.
13. With a new preference, the supervisor re-ranks before moving on.
14. Outreach drafts arrive for approval. Long steps notify the recruiter when they're done.

Every arrow into the recruiter is a checkpoint. The agent does the reading and drafting; the person makes each decision that affects a candidate.

## Key design decisions and trade-offs

- **Supervisor plus narrow sub-agents (reported) instead of one agent with every tool.** Each stage gets its own prompt and its own eval. The cost: errors compound across stages, and hand-offs add latency. A talk summary gives the arithmetic: two stages that are each 90% accurate give about 81% together ([InfoQ, reported](https://www.infoq.com/presentations/LinkedIn-agent-hiring-assistant/)).
- **Plan, execute, replan.** Engineers describe a plan that can be "replanned, re-executed" as work comes back (reported). Our interpretation is that a visible plan suits a workflow whose steps are known but whose details are not. It needs a replan path when the recruiter changes course.
- **The existing messaging system as orchestrator, instead of a new workflow engine.** Ordering, history, retries and device sync were already solved. The cost is that async flows are harder to debug than one call stack.
- **gRPC services and a skill registry, instead of in-process function tools.** Agents reuse service auth, deploys and discovery. The interface is proprietary, which is why LinkedIn is adopting MCP and A2A.
- **Async by default, sync when interactive.** Long tasks survive restarts and chat stays responsive. There are now two delivery modes with different consistency to reason about.
- **Siloed memory stores behind policy.** Privacy and least privilege by design, at the cost of more plumbing for every cross-store read.
- **A person confirms each step.** Hiring decisions affect people's careers and are regulated in many places. The cost is slower runs and recruiter time.
- **LangGraph and LangChain, adapted.** LinkedIn plugged its messaging and memory in as custom providers. One speaker's advice was "always try to buy, don't try to build" (reported).

Our one-line summary: reuse the boring infrastructure, and keep people at the decisions.

## When not to use this pattern, and failure modes

### When not to use it

A supervisor with sub-agents is heavy machinery. Reach for it only when the work is long, staged and owned by a person. It is a poor fit for:

- Quick Q&A that finishes in one turn, such as an HR policy question. One agent with search is enough.
- Tasks with no natural stage boundaries.
- Stages you can't evaluate on their own. Splitting them only hides where errors come from.
- Long, staged work where nobody approves each row, like nightly data enrichment. An async pipeline with sample audits fits better.
- Teams without tracing, because async bugs will hide.

### Failure modes

Mitigations not in LinkedIn's posts are our interpretation.

| Failure | What it looks like | What the design does | What to add |
|---|---|---|---|
| Biased ranking | Shortlists skew by school, gender or age signals. | Responsible AI principles; a person reviews every list. | Fairness checks; strip protected attributes from prompts. |
| Unapproved contact | A draft reaches a candidate without sign-off. | Recruiters confirm actions; trust defenses. | Send only from an outbox that checks an approval record in code. |
| Memory leak across users | One recruiter's notes shape another's results. | Siloed, policy-gated stores. | Namespace every memory key by user and tenant. |
| Compounding errors | A small intake mistake ruins the shortlist. | Each sub-agent evaluated alone (reported). | A checkpoint after the earliest stage. |
| Made-up matches | "Led a team of 12" appears nowhere in the profile. | Evaluation cites evidence per qualification (reported). | Reject uncited claims in code. |
| Duplicate sends | A retry sends the same InMail twice. | Persistent retries and FIFO order. | An idempotency key per candidate and step. |
| Wrong preference learned | One offhand remark filters out good people. | The agent asks why before applying it. | Show learned preferences; let recruiters delete them. |

Rule of thumb from the deep-dive: if a step touches a real person, a human approves it and code enforces that the approval exists.

## Build a mini version yourself

Here is the core of the pattern in LangGraph, condensed from the kit. Sub-agents never commit their own output: they `propose()` it, and a `review()` node pauses the graph with `interrupt()` until the recruiter approves, edits, stops or adds a note that goes into experiential memory.

```python
import json, uuid
from langgraph.graph import END
from langgraph.runtime import Runtime
from langgraph.types import Command, interrupt

RECRUITER = "recruiter-42"           # memory is scoped per recruiter

def prefs(runtime: Runtime) -> str:  # experiential memory
    items = runtime.store.search((RECRUITER, "prefs"), limit=10)
    return "; ".join(i.value["note"] for i in items) or "none yet"

def propose(field: str, value, note: str) -> Command:
    """Sub-agents hand their output to review; they never commit it."""
    return Command(goto="review", update={"pending": {"field": field, "value": value},
                                          "log": [note]})

def intake(state, runtime: Runtime) -> Command:
    raw = llm("List 3-5 must-have skills as a JSON list. "
              f"Recruiter preferences: {prefs(runtime)}", state["goal"])
    return propose("qualifications", json.loads(raw), "intake drafted")

def review(state, runtime: Runtime) -> Command:
    field, value = state["pending"]["field"], state["pending"]["value"]
    answer = interrupt({"review": field, "proposal": value})   # graph pauses here
    if answer.get("action") == "stop":
        return Command(goto=END)
    if note := answer.get("note"):                              # learn for next time
        runtime.store.put((RECRUITER, "prefs"), uuid.uuid4().hex, {"note": note})
    if field == "drafts" and answer.get("action") != "approve":
        value = []                                              # nothing sends unasked
    value = answer.get("edit", value)                           # the recruiter can edit
    return Command(goto="supervisor", update={field: value, "step": state["step"] + 1})
```

The full kit in the free PDF is a ~140-line runnable file (`20_linkedin_hiring_pattern.py`, tested on `langgraph` 1.3). It adds a supervisor that plans once and has code filter the plan to known steps, sourcing through a small skill registry, an evaluation agent that ranks with reasons, an outreach agent that drafts messages only for high scores, an append-only audit log, and a checkpointer with a `thread_id` that plays the role of the durable message thread, so a run can pause for days and resume. The PDF also has templates, a checklist, and three adapt-it recipes: sales prospecting, vendor shortlisting and internal mobility.

**[Get the free LinkedIn Hiring Assistant deep-dive →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. What is "experiential memory", and how is it different from chat history?**
Chat history is what was said in this conversation. Experiential memory is what the agent learned about this user over time, such as preferences. LinkedIn's example is learning why a recruiter favours leadership skills and applying it to later searches.

**2. Why would LinkedIn use its messaging system as the orchestrator?**
It already gives FIFO order, message history, retries and cross-device delivery. Long tasks become a thread of messages that survives restarts and outages. Reusing proven infrastructure beats writing a new workflow engine.

**3. Two stages are each 90% accurate. What does that mean, and what do you do?**
Together they are about 81%, because errors compound across stages. Evaluate each stage alone to find the weak one. Add a cheap checkpoint after the earliest stage so errors don't spread.

**4. Proprietary agent registry or open protocols like MCP and A2A?**
A private registry reuses your auth and deploys and moves fast at first. Open protocols let you use outside tools and agents without custom glue. LinkedIn started private and is adopting MCP and A2A step by step.

**5. How do you run thousands of long tasks that each pause for human input?**
Persist state at every step, with a checkpointer or a message thread, so no worker is held while waiting. Resume on the human's answer by thread id and notify them when work is ready. Use timeouts, retries and idempotent steps so restarts are safe.

The PDF has 22 questions with model answers in six groups, plus a whiteboard walkthrough for "Design a recruiting assistant like LinkedIn's Hiring Assistant".

## Key takeaways

- Hiring Assistant splits recruiting into **narrow stages under a supervisor** (reported), with the recruiter approving each one.
- LinkedIn **reused its messaging system** as the orchestrator, getting ordering, history, retries and device sync for free.
- Agents are **gRPC services in a skill registry**, with a move towards MCP and A2A.
- **Experiential memory** stores what each recruiter prefers, in siloed stores behind policy checks.
- **Errors compound across stages**, so evaluate each sub-agent on its own as well as end to end.

## FAQ

### Is Hiring Assistant built on LangGraph?

LinkedIn's September 2025 post says its agent platform uses LangGraph and LangChain, adapted with custom providers for messaging and memory.

### Does LinkedIn confirm the supervisor and sub-agent design?

The supervisor routing to intake and sourcing sub-agents comes from conference talk summaries, so the deep-dive marks it as reported. LinkedIn's own posts describe the workflow, memory, messaging, registry and human controls.

### Which models does Hiring Assistant use?

LinkedIn hasn't published which models it uses, and it hasn't published adoption or quality metrics.

### Can the agent contact candidates on its own?

In LinkedIn's description, recruiters can start, stop, confirm or edit actions at each step, and trust defenses block generated content that fails LinkedIn's standards. Agent actions are audited like a human user's.

### Is the deep-dive free?

Yes. It's free on the Wingman AI shop as part of the 30-PDF 30 Agentic Architectures pack.

## Sources

- [LinkedIn Engineering: The tech behind the first agent from LinkedIn, Hiring Assistant (29 October 2024)](https://www.linkedin.com/blog/engineering/generative-ai/the-tech-behind-the-first-agent-from-linkedin-hiring-assistant)
- [LinkedIn Engineering: The LinkedIn generative AI application tech stack, extending to build AI agents (10 September 2025)](https://www.linkedin.com/blog/engineering/generative-ai/the-linkedin-generative-ai-application-tech-stack-extending-to-build-ai-agents)
- [LangGraph docs: Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
- [LangGraph docs: Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [InfoQ: LinkedIn extends its generative AI platform to agents (September 2025)](https://www.infoq.com/news/2025/09/linkedin-multi-agent/) (reported)
- [InfoQ: QCon talk on Hiring Assistant](https://www.infoq.com/presentations/LinkedIn-agent-hiring-assistant/) (reported)
- [ZenML LLMOps database: talk summary](https://zenml.io/llmops-database/building-linkedin-s-first-production-agent-hiring-assistant-platform-and-architecture) (reported)

## Conclusion

LinkedIn's Hiring Assistant shows what changes when an agent's work runs for days instead of seconds. The interesting choices are mostly not about the model. LinkedIn reused its messaging system for durable state, made agents ordinary services in a registry, kept memory scoped per user, and put the recruiter at every decision that touches a candidate. If your agent's work is long and staged, start by asking what in your stack already delivers reliably, and where a person needs to sign off.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

Read the overview of the full pack: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack)
