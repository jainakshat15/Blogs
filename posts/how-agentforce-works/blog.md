# How Agentforce Works: Inside Salesforce's Hybrid Reasoning and the Atlas State Machine

![How Agentforce works: Salesforce's hybrid reasoning and the Atlas state machine](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/15-cover.jpg)

## Introduction

Agentforce is Salesforce's platform for service and sales agents that work on CRM data. Agents answer customers, update cases, create returns and book meetings using a company's own Salesforce records, Flows and code. Its Atlas Reasoning Engine is the runtime that decides what the agent does next.

The interesting part for developers is how that runtime changed. Atlas started as an LLM reason-act loop. With Agent Script and what Salesforce calls **hybrid reasoning**, agents are now written in a small language, compiled into a graph, and run as a **state machine**. Code runs by default, and the LLM is called only at steps that need judgment. If you've built a LangGraph `StateGraph` or wrapped OpenAI Agents SDK tools in guardrails, this is a large vendor's version of "AI for interpretation, code for commitments".

**[Get the free Agentforce deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Agentforce at a glance

| Question | Short answer |
|---|---|
| **What** | Service and sales agents that act on CRM data: answering customers, updating cases, creating returns, booking meetings. |
| **Who** | Built by Salesforce. Admins and developers at Salesforce customers build the agents. Customers, employees and CRM events trigger them. |
| **When** | Generally available on 29 October 2024. Agent Script and hybrid reasoning announced in October 2025; the new Agentforce has been GA since February 2026. |
| **Where** | Inside the Salesforce platform, where the CRM data lives: service chat, sales tools, Slack. Actions are the platform's own Flows, Apex and APIs. |
| **Why** | Enterprise actions need to be predictable. A pure LLM loop varies run to run; refunds and record updates must follow the rules every time. |
| **How** | Agent Script compiles to an Agent Graph. Atlas walks it each turn: code nodes run as code, prompt nodes call the LLM, and actions open only when code sets the gate. |
| **Which pattern** | A deterministic plus LLM hybrid at the core, a reason-act loop inside prompt nodes, and guarded tool calls via the Trust Layer and gated actions. |

A few facts from Salesforce's [Architects guide](https://architect.salesforce.com/docs/architect/fundamentals/guide/hybrid-reasoning-agentforce-builder-agent-script): each subagent has **three lifecycle blocks** (before, during and after reasoning), there are **two execution paths** (Path A runs code only, Path B calls the LLM), and the new hybrid-reasoning Agentforce has been GA since **February 2026**. At GA in 2024, Service Agent started at **$2 per conversation** ([Salesforce](https://www.salesforce.com/news/press-releases/2024/10/24/agentforce-general-availability-announcement/)). Salesforce has also published accuracy claims against "other solutions"; we leave those out because they rank vendors.

## The problem it solves

An agent that writes to a system of record has to be predictable. A customer can phrase "I want to send these back" a hundred ways, and the LLM is good at that part. But whether the customer is signed in, whether the order is inside the return window, and which order the refund goes to are rules, not judgment calls. If they live in a prompt, a pushy message can bend them.

The deep-dive's analogy is **a railway with one signaller**. A railway runs on fixed track and a timetable. Trains stop at the same stations every time. Only at the junction does a person decide which way to go, and a signal stays red until the system turns it green.

The mapping to Agentforce:

- The track plan, drawn once and laid down, is **Agent Script compiled into an Agent Graph**.
- Fixed stations where every train stops are **logic nodes** (Path A), which run as code with no LLM call.
- The signaller at a junction is a **prompt node** (Path B), where the LLM interprets the user.
- A red signal the driver can't wish green is a **gated action**, hidden from the LLM until code sets the variable.
- The timetable and train log are **session variables**: typed state that survives every turn.
- Calling the control room is the **"transfer to human" action**, gated like any other.

Salesforce's own rule sums it up: if you can express a decision as code, write it as logic.

## The architecture

![Agentforce architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/15-arch.jpg)

One path runs every turn: trust check, `before_reasoning`, classifier, Atlas, prompt node, gated action. Code owns the flow, and the LLM is called only at prompt nodes. The layout is our interpretation of the Architects guide.

| # | Component | What it does |
|---|---|---|
| 1 | Trigger | A customer message or a CRM event, such as a case status change. |
| 2 | Einstein Trust Layer | Masks PII, detects toxicity, defends against prompt injection, and keeps zero data-retention contracts with model providers, plus audit logs. |
| 3 | `before_reasoning` | Code that runs on every parse "before the LLM sees anything": auth, load context, set gates. |
| 4 | Subagent classifier | Picks the subagent for the user's intent. |
| 5 | Atlas state machine | Walks the Agent Graph each turn from the session state. |
| 6 | Session variables | Typed state with known defaults. |
| 7 | Logic nodes | Run as code with no LLM call (Path A). |
| 8 | Prompt nodes | Call the LLM, which reasons in a ReAct loop (Path B). |
| 9 | Gated actions | Flows, Apex, REST calls, prompt templates or MuleSoft APIs, offered only when their condition is true. |
| 10 | Data 360 | Semantic search over structured and unstructured data (formerly Data Cloud), used to ground prompt nodes. |
| 11 | `after_reasoning` | "The guardrail layer": checks and deterministic transitions to the next subagent. |
| 12 | Response | Returned through the Trust Layer. |
| 13 | Human agent | Reached by a transfer action. |
| 14 | Agent Script | The language builders write, in Agentforce Builder's Canvas or Script view. |
| 15 | Agent Graph | The compiled plan, "a serialized execution plan". |
| 16 | Testing Center | Preview and Simulate with emulated actions, plus reasoning traces. |

Three ideas carry the design.

**One file, two kinds of instruction.** Agent Script mixes logic instructions, which are conditions and action sequences that run as code, with prompt instructions, which are natural language the LLM interprets at runtime. Salesforce's guidance is that "the default position should be deterministic".

**Compile, then walk a state machine.** A compiler turns the script into the Agent Graph. Atlas is a state machine executor: nodes without prompt instructions run as code, and nodes with them call the LLM. The same state gives the same path, which makes the agent testable and auditable.

**A closed gate hides the tool.** Each action can carry an `available when` condition. When it's false, the action is "removed from the tool list presented to the LLM entirely". Parameters come from session variables, not from the LLM. In Salesforce's words, "the LLM can't call an action it can't access".

## A task, step by step

![Agentforce walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/15-walk.jpg)

A signed-in customer types: *"I'd like to return order A100."* This is an illustrative trace built from the documented lifecycle, not a captured log.

**before_reasoning**

1. The message passes the Trust Layer: PII masked, toxicity and injection checks.
2. Atlas starts a new parse of the current subagent graph.
3. The `before_reasoning` block runs as code, as it does every turn.
4. Code checks the session and loads CRM context, setting `verified=true`. The LLM can't set this variable.
5. Every variable now has a known value, and gates start closed.

**reasoning**

6. The LLM picks the subagent for the intent: returns.
7. A prompt node asks the LLM to pull the order ID from the message: "A100".
8. Code checks that A100 belongs to this customer and was delivered 9 days ago.
9. That's inside a 30-day window, so code sets `eligible=true` and opens the gate.
10. `create_return` is now offered to the LLM, because its `available when` condition is true.
11. The LLM decides to call it, supplying no arguments.
12. The order ID and customer ID are bound from session variables, and the Flow runs.
13. A `has_run` flag closes the gate, so the action can't fire twice.

**after_reasoning**

14. `after_reasoning` checks the result and picks the transition: stay.
15. The reply goes out through the Trust Layer: "Your return for A100 is created. $89 will be refunded." It's logged with a trace.

The LLM made two judgment calls: which subagent, and which order. Code made every decision that touched money: who you are, whether you qualify, and what the action receives.

## Key design decisions and trade-offs

- **A compiled graph run as a state machine vs. a free reason-act loop.** The same state takes the same path, so it's testable and auditable. The cost is less improvisation; new cases need graph changes.
- **Deterministic unless judgment is needed.** Salesforce's stated default. The cost is that builders must spot every rule and code it.
- **Agent Script DSL vs. prompts plus a visual flow tool.** Code and prompt lines sit in one readable file, but it's a new language to learn and review.
- **Hide actions until code opens them vs. showing all tools and instructing the LLM.** A hidden tool can't be misused. Salesforce warns that if the LLM sets the gate variable, you've brought back the variability the gate was meant to remove. Gates also don't close themselves after use; the guide says to add a `has_run` flag.
- **Parameters bound from session variables vs. LLM-filled arguments.** No invented order IDs or amounts, but code must collect and validate every value first.
- **Subagents picked by a classifier vs. one agent with every instruction.** Each subagent stays small and focused. Misroutes are the cost, so classification is part of the eval framework.
- **A shared Trust Layer for every call.** The same masking and retention rules everywhere, at the cost of an extra hop, and masking can hide detail the LLM needed.
- **Transfer is an ordinary action.** It's gated, logged and testable like everything else. In our reading, that makes hand-off a design choice rather than a failure.

The pattern behind all eight, in our reading: the LLM interprets; code decides.

## When not to use this pattern, and failure modes

### When not to use it

The hybrid graph pays off when actions change records and most rules can be written down. It's a poor fit for:

- **Open research or writing** with no fixed steps.
- **Coding agents** that must explore freely.
- **Rules nobody can write down yet.**
- **Tiny bots** where a form is enough. An address change with fixed fields is better as a form with validation.
- **Answer-only bots.** An HR policy FAQ that changes no records is fine as a plain tool loop with retrieval.

A telco handling upgrades, downgrades and cancellations is the opposite case: clear rules, money involved, and many ways to ask.

### Failure modes

Several of these come straight from the pitfalls Salesforce documents in its Architects guide.

- **The LLM opens a gate.** The model sets `eligible=true` after a pushy message. Set gate variables only in code, and make them read-only to the LLM in your schema.
- **Invented arguments.** The agent refunds an order ID the user made up. Bind parameters from session variables and validate IDs against the CRM first.
- **Transition loop.** Two subagents hand the user back and forth. A transition in `before_reasoning` fires on every parse; put transitions in `after_reasoning` and cap hops per turn.
- **Action fires twice.** Gates don't close themselves. Add a `has_run` flag and idempotency keys on every write.
- **Skipped checks.** If an output is marked displayable, the loop exits early and `after_reasoning` doesn't run. Move must-run checks before the displayable step.
- **Too rigid.** Users hit dead ends the graph never planned for. Prompt nodes and transfer-to-human cover gaps; review transfer reasons weekly.

The deep-dive's rule of thumb: a gate the LLM can open is not a gate.

## Build a mini version yourself

Here is the core of the pattern on LangGraph, condensed from the deep-dive's kit. Typed state holds the gates, tools take no LLM-supplied arguments, and a closed gate means the tool isn't offered at all.

```python
class Session(TypedDict, total=False):
    customer_id: str     # set by the channel after login, never by the LLM
    verified: bool       # GATE: set in code only
    order_id: str        # proposed by the LLM, accepted only if code finds it
    eligible: bool       # GATE: computed in code from CRM data
    return_done: bool    # closes the gate once the action has run
    reply: str

def before_reasoning(s: Session) -> Session:          # code, every turn, before the LLM
    cust = CRM.get(s.get("customer_id", ""), {})
    return {"verified": bool(cust.get("verified")), "reply": ""}

AVAILABLE_WHEN = {"transfer_to_human": lambda s: True,
    "create_return": lambda s: s.get("eligible", False) and not s.get("return_done")}

def returns(s: Session) -> Session:
    upd: Session = {}
    if not s.get("order_id"):                         # LLM extracts, code validates
        ref = llm().with_structured_output(OrderRef).invoke(extract_prompt(s))
        orders = CRM[s["customer_id"]]["orders"]
        if ref.order_id and ref.order_id.upper() in orders:
            oid = ref.order_id.upper()
            upd = {"order_id": oid, "eligible": orders[oid]["days"] <= RETURN_DAYS}
    state = {**s, **upd}
    tools = [t for t in (create_return, transfer_to_human)
             if AVAILABLE_WHEN[t.name](state)]        # closed gate = tool not offered
    ai = llm().bind_tools(tools).invoke(returns_prompt(state, s))
    for call in ai.tool_calls:
        return {**upd, **run_action(call["name"], state)}   # args bound from state
    return {**upd, "reply": ai.content}
```

In the full kit, a classifier routes to subagents (with an unverified user short-circuited in code before any LLM call), an `order_status` subagent runs with no LLM at all (Path A), and `after_reasoning` catches any reply that claims a refund that didn't happen. An `InMemorySaver` checkpointer keeps session variables between turns.

The free PDF includes the full 140-line runnable kit (tested on LangGraph 1.3), an Agent Script subagent template, a gate register, a table for sorting SOP lines into logic or prompt, a build checklist, a rollout ladder and three adapt-it recipes: an expense approval agent, a lead qualification agent and IT access requests.

**[Get the free Agentforce deep-dive →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. What is "hybrid reasoning" in an agent platform?**
Code runs the flow by default, and the LLM is called only at steps that need judgment. In Agentforce, logic instructions run as code and prompt instructions go to the LLM. The result is predictable actions with a flexible conversation.

**2. Explain before_reasoning, reasoning and after_reasoning.**
`before_reasoning` is code that runs on every parse before the LLM: auth, load data, set gates. `reasoning` runs logic lines, then prompt lines call the LLM. `after_reasoning` is the guardrail layer, with checks and deterministic transitions.

**3. How would you design the action gate?**
Each action has a condition over session variables, and if it's false the action isn't offered to the LLM. Gate variables are set only by code, and parameters are bound from validated state. Close gates after use and put idempotency keys on writes.

**4. When is a graph too rigid, and what do you do?**
When users hit paths nobody designed, transfers and dead ends rise. Add a prompt node for open-ended steps, with a transfer action as a fallback. Track transfer reasons and turn the common ones into new subagents.

**5. An action ran twice for one request. Why, and how do you fix it?**
Gates don't close themselves after the action runs. Set a `has_run` flag in code to close the gate. Add idempotency keys on the write itself.

The PDF has 22 questions with model answers across fundamentals, design, trade-offs, scaling, safety and behavioural rounds, plus a six-step whiteboard walkthrough for "Design an agent platform for enterprise CRM actions".

## Key takeaways

- **Deterministic by default.** If a decision can be code, write it as code.
- **The LLM interprets.** Use it for messy language: intent, IDs, tone.
- **Code decides.** Who you are, what you qualify for, and what runs.
- **Hide closed actions.** A tool the LLM can't see is a tool it can't misuse.
- **Bind the arguments.** Parameters come from validated state, never from the model.
- **Before, reason, after.** Fixed places for setup, judgment and checks.

## FAQ

### Is the deep-dive free?

Yes. The Agentforce deep-dive is on the Wingman AI shop as part of the free 30-PDF pack, 30 Agentic Architectures: The Deep-Dive Pack.

### What is the Atlas Reasoning Engine?

Atlas is the runtime inside Agentforce. At GA in 2024 Salesforce described it as "the brain inside Agentforce", running a reason-act loop. With hybrid reasoning, the Architects guide describes Atlas as a state machine executor that walks a compiled Agent Graph each turn.

### What is Agent Script?

Agent Script is Salesforce's declarative, human-readable language for agent behaviour. It mixes logic instructions that run as code with prompt instructions the LLM interprets. Builders write it in Agentforce Builder's Canvas or Script view, and it compiles into an Agent Graph.

### What happened to "topics" in Agentforce?

With the hybrid-reasoning release that went GA in February 2026, "topics" were renamed "subagents". Each subagent has `before_reasoning`, `reasoning` and `after_reasoning` blocks.

### Can I build the same pattern outside Salesforce?

Yes. The kit maps it onto LangGraph: a `StateGraph` with typed state, nodes for before, classify, subagents and after, a tool list filtered by gate conditions before `bind_tools()`, and a checkpointer for session state. The pattern isn't tied to any one platform.

## Sources

- [Salesforce Architects: Hybrid reasoning with Agentforce Builder and Agent Script](https://architect.salesforce.com/docs/architect/fundamentals/guide/hybrid-reasoning-agentforce-builder-agent-script)
- [Salesforce: The Atlas Reasoning Engine](https://www.salesforce.com/agentforce/what-is-a-reasoning-engine/atlas/)
- [Trailhead: Discover the Atlas Reasoning Engine](https://trailhead.salesforce.com/content/learn/modules/reasoning-in-artificial-intelligence/discover-the-atlas-reasoning-engine)
- [Trailhead: Agent Script Basics](https://trailhead.salesforce.com/content/learn/modules/agent-script-basics)
- [Salesforce press: Agentforce general availability (29 Oct 2024)](https://www.salesforce.com/news/press-releases/2024/10/24/agentforce-general-availability-announcement/)
- [Salesforce press: Agentforce 360 (13 Oct 2025)](https://www.salesforce.com/ca/news/press-releases/2025/10/13/agentic-enterprise-announcement/)
- [LangGraph docs: Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)
- Reported: [TechRadar on the Dreamforce reveal (Sep 2024)](https://techradar.com/pro/salesforce-unveils-its-agentforce-future-of-ai-to-the-world)

## Conclusion

Agentforce is a useful case study because of its direction of travel. Salesforce started with a flexible LLM loop and spent two years adding deterministic control around it: a language that separates code from prompts, a compiled graph, a state-machine runtime, gates the LLM can't open and arguments it can't invent. The LLM still handles the messy parts of a conversation, but it no longer decides what runs.

If your agent writes to systems of record, start where Salesforce ended up. Take one SOP your team follows, sort each line into logic or prompt, write down who sets each gate variable, and test with mocked actions on real transcripts before any write goes live.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

Read the overview of the whole pack: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack)
