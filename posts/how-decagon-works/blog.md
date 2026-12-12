# How Decagon Works: Inside the Agent Operating Procedures Architecture for Customer Service

![Decagon Agent Operating Procedures architecture, deep dive 16 of 30](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/16-cover.jpg)

## Introduction

Decagon builds customer-service agents that work across chat, voice and email. What makes its design worth studying is not the model. It is how the agent's behaviour is written down. Decagon calls the building block an **Agent Operating Procedure (AOP)**: a support procedure in plain language, linked to tools, with the sensitive steps backed by code ([Decagon](https://decagon.ai/blog/why-we-built-aop)).

The split of ownership is the interesting part. CX teams write and edit the procedures in prose. Engineers own the integrations and the code checks ([Decagon: agent architecture](https://decagon.ai/modules/agent-architecture)). Each incoming message is matched to an AOP, or answered from the knowledge base when nothing fits.

If you have built a support bot with the OpenAI Agents SDK or LangGraph, you have probably hit the same wall: one huge system prompt that tries to hold every policy, and no reliable way to stop the model promising a refund it shouldn't. Decagon's published design is one answer to that problem.

**[Get the free Decagon deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Decagon at a glance

| Question | Answer |
|---|---|
| **What** | Support agents that answer customers and take actions (refunds, order changes, bookings) by following AOPs: step-by-step procedures in plain language, linked to tools. |
| **Who** | Built by Decagon for CX teams. Decagon names customers including American Airlines, Deutsche Telekom, Chime and SimplePractice on its [AOP page](https://decagon.ai/product/aop). |
| **When** | Decagon came out of stealth in June 2024, [according to VentureBeat](https://venturebeat.com/ai/decagon-emerges-from-stealth-to-provide-human-like-ai-agents-transforming-customer-support-for-enterprises). Its "Why we built AOPs" post is dated 8 April 2025. |
| **Where** | Chat, voice and email, connected to the company's helpdesk, order and billing systems. The same procedures and guardrails apply on all three. |
| **Why** | Decagon calls decision trees "inherently linear and static". Plain prompts can't guarantee a refund rule. AOPs keep the flexibility of language and put sensitive steps in code. |
| **How** | For each message: extract the intent from the full history, pick the matching AOP and run it, with refunds and identity checks in code. No match: answer from the knowledge base. |
| **Which pattern** | A deterministic plus LLM hybrid (prose for flow, code for risky steps), a retrieval pipeline as fallback, and a supervisor model watching live conversations. |

Decagon's pages describe the architecture at a high level. They publish no resolution or volume figures and don't name the models they use, so this post doesn't either.

## The problem it solves

Support teams have always run on procedures. The old way to automate them was a decision tree. Decagon's critique is that trees are built for the happy path ([Decagon](https://decagon.ai/blog/why-we-built-aop)). Real customers skip steps, mix two requests in one message and change topic halfway through. The other extreme, pasting every SOP into one big prompt, adapts well to messy conversations but can only *ask* the model to follow a refund rule. It can't guarantee it.

The everyday version is a support rep with a binder. The binder has one tab per kind of call. A good rep listens to the whole call, picks the right tab, and follows it in their own words. Some steps, like issuing a refund, need a supervisor's PIN, because they aren't up to the rep. If no tab fits, the rep checks the knowledge shelf. Afterwards, a QA lead reviews calls and rewrites tabs that didn't work.

In Decagon's design (the mapping is ours):

- Listening to the whole call is the **intent extractor**, which reads the full history on every message.
- The binder is the **AOP library**.
- Following the tab in your own words is the **AOP agent**.
- The supervisor's PIN is the **code validators**.
- The knowledge shelf is the **RAG fallback**.
- The QA lead is **Watchtower** and **Duet**.

The idea underneath: let the people who know the work write the procedures in plain words, and let engineers own the few steps where a mistake costs money or trust.

## The architecture

![Decagon architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/16-arch.jpg)

The diagram layout is our interpretation of Decagon's pages. The main path runs on every message: extract intent, route to an AOP, run its steps, pass code validators, call tools. Replies pass a supervisor on the way out. A separate loop improves the procedures after each conversation.

| # | Component | What it does |
|---|---|---|
| 1 | Customer | Writes or speaks on chat, voice or email. |
| 2 | Intent extractor | Labels what the customer wants now, using the full conversation history. |
| 3 | AOP router | Picks the matching AOP, or falls back. Escalation intents send high-risk topics to a person. |
| 4 | AOP library | The procedures. Decagon lists three building blocks: **tools** (API calls, lookups, calculations), **metadata** (context such as location, role or product tier) and **nodes** (steps that combine tools, metadata and instructions, and act as analytics checkpoints) ([Decagon: AOPs module](https://decagon.ai/modules/aops)). Versioned with Git-based tracking. |
| 5 | AOP agent | The LLM following one AOP's steps with that AOP's tools. |
| 6 | Code validators | Identity and refund rules enforced in code. |
| 7 | Tools and APIs | Orders, payments, helpdesk, CRM. |
| 8 | RAG fallback | Retrieval-augmented answers when no AOP matches. |
| 9 | Knowledge base | Help-centre content. |
| 10 | Supervisor model | Monitors live conversations. Decagon doesn't publish how it works inside. |
| 11 | Human agent | Takes escalations and risky turns. |
| 12 | Watchtower QA | Flags quality issues after conversations end. |
| 13 | Duet | Described by Decagon as an "AI partner to build self-improving agents". It can generate AOPs from uploaded transcripts and suggest improvements. |
| 14 | Tests and versions | Simulations, unit and regression tests, traces, A/B experiments and rollback. |

Decagon describes AOPs as natural-language instructions that "compile into structured logic". Our reading is that the nodes give the prose a skeleton, so you can measure where conversations drop off.

## A task, step by step

![Decagon walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/16-walk.jpg)

A customer writes "I want a refund for order A100", then "Also, how long is shipping?" This is an illustrative trace built from Decagon's documented flow (our interpretation), not a captured log.

1. The message arrives with the full conversation history.
2. The intent extractor labels it a **refund request**. Nothing high-risk, so no escalation.
3. The router finds a match in the AOP library.
4. The refund AOP loads. Its steps become the agent's instructions, and its tools are the only tools the agent can use.
5. Step 1 of the AOP: the agent asks for the account email and the last four digits of the card.
6. The agent calls `verify_identity`. Code compares the details with the account. Only code can mark the session as verified. The model can't claim it.
7. The agent asks for the refund, passing the order id but **not an amount**.
8. The validator checks in code: is the customer verified, is the order on this account, is it inside 30 days, has it already been refunded? All yes.
9. The amount ($89 in this example) comes from the order record, and the refund API is called.
10. The draft reply passes the supervisor model before the customer sees it.
11. The customer asks about shipping. That is a new message, so the intent is extracted again. No AOP matches, so the router sends it to the RAG fallback, which answers from the help centre.
12. After the chat, the transcript goes to Watchtower. If it flagged something, Duet could draft an AOP change for a human to review.

The AOP told the agent what to do in plain words. Code decided whether it was allowed.

## Key design decisions and trade-offs

- **Plain-language procedures instead of decision trees.** Prose adapts to real chats. The cost is that prose is less exact, which is why risky steps need code.
- **Sensitive steps run in code.** Decagon says key validation steps, such as processing refunds or verifying identities, run in code ([Decagon](https://decagon.ai/blog/why-we-built-aop)). They are checked the same way every time. The cost is engineering time per validator.
- **CX writes prose, engineers own code.** The people closest to the work can make changes quickly. The cost is that two teams have to coordinate on each AOP.
- **Re-extract intent on every message.** Decagon's architecture page says the cycle "repeats with each new message", so customers can change topic mid-conversation ([Decagon](https://decagon.ai/modules/agent-architecture)). The cost is an extra model call per message.
- **RAG fallback when no AOP fits.** Most unmatched questions are informational. Answers are only as good as the knowledge base.
- **A supervisor model plus escalation intents.** This catches what no procedure foresaw. It is another model to tune, and its inner workings aren't published.
- **Watchtower QA and Duet drafts.** Every chat is reviewed and fixes are drafted quickly. Our interpretation is that drafts still need human approval to avoid drift.
- **Versions, tests and rollback.** Decagon recommends simulations at scale, unit tests for on-brand and compliant replies, and scheduled regression tests ([Decagon: From SOPs to AOPs](https://decagon.ai/blog/from-sops-to-agent-operating-procedures)). Prose changes then ship like code changes, but CX teams need a review habit, not just an editor.

The pattern behind all eight, in our reading: prose for the flow, code for the money.

## When not to use this pattern, and failure modes

### When not to use it

The deep-dive includes a decision flowchart (our interpretation). In short, AOPs fit when written procedures exist, change often, and some steps touch money or identity. They are a poor fit when:

- There are no written procedures and no one owns them. Write the top SOPs first, or start with knowledge-base answers only.
- You have one or two intents. A form is simpler.
- The flow is strict, regulated and rarely changes, such as a bank card dispute. A code-first graph with the LLM handling only language fits better.
- No engineers are available to own the code checks. A draft-only agent, where humans do the money steps, is safer.

### Failure modes

| Failure | What it looks like | What the design does | What to add |
|---|---|---|---|
| Refund without checks | A persuasive customer gets money they aren't owed. | Refund and identity validation run in code. | The amount comes from records; the LLM passes ids only. |
| Wrong procedure | "Cancel my plan" runs the downgrade AOP. | Intent from full history, re-checked every message. | A labelled routing set per release. |
| Made-up answer | No AOP fits, so the agent guesses a policy. | RAG fallback and hallucination guardrails. | Answer only from retrieved text, else hand off. |
| Procedure drift | Many small edits slowly break an AOP. | Versioning, simulations, regression tests. | Block releases on failing simulations. |
| Auto-edited AOPs | A suggested change makes things worse. | Duet suggests; teams review; A/B experiments. | Human approval on every AOP change. |
| Risky topic handled | A legal threat gets a cheerful reply. | Escalation intents and the supervisor. | A short, reviewed always-escalate list. |

A useful rule of thumb from the deep-dive: if a step would get a human rep fired when done wrong, it doesn't belong in prose.

## Build a mini version yourself

Here is the core of the pattern on the OpenAI Agents SDK, condensed from the kit. Session state lives in code, the refund tool doesn't accept an amount, and each AOP becomes a fresh agent with only its own tools.

```python
from dataclasses import dataclass
from agents import Agent, Runner, RunContextWrapper, function_tool

CUSTOMERS = {"dana@example.com": {"last4": "4242", "orders": {
    "A100": {"item": "trail shoes", "total": 89.0, "days": 9}}}}
AOPS = {"refund_request": {"tools": ["verify_identity", "issue_refund"],
        "steps": "1. Ask for email and card last 4.\n2. Call verify_identity.\n"
                 "3. Call issue_refund. If refused, explain why."}}

@dataclass
class Session:
    email: str | None = None          # set ONLY by verify_identity
    refunded: tuple = ()

@function_tool
def verify_identity(ctx: RunContextWrapper[Session], email: str, last4: str) -> str:
    c = CUSTOMERS.get(email.lower())
    if c and c["last4"] == last4:
        ctx.context.email = email.lower()
        return "verified"
    return "not verified"

@function_tool
def issue_refund(ctx: RunContextWrapper[Session], order_id: str) -> str:
    """Refund an order in full. The amount is decided by the system."""
    s, oid = ctx.context, order_id.upper()
    order = CUSTOMERS.get(s.email or "", {}).get("orders", {}).get(oid)
    if not s.email or not order or oid in s.refunded or order["days"] > 30:
        return "refused: not verified, not their order, already refunded, or > 30 days"
    s.refunded += (oid,)
    return f"refunded ${order['total']:.2f}"   # amount from records only

TOOLS = {t.name: t for t in (verify_identity, issue_refund)}

def aop_agent(name: str) -> Agent:      # an AOP becomes an agent's instructions
    aop = AOPS[name]
    return Agent(name=name, instructions=aop["steps"],
                 tools=[TOOLS[t] for t in aop["tools"]])
```

The full kit in the free PDF is a ~140-line runnable file (`16_decagon_pattern.py`, tested on `openai-agents` 0.27). It adds a per-message intent extractor with a typed output, an always-escalate list, a knowledge-base fallback agent, a supervisor implemented as an output guardrail, and a post-chat QA reviewer that logs flags and prints a drafted AOP fix for a human to review. The PDF also has an AOP file template, a refund validator template, an ownership table, a build checklist, a rollout ladder, and three adapt-it recipes (HR helpdesk, field-service booking and subscription changes).

**[Get the free Decagon deep-dive →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. Why not just put the SOP in a big system prompt?**
One prompt for every intent gets long and confused. Routing loads one AOP with only its tools, so the agent stays focused. And a prompt can't enforce a refund rule, while a code validator can.

**2. How do you decide which AOP steps must be code?**
Anything irreversible, such as money, account changes and identity, goes in code. So does anything with a precise rule: dates, amounts, limits. Tone, the order of questions and offers can stay in prose.

**3. A customer talks the agent into skipping identity checks. What stops it?**
The check is a tool that sets session state in code. Later tools, like lookup and refund, refuse unless that state is set. Persuasion can change the prose path but never the code path.

**4. Should a tool like Duet edit AOPs automatically?**
Drafting is fine, because it speeds up the fix loop. Applying changes without review risks silent drift. Treat drafts like pull requests: run simulations, then get human approval.

**5. You have 300 AOPs. How do you keep routing accurate?**
Group AOPs by domain and route to a domain first, then to the AOP. Give each AOP a clear trigger description and examples. Keep a labelled routing set and watch the confusion matrix on every release.

The PDF has 22 questions with model answers in six groups, plus a whiteboard walkthrough for "Design a support agent that CX teams can update without engineers".

## Key takeaways

- Decagon's agents follow **Agent Operating Procedures**: plain-language steps plus tools, written by CX teams.
- **Refunds and identity checks run in code**, not in the prompt. The model passes ids; code decides amounts.
- **Intent is re-extracted on every message** from the full history, so topic changes are handled.
- When no AOP fits, a **RAG fallback** answers from the knowledge base.
- A **supervisor model** watches live replies, and **Watchtower and Duet** review chats and draft procedure fixes.
- Procedures are **versioned and tested like code**, with simulations, regression tests and rollback.

## FAQ

### What is an Agent Operating Procedure?

It is Decagon's term for a support procedure written in plain language that an agent follows. It is linked to tools and metadata, and its sensitive steps are backed by code.

### Does Decagon publish which models it uses?

No. Decagon's pages don't name the models. VentureBeat reported in 2024 that Decagon mixed fine-tuned and third-party models.

### How is this different from a code-first graph like Salesforce Agentforce?

Both put money steps in code. They differ in who owns the flow. AOPs let CX teams edit procedures quickly, which suits procedures that change often. A code-first graph is more deterministic, which suits stable or regulated rules.

### Are there published results, like resolution rates?

Decagon's architecture pages publish no resolution, deflection or volume figures. The deep-dive says so rather than estimating any.

### Is the deep-dive free?

Yes. It's free on the Wingman AI shop as part of the 30-PDF 30 Agentic Architectures pack.

## Sources

- [Decagon: Agent architecture](https://decagon.ai/modules/agent-architecture)
- [Decagon: AOPs module](https://decagon.ai/modules/aops)
- [Decagon: Why we built AOPs (8 April 2025)](https://decagon.ai/blog/why-we-built-aop)
- [Decagon: From SOPs to Agent Operating Procedures (26 November 2025)](https://decagon.ai/blog/from-sops-to-agent-operating-procedures)
- [Decagon: AOP product page](https://decagon.ai/product/aop)
- [OpenAI Agents SDK: Guardrails](https://openai.github.io/openai-agents-python/guardrails/)
- [OpenAI Agents SDK: Context](https://openai.github.io/openai-agents-python/context/)
- [VentureBeat: Decagon emerges from stealth (18 June 2024)](https://venturebeat.com/ai/decagon-emerges-from-stealth-to-provide-human-like-ai-agents-transforming-customer-support-for-enterprises) (reported)

## Conclusion

Decagon's design answers a question every support-agent builder faces: who owns the agent's behaviour? Its answer is to let CX teams own the procedures in prose, let engineers own the code that guards money and identity, and re-route every message so the agent stays on the right procedure. Around that sits a supervisor for live replies and a review loop that turns flagged chats into procedure changes. If you are building a support agent, start by listing every step that moves money, and move each one into code.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

Read the overview of the full pack: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack)
