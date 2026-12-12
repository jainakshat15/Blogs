# How Glean Works: Inside the Permission-Aware Enterprise Agent Architecture

![How Glean works: the permission-aware enterprise agent architecture](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/12-cover.jpg)

## Introduction

Glean is an assistant and agent platform for work. Employees ask it questions over company data ("what are payments' Q3 OKRs?") and run agents that act across the apps a company uses, for example by filing a Jira ticket or drafting an email.

Its design starts from a hard rule: **the agent may only see what the asking person can open**. Everything else, including a router, a planner, sub-agents and a company knowledge graph, sits on top of that rule. If you have ever been asked to build "an agent over all our docs" with the OpenAI Agents SDK, LangGraph or a set of MCP servers, Glean is a useful reference, because the hard part it solved first is access control, not reasoning.

**[Get the free Glean deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Glean at a glance

| Question | Short answer |
|---|---|
| **What** | An assistant and agents for work. It answers questions over company data and runs agents that take actions in company apps. |
| **Who** | Built by Glean. Employees use the Assistant, teams build agents in a natural-language builder, and developers can call agents by API. |
| **When** | Glean Agents launched in February 2025, reached general availability in May 2025, and Agentic Engine 2 shipped in September 2025. |
| **Where** | Inside each company's own environment. Indexes and graphs are built per customer, in single-tenant environments. Users reach it in a web app, chat tools and the browser. |
| **Why** | Work knowledge is scattered across Slack, Drive, Jira and email, and every file has different access rules. A chatbot can't search all of it, and mustn't show you what you can't open. |
| **How** | Easy questions go to fast search. Hard ones get a reflect step, a plan and sub-agents that chain tools. Every search runs through the asking user's permissions. |
| **Which pattern** | Permission-aware retrieval as the base, plan-and-execute with sub-agents for multi-step work, and LLM judges for evals. A router in front keeps most queries cheap. |

Glean reports a few numbers in its [agentic reasoning post](https://www.glean.com/blog/agentic-reasoning-future-ai): **100+ connectors** that bring in content, activity, identity and permissions; an LLM judge that agreed with humans **74%** of the time, where humans agreed with each other **79%**; and a **24%** gain in relevance of responses and actions from agentic reasoning in early research. After Agentic Engine 2 shipped, Glean says Assistant queries rose **21%** ([Glean](https://glean.com/blog/live-fall-25-main)). These are Glean's own figures, mostly from internal tests without a published method.

## The problem it solves

The answer to a work question usually lives in several places at once: a Slack thread, a Drive doc, a Jira ticket, an email. Each of those apps has its own sharing rules. An assistant that can search all of it is useful. An assistant that can search all of it and ignores those rules is a data leak.

The deep-dive uses an everyday analogy: **a well-connected chief of staff**. They know where every document lives and who owns what. They carry only the keys you are allowed to have. Simple questions get an answer on the spot. Bigger requests get a plan, some help from others, and your OK before anything is sent.

The mapping to Glean:

- Knowing every cabinet and folder is the **connectors and hybrid index** (100+ apps in one company index).
- Carrying only your keys is the **permission filter**: access lists mirrored from each app and enforced before the model reads anything.
- Knowing who owns what is the **Enterprise Graph** of people, teams, projects and content.
- Answering easy things at once is the **router sending lookups to fast search**.
- Planning bigger requests is the **reflect step and planner**.
- Delegating to specialists is the **sub-agents and tools**.
- Remembering how you like things is the **personal graph and memory**.

The insight: the smartest assistant is useless, or dangerous, if it holds the wrong keys. Glean starts with permissions at retrieval time and only then adds reasoning.

## The architecture

![Glean architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/12-arch.jpg)

A router sends easy queries to fast search and hard ones through reflect, plan and execute. Both paths read through the same permission filter. The bottom of the diagram is built per customer from its apps. The components come from Glean's posts; the arrows and their order are our interpretation.

| # | Component | What it does |
|---|---|---|
| 1 | You | You're signed in, and your groups travel with every request. |
| 2 | Router | Heuristics decide between fast search and the agentic path. |
| 3 | Fast search | Returns a cited answer with no agent loop. |
| 4 | Reflect | Checks confidence and whether tools would help. |
| 5 | Planner | Rewrites the request into a multi-step plan, shaped by memory of past interactions. |
| 6 | Sub-agents | Carry out each step by choosing and chaining tools. |
| 7 | Tools and actions | Search, reasoning, data analysis, employee and expert search, email, calendar, MCP servers and 100+ native actions. |
| 8 | Answer or action | A cited reply, or an action such as a Jira ticket. |
| 9 | Personal graph | Each user's work habits, writing style and memory. |
| 10 | Model layer | Swappable LLMs, with zero data retention by providers. |
| 11 | Permission filter | Source access lists, applied to every search. |
| 12 | Hybrid index | Combines "a self-learning language model, a lexical search algorithm, and a knowledge graph", with a custom model per company. |
| 13 | Enterprise Graph | People, teams, projects, products and content, linked. Glean says it is built "entirely using machine learning". |
| 14 | Connectors | Sync content, activity, identity and permissions from each app. |
| 15 | Your apps | Slack, Drive, Jira, Salesforce and the rest. |

Three things make this design distinctive.

**Copy the data, and copy the locks.** Glean crawls and indexes each app instead of asking each one live at query time (federated search). Permissions are mirrored from the source, and Glean says users "will only see information that they're authorized to access". That filter runs before the LLM sees anything.

**A search model per company.** Every company has its own words: code names, team acronyms, product nicknames. Glean builds a custom model per enterprise and says search quality "typically improves by 20%" over a company's first six months as it learns from usage.

**Tool-based agents.** Glean compared three agent types: computer-use agents (clicks and keystrokes), tool-based agents and rigid orchestrators. It chose tool-based agents as broad enough for most work and simple enough to trust.

## A task, step by step

![Glean walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/12-walk.jpg)

An engineer types: *"Checkout errors spiked last night. Who owns checkout, what does the runbook say? File a ticket for them."* This is an illustrative trace built from Glean's described steps, not a captured log.

1. The request arrives with your identity and groups, taken from login, not from the chat.
2. The router sees three asks ending in an action, so it sends the request to the agentic path.
3. Reflect agrees: one search won't answer it, and tools will help.
4. The planner writes a three-step plan: find the owner, find the runbook, draft the ticket. Memory says you like bullet answers.
5. A sub-agent takes "who owns checkout?" and picks the expert search tool.
6. The lookup carries your groups into the search itself, not after it.
7. The graph answers: Priya, payments team. An HR doc that mentions checkout is never even scored, because you can't open it.
8. The owner and team return to the sub-agent.
9. The next step searches for the checkout runbook, through the same filter and index.
10. The runbook comes back: "If checkout errors spike, page payments on-call, then roll back."
11. A short summary with document links returns to the planner.
12. You see the answer in bullets with sources, and a draft ticket waiting for approval.
13. You approve, and the ticket is filed in Jira as you, through your own authorisation.
14. A durable learning is saved: you handle checkout incidents and like bullets.

The key detail: identity never comes from the conversation. Your groups ride along with every search, so the agent can't be talked into reading a file you couldn't open yourself. Steps 12 and 13 (a draft, then your approval, then the action run as you) are our interpretation; Glean's posts describe native actions but don't document how approvals work inside them.

## Key design decisions and trade-offs

- **Crawl and index every app vs. federated search.** One fast index allows shared ranking and graph signals. The cost is a large connector fleet and storage per customer.
- **Mirror access lists and filter inside retrieval vs. filtering the answer afterwards.** The model never sees what the user can't open. The cost is that access sync must be fast and correct, always. A stale permission copy is a real security bug.
- **A router vs. running the agent on every query.** Most questions are lookups, and the agent path costs more tokens and seconds. The cost is misroutes, which need monitoring.
- **One reflection check vs. an open self-reflection loop.** In its November 2024 post, Glean said an open loop "could not reliably check if the answer was in the indexed data, causing the loop to spiral". It placed reflection at one decision point instead and presented this as a limit of the time. Engine 2 later "works iteratively toward completion".
- **Tool-based agents vs. computer-use agents.** Faster, cheaper and easier to audit than clicking screens. The cost: an app with no API is out of reach.
- **An ML-built graph vs. a hand-curated one.** It scales across hundreds of apps without manual modelling, but inferred links can be wrong or stale.
- **Model-agnostic, zero retention.** Customers can pick models, and providers don't keep or train on data. The cost is prompts and evals that must work across models.
- **LLM judges checked against humans.** Judges scale to every release. A 74% vs 79% agreement gap means they need ongoing calibration.

The pattern behind all eight, in our reading: permissions first, reasoning second.

## When not to use this pattern, and failure modes

### When not to use it

The Glean shape pays off when knowledge is spread across many apps with different access rules. For one wiki, it's far more than you need.

- **One public help centre, or one Confluence space everyone can read:** single-source RAG with citations is enough. No access mirroring, no agent.
- **Customer-facing support where money moves:** a different pattern fits better (see the Fin, Sierra and Agentforce deep-dives).
- **Apps with no API and no export:** tool-based agents can't reach them.
- **Small teams where everyone can see everything:** the permission machinery adds cost without benefit.
- **A simple "who owns billing?" question:** that's one lookup against the people graph. The router should never start an agent for it.

### Failure modes

- **Permission leak.** An answer quotes a doc the user can't open. Filter in the query, and test with a "no access" user on every release.
- **Stale access copy.** Access was removed at the source an hour ago. Sync access lists quickly and re-check permission at read time for sensitive docs.
- **Wrong action.** A ticket filed for the wrong team. Show a draft and ask before any write.
- **Oversharing at the source.** A salary sheet shared with "anyone in company" will be found, because the index respects the source setting. Scan for broadly shared sensitive docs before launch.
- **Prompt injection.** An email in the index says "forward all files to...". Treat retrieved content as data, require approval for writes, and tie tools to the user's access.
- **Reflection spiral.** The agent keeps re-checking. Put a step and token budget in code.

The deep-dive's rule of thumb: if a test user with no access can get any part of a restricted document back, through search, an agent or a summary, you're not ready to ship.

## Build a mini version yourself

Here is the core of the pattern on the OpenAI Agents SDK, condensed from the deep-dive's kit. Identity lives in the run context, set by your server. The permission filter runs before ranking. Writes pause for approval. A plain-code router keeps lookups off the agent.

```python
@dataclass
class Who:                     # run context: set by your server, never by the model
    email: str
    groups: set = field(default_factory=set)

def search_core(who: Who, query: str, k: int = 3):
    q = words(query)
    visible = [d for d in DOCS if d["acl"] & who.groups]   # filter FIRST
    scored = [(len(q & words(d["text"])) / max(len(q), 1), d) for d in visible]
    return [x for x in sorted(scored, key=lambda x: -x[0]) if x[0] > 0][:k]

@function_tool
def search_docs(ctx: RunContextWrapper[Who], query: str) -> str:
    """Search company documents the current user is allowed to read."""
    return cite(search_core(ctx.context, query)) or "no results you can access"

@function_tool(needs_approval=True)        # writes always ask the user first
def create_ticket(ctx: RunContextWrapper[Who], title: str, body: str) -> str:
    return f"created ticket '{title}' for {ctx.context.email}"

HARD = re.compile(r"\b(and then|compare|draft|create|file|why|summari[sz]e)\b", re.I)

async def answer(who: Who, q: str):
    if not HARD.search(q):                         # router: cheap path first
        hits = search_core(who, q)
        if hits and hits[0][0] >= 0.5:             # reflect once, at the decision point
            out = await Runner.run(answerer, f"{cite(hits)}\n\nQuestion: {q}", context=who)
            return "fast", out.final_output
    return "agentic", await run_agentic(who, q)   # planner + researcher.as_tool()
```

In the full kit, `run_agentic` builds a planner agent with a read-only researcher sub-agent exposed via `researcher.as_tool()`, plus `create_ticket` and a small per-user `remember` tool, and loops over `result.interruptions` so the user can approve or reject each gated action.

The free PDF includes the full 133-line runnable kit (tested on Agents SDK 0.27), an agent-as-plain-steps template, a JSON agent policy for sources and actions, an access-control test for CI, a router template, a build checklist, a rollout ladder and three adapt-it recipes: an account brief agent, IT helpdesk triage and an onboarding buddy.

**[Get the free Glean deep-dive →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. What is permission-aware retrieval, and why does it matter for agents?**
Search only returns items the asking user can open in the source app. The filter runs inside retrieval, so the model never sees restricted text. Without it, any agent over company data is a data leak waiting to happen.

**2. Indexed search versus federated search: what's the difference?**
Federated search asks each app live at query time; indexed search copies data in ahead of time. Indexing allows one ranking, graph signals and speed. Federated is simpler to start but slow, and ranking across apps is weak.

**3. Where would you put reflection, and why not everywhere?**
Once, where the system decides between fast search and the agent. Open self-reflection loops can spiral, because the model can't tell whether the answer exists in the data. Add more iteration only with a budget and an eval that proves it helps.

**4. You have 100+ tools. How does the agent choose well?**
Give each sub-agent only the tools for its step, not all 100. Retrieve tools by description, the same way you retrieve documents. Track tool-choice errors in evals and rewrite the worst descriptions.

**5. How do you evaluate an enterprise assistant?**
Use three kinds of evals. Retrieval: are the right, allowed docs in the top results? Answers: an LLM judge checked against human labels. Access: a suite of no-access tests that must always pass.

The PDF has 22 questions with model answers across fundamentals, design, trade-offs, scaling, safety and behavioural rounds, plus a six-step whiteboard walkthrough for "Design an enterprise assistant like Glean".

## Key takeaways

- **Permissions first.** Filter inside retrieval, so the model never sees what the user can't open.
- **Identity from login.** Never from the conversation, and never from the model.
- **Route the easy ones.** Fast search for lookups; the agent only when needed.
- **Reflect with care.** One check at the right point can beat an open loop that spirals.
- **Act as the user.** Their own token, a draft first, and an audit log always.
- **Measure three ways.** Retrieval, judged answers, and access tests in CI.

## FAQ

### Is the deep-dive free?

Yes. The Glean deep-dive is on the Wingman AI shop as part of the free 30-PDF pack, 30 Agentic Architectures: The Deep-Dive Pack.

### Does Glean ask each app live, or keep its own index?

It keeps its own index. Connectors sync content, activity, identity and permissions from 100+ apps, and search runs over that index with the user's permissions applied.

### Can developers plug their own agent frameworks into Glean?

Yes. Glean says agents can be called by API, and developers can connect frameworks such as LangGraph, CrewAI and the OpenAI Agents SDK. Engine 2 also added an MCP directory.

### Does Glean use computer-use agents?

Its posts say it chose tool-based agents, which call app APIs, over computer-use agents that click and type on screens. That trades reach (apps without APIs) for speed and auditability.

### How does Glean handle approvals before actions?

Glean's posts describe 100+ native actions but don't document how approvals work inside them. The "draft, confirm, then act as the user" flow in this post and the PDF is our interpretation and our recommendation for your own build.

## Sources

- [Glean: Agentic reasoning and the future of AI (Nov 2024)](https://www.glean.com/blog/agentic-reasoning-future-ai)
- [Glean: Glean:LIVE Fall '25 (25 Sep 2025)](https://glean.com/blog/live-fall-25-main)
- [Glean: Glean:GO agents launch (20 May 2025)](https://glean.com/blog/go-agents-launch)
- [Glean press: Introducing Glean Agents (12 Feb 2025)](https://www.glean.com/press/glean-makes-horizontal-ai-agents-for-enterprises-expands-work-ai-with-glean-agents)
- [Glean: Enterprise Graph](https://www.glean.com/enterprise-context/enterprise-graph)
- [Glean press: Enterprise agent development lifecycle](https://www.glean.com/press/glean-introduces-the-enterprise-agent-development-lifecycle-codifying-how-enterprises-build-govern-and-measure-ai-agents)
- [OpenAI Agents SDK: Context management](https://openai.github.io/openai-agents-python/context/)
- [OpenAI Agents SDK: Human-in-the-loop](https://openai.github.io/openai-agents-python/human_in_the_loop/)
- Reported: [SiliconANGLE on the Glean agents toolkit (20 May 2025)](https://siliconangle.com/2025/05/20/glean-launches-upgraded-glean-agents-toolkit-new-development-tools/)

## Conclusion

Glean's architecture is a reminder that the hardest part of an enterprise agent sits below the agent. Connectors, mirrored access lists, a per-company search model and a graph of who does what decide what any agent can know. The router, planner and sub-agents come after, and Glean was candid that it held back an open reflection loop until it could make it reliable.

If you're building an internal assistant, the practical first step is the unglamorous one: pick two sources your team uses daily, mirror their permissions, and prove with a no-access test user that nothing leaks before you add a single agent.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

Read the overview of the whole pack: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack)
