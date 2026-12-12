# 30 Agentic Architectures: How Production AI Agents Are Actually Built (Free Deep-Dive Pack)

![30 Agentic Architectures: The Deep-Dive Pack by Wingman AI](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/wingman-30-architectures-01-hero.jpg)

## Introduction

You've built an agent. Maybe it was a research assistant with the OpenAI Agents SDK, a crew in CrewAI, or a LangGraph supervisor wired to a few MCP servers. It works in the demo. Then the obvious question arrives: **how do the teams running agents for millions of users actually build theirs?**

We spent December 2026 answering that question. We read the engineering posts, docs and papers behind 30 production agents from companies like Anthropic, OpenAI, Google, Microsoft, GitHub, Salesforce, Uber, Shopify and Airbnb, and drew each architecture from the company's own writing.

The result is **30 Agentic Architectures: The Deep-Dive Pack**, now free on the Wingman AI shop. It's 30 PDFs of about 22 pages each, one per system.

This article covers what we found across all 30, what's inside each PDF and who the pack is for.

**[Get the 30 Agentic Architectures pack free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## The 30 Systems in the Pack

The pack is split into five groups:

| Group | Systems |
|---|---|
| **Coding** | Claude Code, Codex, GitHub Copilot coding agent, Cursor (now Grok Build), Devin, Kiro |
| **Research and search** | Claude Research, ChatGPT Deep Research, Gemini Deep Research, Microsoft 365 Copilot Researcher, Perplexity, Glean |
| **Customer service** | Fin (formerly Intercom), Sierra, Salesforce Agentforce, Decagon, Klarna |
| **In-house at Big Tech** | Uber QueryGPT, Uber AutoCover, LinkedIn Hiring Assistant, Shopify Sidekick, DoorDash Dasher Support, Airbnb test migration |
| **Computer use and science** | ChatGPT agent, Claude computer use, Gemini Computer Use, Manus, Magentic-One, AlphaEvolve, Google AI co-scientist |

![All 30 architectures in the pack](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/wingman-30-architectures-06-all-30.jpg)

We kept a system only if it combined a recognisable company, a specific production use case and enough public detail to draw an honest diagram. Several well-known agents didn't make the cut because their internals aren't documented well enough to draw without guessing.

## What 30 Production Agents Have in Common

Under the branding, the 30 systems are built from about ten recurring patterns. Five findings stood out.

### 1. Most production agents are one loop in a careful harness

The dominant shape is **one tool-using loop inside a carefully engineered harness**. The model gathers context, takes an action, checks the result and repeats. Claude Code, Codex, Shopify Sidekick and Manus all describe themselves this way in their own engineering writing, and Shopify explicitly advises against multi-agent designs early on.

The loop itself has become a commodity. What these teams compete on is everything around it:

- **Context engineering:** what enters the window, what loads lazily, when to compact. Codex keeps its transcript append-only so each request is an exact prefix of the next, which makes every call a prompt-cache hit and every run replayable.
- **Sandboxes and permissions:** a local OS sandbox or a per-task cloud VM, plus approval gates before risky actions.
- **Repo-level instructions:** CLAUDE.md, AGENTS.md or steering files.
- **Human review at a natural boundary:** the plan, or the pull request.

If you can write a `Runner` loop with the Agents SDK, you can build the core of any coding agent in the pack. The hard part is the harness.

### 2. Multi-agent pays off mainly for parallel research

Multi-agent setups earn their cost where the work can be read in parallel. Anthropic's Claude Research uses a lead agent that plans and briefs parallel subagents, each searching with its own context. On Anthropic's own internal research eval it outperformed a single agent by **90.2%**, but it uses **about 15x the tokens of a chat** ([Anthropic](https://www.anthropic.com/engineering/built-multi-agent-research-system)).

Anthropic also found that token usage alone explained about 80% of the performance variance on BrowseComp. In practice, multi-agent is a way to spend more compute on hard questions. That's worth it for research, and rarely worth it for writing code or handling transactions. There, the systems in the pack keep **one writer**, even when several agents contribute reasoning.

### 3. Code, not the model, controls money and policy

Wherever refunds, identity checks or policy decisions are involved, builders take the decision out of the prompt and put it in code:

- **Salesforce Agentforce** compiles Agent Script into a graph run by a state machine. Salesforce's guidance is that if you can express a decision as code, it should be written as logic ([Salesforce Architects](https://architect.salesforce.com/docs/architect/fundamentals/guide/hybrid-reasoning-agentforce-builder-agent-script)).
- **Decagon** runs refunds and identity checks as code inside its Agent Operating Procedures ([Decagon](https://decagon.ai/blog/why-we-built-aop)).
- **Fin (formerly Intercom)** runs a fixed five-stage pipeline: refine, retrieve, rerank, generate, then a validator checks every answer before it's sent. Deterministic workflows take precedence whenever they match ([Fin](https://fin.ai/ai-engine)).
- **Airbnb** wraps every LLM step in its test migration inside a deterministic state machine.

The lesson isn't "use less AI". It's **AI for interpretation, code for commitments**.

### 4. Safety lives outside the model

In computer-use and customer-facing agents, safety now comes mostly from **classifiers and supervisor agents that sit outside the main model**: separate checkers that screen inputs, outputs or actions, and pauses for confirmation before anything consequential. The main model isn't trusted to police itself. If your agent can click, pay or send, plan for an independent checker from day one.

### 5. The biggest wins come from narrow loops with hard validators

The most impressive results in the set came from some of the least autonomous systems:

- **Airbnb** migrated about **3.5K React test files in about 6 weeks**, against an estimated **1.5 years** by hand. Each file goes through a per-file state machine (refactor, fix Jest, fix lint, fix TypeScript), and the LLM retries with the validator's errors until everything passes ([Airbnb Tech Blog](https://medium.com/airbnb-engineering/accelerating-large-scale-test-migration-with-llms-9565c208023b)).
- **Google DeepMind's AlphaEvolve** has Gemini propose code changes that automated evaluators score, keeping the best programs to seed the next round. One scheduling heuristic it found recovers about **0.7% of Google's worldwide compute** ([Google DeepMind](https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/)).
- **Uber QueryGPT** chains narrow steps (intent, table choice, column pruning, then SQL generation) and cut writing a query from about 10 minutes to about 3 ([Uber](https://www.uber.com/blog/query-gpt/)).

In each case the evaluator carries the system, not the prompt. Before you ask "how many agents do I need?", ask **"what is my evaluator, and where does code take over?"**

## What's Inside Each PDF

![Inside one of the 30 deep-dive PDFs](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/wingman-30-architectures-02-inside.jpg)

Every PDF follows the same structure, so you can compare systems side by side:

1. **One-page summary:** what it is, who built it, when, where it runs, why it exists, how it works and which pattern it uses.
2. **The problem, with an everyday analogy,** so the "why" lands before the boxes and arrows.
3. **A timeline** of the system's launches and major changes.
4. **A numbered architecture diagram,** drawn from the company's own sources.
5. **A walk-through of one real task,** step by step through the diagram.
6. **Component deep-dives** for each box in the diagram.
7. **Design trade-offs, when not to use it, and failure modes.**
8. **A copy-and-use kit** (more below).
9. **An interview bank** (more below).
10. **Sources,** with every claim labelled.

![Numbered architecture diagrams](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/wingman-30-architectures-03-diagrams.jpg)

### A starter kit you can run

Each PDF ends with a kit for building a small version of the pattern yourself:

- **About 140 lines of starter Python** on the OpenAI Agents SDK, LangGraph or AutoGen, depending on which fits the pattern best
- Prompt and config templates
- A build checklist
- **Three "adapt it" recipes** that take the pattern to a different use case

The kits teach the pattern. They aren't clones of the commercial products.

![The copy-and-use kit](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/wingman-30-architectures-04-kit.jpg)

### An interview bank for AI engineering roles

Each PDF has **21–22 interview questions with model answers**, plus a whiteboard system-design walkthrough for that architecture. Across the pack that's **657 questions**. If you're preparing for an AI engineer or agent engineer interview, "design an agent like X" is now a common prompt, and these give you 30 worked examples.

![The interview bank](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/wingman-30-architectures-05-interview.jpg)

### Every claim is labelled

Agent architectures change fast, and plenty of what circulates online is guesswork. Every claim in the pack is marked as one of:

- **Official:** from the company's own blog, docs or paper
- **Reported:** from press or third-party summaries of talks
- **Our interpretation:** where we connected official pieces into a flow

Sources are linked on every card. Where a company hasn't published usage figures, the PDF says so rather than inventing one. Benchmarks in this space are mostly run by the vendors themselves, so **the pack never ranks systems against each other**. Each system is explained on its own terms.

## Who This Pack Is For

The pack is written for developers who already know agent basics:

- You've built something with the **OpenAI Agents SDK, CrewAI, LangGraph or AutoGen**
- You know what **MCP**, tool calling and a supervisor graph are
- You've finished an agentic AI course and want to know what comes next
- You're preparing for **AI engineering interviews** that include agent system design

If you're brand new to agents, start with a framework tutorial first. The pack assumes you can read Python and a sequence diagram.

## Key Takeaways

- Most production agents are **one tool-using loop in a well-engineered harness**. The harness (context, sandboxes, permissions, review) is where the work is.
- **Multi-agent pays off for parallel research**, at a real token cost. For writing and transactions, keep one writer.
- **Put money and policy decisions in code.** Let the LLM interpret; let code commit.
- **Safety lives outside the model,** in classifiers, supervisor agents and confirmation steps.
- **Narrow loops with hard validators** (tests, type checks, fitness functions) produced the biggest wins in the set.

## FAQ

### Is the pack really free?

Yes. It's listed at no cost on the Wingman AI shop.

### Which companies' agents are covered?

Thirty systems from Anthropic, OpenAI, Google, Google DeepMind, Microsoft, GitHub, Cognition, AWS, Grok (formerly Cursor), Perplexity, Glean, Fin, Sierra, Salesforce, Decagon, Klarna, Uber, LinkedIn, Shopify, DoorDash, Airbnb and Manus. The full list is in the table above.

### Are these the companies' real internal architectures?

They're drawn from each company's own public engineering writing, docs and papers, as of December 2026. Where a step is inferred rather than stated, it's labelled "our interpretation". No private or leaked material was used.

### Which frameworks does the starter code use?

The OpenAI Agents SDK, LangGraph or AutoGen, chosen per pattern. The patterns themselves are framework-agnostic, so you can port them to CrewAI or your own loop.

### Does the pack compare which agent is best?

No. Most published numbers come from the vendors' own evals, measured in different ways, so head-to-head rankings would be misleading. Each PDF explains one system's design and trade-offs.

### How current is it?

It was researched in December 2026 and includes recent changes, such as Cursor becoming Grok Build and Intercom renaming itself Fin. Numbers are shown with their source and date, because many of the underlying engineering posts are from 2024 and 2025.

## Useful Resources

- Anthropic: How we built our multi-agent research system: https://www.anthropic.com/engineering/built-multi-agent-research-system
- OpenAI: Unrolling the Codex agent loop: https://openai.com/index/unrolling-the-codex-agent-loop
- Shopify Engineering: Building production-ready agentic systems: https://shopify.engineering/building-production-ready-agentic-systems
- Salesforce Architects: Hybrid reasoning in Agentforce: https://architect.salesforce.com/docs/architect/fundamentals/guide/hybrid-reasoning-agentforce-builder-agent-script
- Airbnb: Accelerating large-scale test migration with LLMs: https://medium.com/airbnb-engineering/accelerating-large-scale-test-migration-with-llms-9565c208023b
- Google DeepMind: AlphaEvolve: https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/
- Uber: QueryGPT: https://www.uber.com/blog/query-gpt/

## Conclusion

The frontier in agent engineering isn't a new framework. You already know how to write a loop, a supervisor graph or a crew. What separates the 30 production systems from most side projects is everything around the loop: context that stays cache-friendly, code gates where mistakes cost money, independent checkers on risky steps, and evaluators that decide when a task is actually done.

The pack is our attempt to make those decisions visible, one system at a time, with code you can run and sources you can check.

**[Get 30 Agentic Architectures: The Deep-Dive Pack free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**
