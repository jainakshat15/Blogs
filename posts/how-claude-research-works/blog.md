# How Claude Research Works: Inside Anthropic's Multi-Agent Research Architecture

![How Claude Research works: a lead agent briefing parallel subagents, with a citation check at the end](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/07-cover.jpg)

## Introduction

Claude Research is the Research feature in Claude's apps. You ask an open question, and it runs many searches that build on each other across the web, your Google Workspace and connected tools, then returns a report with citations you can check.

What makes it worth studying is that Anthropic explained how it is built. Its June 2025 engineering post, "How we built our multi-agent research system", is one of the clearest public descriptions of a multi-agent system in production. It covers the architecture, the prompting lessons, the evals and the operational problems, including the failures. If you have built a supervisor graph in LangGraph or used agents as tools in the OpenAI Agents SDK, this is the production version of that idea.

**[Get the free Claude Research deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

One caveat up front. Anthropic has not published a newer architecture post for Research. Model names below are as of June 2025, and this post describes the system as written up then.

## Claude Research at a glance

| Question | Answer |
|---|---|
| **What** | A research agent that writes cited reports from many searches that build on each other. |
| **Who** | Built by Anthropic. People on paid Claude plans turn on Research for questions that need more than one search: market scans, technical comparisons, "what do our docs say about X". |
| **When** | Web search in March 2025, Research beta in April, advanced Research with integrations in May, Pro plans on 3 June, then the engineering post on 13 June 2025. |
| **Where** | Claude's apps, over the web, Google Workspace (Gmail, Calendar, Docs) and connected integrations including MCP servers. Most reports take 5 to 15 minutes; complex ones up to 45. |
| **Why** | Open questions don't fit one context. One agent reading everything fills its context and works serially. |
| **How** | A lead saves a plan, briefs several subagents, merges their short findings, loops if gaps remain, then hands the draft to a citation agent. |
| **Which pattern** | Orchestrator-workers (fan out, fan in), a plan saved to memory, an LLM judge with a rubric for evals, and subagents as context compressors. |

## The problem it solves

Research paths are unpredictable and wide. You don't know in advance which sources matter, and a good answer often needs many of them. A single agent that reads everything fills its context window and works one search at a time.

The deep-dive compares Claude Research to an editor running a research desk. A good editor doesn't read every source personally. They hand each researcher a written brief, get a short memo back, and send someone else if something is missing. Before print, a fact-checker ties every claim to a source.

| An editor's research desk | Inside Claude Research |
|---|---|
| The editor plans and decides | LeadResearcher: thinks, sizes the effort, delegates, merges, loops |
| The plan on the whiteboard | Memory: the plan is saved because long contexts get cut |
| A written brief per researcher | Task briefs: objective, output format, tool guidance, boundaries |
| Researchers at their own desks | Parallel subagents, each with its own context window |
| A one-page memo back | Condensed findings; the lead never sees raw pages |
| The fact-checker | CitationAgent: links each claim to the passage that supports it |
| Style guide and spot checks | LLM-judge evals plus human testers |

The key insight: subagents are context compressors. Each reads a lot in its own window and hands back a little, so the lead stays clear-headed.

## The architecture

![Claude Research architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/07-arch.jpg)

The diagram shows 12 components. The components are Anthropic's; the layout is ours.

1. **You.** Ask an open question.
2. **Research mode.** The Research button in Claude's apps.
3. **LeadResearcher.** Uses extended thinking to plan, then delegates, merges findings and decides whether to loop. At publication this was Claude Opus 4.
4. **Memory.** The plan and phase summaries, stored outside the context window.
5. **Effort rules.** Written into the lead's prompt: one agent for a simple fact, 10 or more for big jobs.
6. **Subagents.** Parallel searchers, each with its own context and interleaved thinking. At publication these were Claude Sonnet 4.
7. **Artifact store.** Large outputs are written here and passed back by reference.
8. **Tools.** Web search, Google Workspace and MCP servers.
9. **Checkpoints.** Let a long run resume after an error instead of restarting.
10. **CitationAgent.** Gets the draft and the source documents, and finds the passage that supports each claim.
11. **Cited report.** What you read and check.
12. **LLM-judge evals.** Offline rubric scoring of reports.

The effort rules are specific in Anthropic's post ([Anthropic Engineering](https://www.anthropic.com/engineering/built-multi-agent-research-system)): a simple fact gets 1 agent and 3 to 10 tool calls; a comparison gets 2 to 4 subagents with 10 to 15 calls each; complex research gets 10 or more subagents with divided jobs. Each subagent brief has four parts: an objective, an output format, guidance on tools and sources, and clear task boundaries.

## A task, step by step

![Claude Research walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/07-walk.jpg)

You ask: "What do customers say about onboarding in our Q3 docs, and how does that match public reviews?" This is an illustrative trace we built from Anthropic's write-up, not a captured run.

**Phase 1: plan**

1. Research mode is on. The question reaches the lead.
2. Extended thinking: this is a two-sided comparison, so 2 to 4 subagents, not 1 and not 10.
3. The plan is written to memory, so a cut-off context can't lose it.
4. Brief A: "Find onboarding themes in Q3 docs and tickets. Output: 5 themes with counts. Use Workspace only. Not: public reviews."
5. Brief B: "Find 2025-26 public reviews about onboarding. Output: themes with links. Web only. Not: internal docs."

**Phase 2: research**

6. Subagent A starts wide: "onboarding feedback Q3".
7. Interleaved thinking: too broad. Next query: "setup wizard confusing".
8. Subagent B fires three searches in parallel, then reads the best results.
9. A returns a one-paragraph memo with passage ids, not the 40 pages it read.
10. B returns themes and links, plus a gap: "no reviews newer than March".
11. The gap matters, so the lead sends a fresh subagent with a narrower brief.
12. Two recent review threads come back, condensed. No more gaps worth the tokens.

**Phase 3: write and cite**

13. The lead writes the comparison from the findings only.
14. The draft plus the stored passages go to the citation agent.
15. Each claim gets a source; anything unsupported is flagged or removed.

Notice that the lead never read a single search result. Everything it knows arrived as a short memo, which is why it can coordinate many workers without drowning.

## Key design decisions and trade-offs

These are the choices Anthropic describes, with our reading of the costs.

- **A lead plus parallel subagents, not one agent in a loop.** On Anthropic's own internal research eval, a multi-agent setup (Opus 4 lead, Sonnet 4 subagents) outperformed single-agent Opus 4 by 90.2%. The cost: multi-agent runs used about 15x the tokens of a chat, compared with about 4x for a single agent ([Anthropic Engineering](https://www.anthropic.com/engineering/built-multi-agent-research-system)). The 90.2% is Anthropic comparing its own setups, not a cross-vendor result.
- **Tokens buy performance.** Anthropic found that token usage alone explained 80% of the performance variance on BrowseComp, and tokens, tool calls and model choice together explained about 95%. Multi-agent works partly because it spends more tokens in parallel.
- **Condensed findings, not shared transcripts.** The lead stays focused. Details can be lost, which references to stored artifacts reduce.
- **Effort rules in the prompt.** Simple questions stay cheap, but this relies on the model following the rules. Our interpretation: add hard caps in code too.
- **The plan is saved to memory first.** Context beyond 200,000 tokens gets truncated, so a saved plan survives. The cost is one more tool and store.
- **Synchronous subagents.** The lead waits for all of them, which keeps coordination simple. The slowest subagent sets the pace and the lead can't redirect mid-task. Anthropic's post said asynchronous subagents were planned; we can't confirm that shipped.
- **A separate CitationAgent.** Writing and attribution are different jobs. The cost is an extra pass and some latency.
- **One LLM-judge call plus humans.** Evaluation started with about 20 real queries. A single judge call with a rubric (factual accuracy, citation accuracy, completeness, source quality, tool efficiency) giving 0.0 to 1.0 scores matched human ratings best. Human testers still caught things the judge missed, such as a bias toward SEO content farms.
- **Checkpoints and rainbow deployments.** Long runs resume after errors, and old and new versions run side by side so a release doesn't break runs in progress.

Parallelism is also where the time savings come from: Anthropic reports up to 90% less research time on complex queries. Subagents call 3 or more tools in parallel, and the lead spawns 3 to 5 subagents in parallel. A tool-testing agent that rewrote one flawed tool description cut task time by 40%.

Our one-line reading: spend tokens to buy breadth, then compress hard before anything reaches the lead.

## When not to use this pattern, and how it fails

### When not to use it

Anthropic is explicit that multi-agent systems suit wide, parallel work and fit poorly where agents must share context or depend on each other. Poor fits:

- Single lookups a search box answers. "What is our refund window?" is one search or one RAG call.
- Tasks with tight dependencies between steps.
- Most coding. Refactoring a billing module is a single thread, because every change depends on the last and parallel agents would make conflicting decisions.
- High-volume, low-value queries where 15x chat tokens is not worth it.

A good fit is mapping regulations across 12 markets: independent countries, one brief each, then a merged table with citations.

### Failure modes

Anthropic's post is frank about its own failures. Most of these come straight from it:

- **Made-up citations (high).** A claim cites a source that doesn't say it. The CitationAgent maps claims to passages. In your build, also check in code that every cited id exists.
- **Over-spawning (high).** 50 subagents for a simple question. Effort rules in the prompt, plus a hard cap in code.
- **Low-quality sources (high).** SEO content farms beat primary sources. Add source-quality guidance and put "source quality" in the judge rubric.
- **Duplicate work (medium).** In one case two subagents investigated the same 2025 supply chains. Briefs with explicit boundaries fix it.
- **Endless searching (medium).** Agents keep looking for sources that don't exist. Set a max per subagent and add a "gaps" field so stopping is OK.
- **Compounding errors (medium).** A tool fails midway and the whole run is wasted. Checkpoints, retries, and returning errors to the model as data.

## Build a mini version yourself

The core is a `research` tool that runs one subagent per brief, all at once, and returns only condensed findings. Condensed from the OpenAI Agents SDK kit in the PDF (tested on `openai-agents` 0.27); `search`, `save_plan` and `EFFORT` are defined in the full file.

```python
import asyncio, json
from pydantic import BaseModel
from agents import Agent, Runner, function_tool

MAX_SUBAGENTS, MAX_SEARCHES = 6, 8     # hard caps back up the prompt rules

class Brief(BaseModel):
    objective: str
    output_format: str
    start_queries: list[str]
    out_of_scope: str                  # stops two subagents doing the same work

class Finding(BaseModel):
    summary: str
    source_ids: list[str]
    gaps: str                          # makes it OK to stop searching

def subagent(i):
    return Agent(name=f"subagent-{i}", tools=[search], output_type=Finding,
                 instructions="Research ONE objective. Search broad, then narrow. "
                              "Only cite passage ids you have seen.")

@function_tool
async def research(briefs: list[Brief]) -> str:
    """Run one subagent per brief, in parallel. Returns condensed findings."""
    briefs = briefs[:MAX_SUBAGENTS]
    done = await asyncio.gather(*[Runner.run(subagent(i), b.model_dump_json())
                                  for i, b in enumerate(briefs)], return_exceptions=True)
    return json.dumps([{"objective": b.objective,
                        **({"error": str(r)} if isinstance(r, Exception)
                           else r.final_output.model_dump())}
                       for b, r in zip(briefs, done)])

lead = Agent(name="lead", tools=[save_plan, research], instructions=
    "Think about the question type, save_plan, call research with crisp briefs, "
    "loop on important gaps (max 3 rounds), then write from findings only.\n" + EFFORT)
```

One failed subagent becomes an error entry rather than a crashed run. After the lead finishes, a separate citation agent adds `[passage-id]` after each claim or marks it `[unsupported]`, and a few lines of code flag any cited id that doesn't exist in the passage store.

The full 115-line runnable kit, prompt templates for the lead, the brief, the finding and the judge, a build checklist, a rollout plan and three adapt-it recipes (account research, incident review digests, a policy question desk) are in the free PDF.

**[Get the free Claude Research deep-dive →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. Why do subagents return condensed findings instead of full transcripts?**
Each subagent reads a lot in its own context and compresses it. That keeps the lead focused and away from its context limit. Large outputs go to storage and come back as references.

**2. What goes in a good subagent brief?**
An objective, an output format, guidance on tools and sources, and task boundaries. Add a budget and permission to report gaps. Vague briefs caused duplicated work in Anthropic's early versions.

**3. Multi-agent research costs about 15x the tokens of chat. When is it worth it?**
When the question is wide and the parts are independent, and when the answer is valuable enough, such as a decision rather than small talk. Otherwise one agent with more turns is cheaper and often enough.

**4. How would you evaluate a research agent?**
Start with about 20 real queries, because effects are large early on. Use one LLM-judge call with a rubric covering accuracy, citations, completeness, sources and efficiency. Judge the end state, and add human review for odd failures.

The PDF has 22 questions with model answers across fundamentals, design, trade-offs, scaling and cost, safety and behavioural rounds, plus a six-step whiteboard walkthrough for "Design a deep research system like Claude Research".

## Key takeaways

- **Subagents compress context.** Each reads a lot and returns a little.
- **Brief like a manager.** Objective, format, tools, boundaries.
- **Scale effort on purpose.** Rules in the prompt, caps in code.
- **Save the plan.** Memory survives truncation and crashes.
- **Check citations separately.** A second agent, then a check in code.
- **Pay for breadth knowingly.** About 15x chat tokens is worth it only for wide questions.

## FAQ

### Which models does Claude Research use?

Anthropic's June 2025 post describes a Claude Opus 4 lead with Claude Sonnet 4 subagents. Anthropic hasn't published an update, so treat those names as "at the time".

### Do the subagents talk to each other?

Our reading of Anthropic's post is no. Each subagent works from its own brief and reports back to the lead, which merges findings and decides whether to send new briefs. Briefs carry explicit boundaries precisely so subagents don't need to coordinate with each other.

### Which framework does the starter kit use?

The OpenAI Agents SDK. It searches a local folder of Markdown or text files; you can swap in web search or an MCP server.

### Is the deep-dive free?

Yes. It is free on the Wingman AI shop as part of the 30 Agentic Architectures pack, which has 30 PDFs.

## Sources

- [Anthropic Engineering: How we built our multi-agent research system (13 June 2025)](https://www.anthropic.com/engineering/built-multi-agent-research-system)
- [Anthropic Engineering: Effective context engineering for AI agents (29 September 2025)](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Claude blog: Claude takes research to new places (15 April 2025)](https://claude.com/blog/research)
- [Claude blog: Claude can now connect to your world (1 May 2025)](https://claude.com/blog/integrations)
- [Claude blog: Claude can now search the web (20 March 2025)](https://claude.com/blog/web-search)
- [OpenAI Agents SDK: Tools](https://openai.github.io/openai-agents-python/tools/)
- [OpenAI Agents SDK: Running agents](https://openai.github.io/openai-agents-python/running_agents/)

## Conclusion

Claude Research shows when multi-agent design earns its cost: wide questions whose parts can be read in parallel. The parts worth copying are not the model names but the habits: write real briefs, scale effort on purpose, keep the lead's context small, check citations in a separate pass, and evaluate with a rubric from day one. Build the single-agent baseline first, then add subagents only where your judge says they help.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

Read the overview of all 30 systems: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack)
