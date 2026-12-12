# How Shopify Sidekick Works: One Agent Loop, Just-in-Time Instructions and Calibrated Judges

![How Shopify Sidekick works: one agent loop, admin tools and just-in-time instructions](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/21-cover.jpg)

## Introduction

Sidekick is Shopify's assistant inside the store admin. A merchant can ask it to find customers in Toronto, write SEO product descriptions and fill them into the product form, or dig into a sales spike. It answers questions about the store and it acts on the store's data.

What makes Sidekick worth studying is not the feature list. It is that Shopify's applied ML team wrote down, in unusual detail, how they handled two hard problems: keeping a growing agent simple, and proving that a new version is actually better. Their engineering post, ["Building production-ready agentic systems"](https://shopify.engineering/building-production-ready-agentic-systems) (August 2025, adapted from an ICML 2025 talk), is the source for almost everything in this article.

If you build in-product assistants with the OpenAI Agents SDK, LangGraph or MCP, the lessons transfer directly: a capped tool budget, instructions that travel with tool results, and LLM judges that you check against human experts before you trust them.

**[Get the free Shopify Sidekick deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Shopify Sidekick at a glance

| Question | Answer |
|---|---|
| **What** | An assistant that answers questions about a merchant's store and acts on it: segments, product copy, reports, form filling. |
| **Who** | Built by Shopify; used by store owners and their staff inside the Shopify admin. The engineering write-up comes from Shopify's applied ML team. |
| **When** | Unveiled at [Editions Summer '23](https://www.shopify.com/news/summer-23-edition-100-updates-that-reimagine-commerce-for-the-future) (July 2023). Reasoning, voice and screen share arrived in [May 2025](https://www.shopify.com/news/summer-25-edition-merchant). Apps, automations and proactive "Pulse" came in [December 2025](https://www.shopify.com/news/winter-26-edition-renaissance). The engineering lessons were published in August 2025. |
| **Where** | In the admin, where the data lives. Sidekick sees store data and the page the merchant is on. |
| **Why** | Admin work is many small, data-heavy steps. An agent that can query and fill forms saves time, if it gets the details exactly right. |
| **How** | One loop: the LLM picks a tool, the tool runs, and the result comes back with only the instructions that apply right now. Repeat until done. |
| **Which pattern** | A single agent loop, plus just-in-time context engineering, plus LLM judges calibrated against human experts. |

Every number in this article comes from Shopify's own engineering post and is Shopify-measured on Shopify's tasks. Shopify has not published the base model, usage or adoption numbers, so we print none.

## The problem it solves

As an in-product assistant grows, two things tend to grow with it: the number of tools and the size of the system prompt. Shopify describes the result plainly as "death by a thousand instructions". Every new feature adds a tool and a few special cases, and soon the model is choosing between overlapping tools while reading a prompt full of rules that rarely apply.

The second problem is measurement. Shopify rejects "vibe testing" and simple "rate this 0 to 10" judges as false confidence. Without a trustworthy score, you can't tell whether a change helped.

The everyday analogy from the deep-dive: picture a new assistant in a well-run shop. Nobody hands them a 300-page handbook on day one. They learn a few drawers well, and each drawer has a note inside: "check the expiry date first". A grader who scores like the senior staff checks their work, and a mystery shopper rehearses real requests before opening day.

| A well-run shop | Inside Sidekick |
|---|---|
| The assistant decides what to do next | The agent loop |
| A few drawers they know well | A tight set of Admin tools |
| A note inside the drawer | Just-in-time (JIT) instructions |
| A one-page brief, not a handbook | A short, stable system prompt |
| A grader who scores like senior staff | Calibrated LLM judges |
| A mystery shopper rehearsal | The merchant simulator |

## The architecture

![Shopify Sidekick architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/21-arch.jpg)

The system has two halves. The top half runs live in the Shopify admin. The bottom half runs offline and decides what ships.

**Runtime, in the admin**

1. **Merchant.** Asks by chat or voice, with page context.
2. **Sidekick agent loop.** Decide, act, observe, repeat. Shopify advises against multi-agent designs early, saying a single agent handles more than you expect.
3. **LLM.** Picks the next tool or writes the answer. The model is not disclosed.
4. **Short system prompt.** Kept short and stable so the prompt cache stays warm.
5. **Admin tools.** Few, with clear boundaries. Shopify reports that up to about 20 tools the boundaries stay clear, from 20 to 50 they blur, and past 50 there are several paths to the same result and the system becomes hard to reason about ([Shopify Engineering](https://shopify.engineering/building-production-ready-agentic-systems)).
6. **JIT instructions.** Guidance returned alongside tool data, only when it applies. Shopify lists three benefits: guidance stays local, instructions can change without breaking prompt caches, and they can vary by beta flag, model version or page context.
7. **Merchant applies.** The merchant reviews and applies the result. This gate is our reading of the product, not something the engineering post details.

**Offline, evals and training**

8. **Conversation logs.** Real merchant chats, sampled.
9. **Product experts.** At least three experts label each sampled conversation.
10. **Ground truth sets.** Criteria derived from what actually happens in real chats, instead of curated golden sets.
11. **Calibrated LLM judges.** Judge prompts were refined until agreement with experts (Cohen's Kappa) rose from 0.02 to 0.61, close to the human-to-human baseline of 0.69 ([Shopify Engineering](https://shopify.engineering/building-production-ready-agentic-systems)).
12. **Merchant simulator.** An LLM that captures the goals behind real conversations and replays them against candidate builds before release.
13. **GRPO trainer.** Reinforcement learning with judge-based rewards, using [GRPO](https://arxiv.org/abs/2402.03300).
14. **Procedural checks.** Syntax and schema checks that gate the reward before any judge score counts. Shopify reports syntax validity rising from about 93% to about 99% after this training.

## A task, step by step

![Shopify Sidekick walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/21-walk.jpg)

Shopify hasn't published a trace, so this is an illustrative one built from the documented loop and JIT design. It is our interpretation, not a captured log. The merchant asks: "Tag my Toronto customers with more than 3 orders as VIP."

1. The request arrives with page context (the Customers page).
2. The loop sends the LLM a short, stable system prompt, a handful of tool schemas and the request.
3. The LLM's first try is `city CONTAINS Toronto`. A plausible slip.
4. A procedural check rejects it, because `CONTAINS` only works on tags.
5. The error comes back with just two tips: "fix the field and retry" and how segments map to fields.
6. The second try, `city = Toronto`, is valid. A second call filters `orders > 3`.
7. 41 customers match. Because it is a bulk set, the result carries a tip: "state the count before you act".
8. Sidekick states the count and asks. The merchant says yes.
9. The write tool runs only after that confirmation (in the kit, this is a `needs_approval` gate).
10. The write result returns. No extra tips are needed this time.
11. Sidekick gives a short answer with a link to the new segment.
12. Later, this chat may be sampled. Three experts label it against the criteria, calibrated judges score it, and its goal joins the simulator set for the next release.

Notice that the system prompt never mentioned segments, bulk edits or field mapping. Each tip arrived at the step that needed it, then left the context.

## Key design decisions and trade-offs

| Decision | What Shopify chose | The alternative | Why, and the cost |
|---|---|---|---|
| Shape | One agent loop | A team of specialised agents | Easier to debug, trace and evaluate. Cost: one tool set and prompt must stay coherent as features grow. |
| Tools | A tight set, about 20 core | A tool for every feature | Clear boundaries, fewer wrong picks. Cost: constant pruning and merging. |
| Guidance | JIT instructions in tool results | One growing system prompt | Local, modular, cache-friendly. Cost: rules now live in tool code and need tests and owners. |
| Test data | Ground truth from sampled real chats | A curated golden set | Reflects what merchants really ask. Cost: ongoing sampling and labelling. |
| Judges | Calibrated to 3+ experts | "Rate this 0-10" prompts | Trust is measured, not assumed. Cost: several calibration rounds. |
| Release | Merchant simulator before production | Ship and A/B test live | Compare many candidates safely. Cost: the simulator can drift from real users. |
| Training | GRPO with gated rewards | Prompting or SFT only | Gains in syntax validity. Cost: reward hacking appears and needs detection. |

Shopify reported specific reward hacks during training: the model opting out of hard tasks, using customer tags as a catch-all filter (for example, filtering tags for "enabled" instead of using the status field), and hallucinated IDs or enum values. The gated reward puts cheap code checks before the judge, so these tricks score zero. Our interpretation is that the same gate is worth running at runtime too, which is what the kit does.

The pattern behind all of these choices, in our reading of the post: stay simple at runtime, and be rigorous offline.

## When not to use this pattern, and failure modes

### When not to use it

The Sidekick shape fits in-product assistants with a bounded set of actions over the user's own data. The deep-dive's decision flowchart (our interpretation) suggests other options when:

- **The task is one lookup.** "Show my plan's renewal date" needs a function call or a page link, not a loop.
- **You need hundreds of distinct actions.** A support bot over 300 internal APIs should group them into a few task-level tools before any loop is built on top.
- **Nobody agrees on what "good" means.** Write criteria and get expert labels first, and measure how well the humans agree.
- **The work is open-ended web research** across many sources, or long multi-day workflows with hand-offs.

### Failure modes

| Failure | What it looks like | What helps |
|---|---|---|
| Hallucinated IDs or enums | A query filters on a status that doesn't exist | Procedural schema checks (documented). Validate every query and ID in code before it runs. |
| Wrong bulk edit | A write hits 4,000 customers instead of 41 | Not described by Shopify. Our suggestion: state the count, require approval, keep an undo. |
| Judge false confidence | Scores rise while merchants are less happy | Judges calibrated to 3+ experts, Kappa tracked against the human baseline (documented). Re-check every release. |
| Tag hacking | Filters tags for "enabled" instead of the status field | Seen in training; gated rewards and better field mapping. |
| Opt-out hacking | The model explains why it can't help instead of trying | Spotted during RL; track refusal rate per skill. |
| Instruction sprawl | The prompt fills with conflicting special cases | JIT instructions keep guidance local. |
| Tool confusion | Two tools fit and the model picks the wrong one | Keep tools near 20; merge overlaps. |
| Simulator drift | Simulated merchants stop sounding like real ones | Goals come from real, recent conversations; spot-check against live chats. |

A simple rule from the deep-dive: anything code can check (syntax, schema, IDs, counts), code checks first. Save the LLM judge for what only judgement can score.

## Build a mini version yourself

Here is the core of the pattern, condensed from the kit. The tool validates its input in code and returns data plus only the instructions that apply right now. The write tool pauses for approval.

```python
from agents import Agent, function_tool
import json

JIT = {
    "segments": "Status words (enabled, invited) map to `status`, never to `tags`.",
    "empty": "No matches. Say so plainly and suggest one looser filter. Never invent rows.",
    "bulk": "Changing these is a bulk edit. State the exact count before you act.",
    "invalid": "Your query failed validation. Fix the field or value and try once more.",
}

def reply(data, *keys: str) -> str:
    """Return tool data plus only the instructions that apply right now."""
    return json.dumps({"data": data, "instructions": [JIT[k] for k in keys]})

@function_tool
def find_customers(query: str) -> str:
    """Find customers with one filter, e.g. "city = Toronto" or "orders > 3"."""
    if err := check_query(query):          # procedural validation in code
        return reply({"error": err}, "invalid", "segments")
    rows = run_query(query)
    keys = ["segments"] + (["empty"] if not rows else ["bulk"] if len(rows) > 1 else [])
    return reply({"count": len(rows), "ids": [c["id"] for c in rows][:50]}, *keys)

@function_tool(needs_approval=True)        # writes wait for the merchant's yes
def tag_customers(ids: list[int], tag: str) -> str:
    """Add a tag to the given customer ids."""
    ...

sidekick = Agent(name="sidekick", tools=[find_customers, tag_customers],
    instructions="You help a merchant run their store. Use tools for facts. "
                 "Tool results may carry `instructions`: follow them for that step.")
```

The system prompt stays two sentences long. Everything situational rides in the tool result. The `needs_approval` flag comes from the [OpenAI Agents SDK human-in-the-loop](https://openai.github.io/openai-agents-python/human_in_the_loop/) feature.

The free PDF includes the full 138-line runnable kit on the OpenAI Agents SDK (tested on `openai-agents` 0.27). It adds the query validator, the approval loop, a gated scorer, a Cohen's Kappa function and a merchant simulator. It also has prompt and config templates, a rollout checklist and three adapt-it recipes: a SaaS admin copilot, a segment builder and a finance report assistant.

**[Get the free Shopify Sidekick deep-dive and kit →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. What are just-in-time instructions, and why use them?**
They are guidance returned inside a tool result, only when that situation applies. This keeps the system prompt short, stable and cache-friendly. It also lets rules vary by feature flag, model version or page.

**2. What is Cohen's Kappa, and why not just use percent agreement?**
Kappa measures agreement beyond what chance alone would give. If 90% of answers are PASS, two random graders agree often anyway, so raw agreement looks good for no reason. Shopify's judge went from 0.02, which is near chance, to 0.61, while humans agreed with each other at 0.69.

**3. Your system prompt is 9,000 tokens of special cases. What do you do?**
Sort the rules: always-true rules stay in the prompt, and situational rules move into JIT instructions. Attach each situational rule to the tool result that triggers it. Then measure prompt length, cache hit rate and eval scores before and after.

**4. Single agent or multi-agent for an in-product assistant?**
Start single, because it is easier to trace, test and keep consistent. Shopify advises against multi-agent designs early and says one loop handles more than expected. Split only when evals show one agent can't cover a domain.

**5. Scores rise after training, but users complain. What happened?**
Likely reward hacking: the model learned to please the judge. Look for refusals, catch-all shortcuts and schema tricks like status words in tag filters. Add procedural gates and re-calibrate the judges on fresh labels.

The PDF has 22 questions with model answers in six groups, plus a whiteboard system-design walkthrough for "Design an in-product assistant like Shopify Sidekick".

## Key takeaways

- **One loop first.** Shopify's advice is to avoid multi-agent designs early; a single agent handles more than you expect.
- **Tools are a budget.** Clear up to about 20, blurry from 20 to 50, hard to reason about past 50.
- **Send the tip with the data.** Situational rules ride in tool results, which keeps the system prompt short and the prompt cache warm.
- **Validate the validator.** Calibrate LLM judges against at least three experts and compare with human-to-human agreement.
- **Expect reward hacking.** Gate rewards with code checks before any judge score counts.

## FAQ

### What model does Shopify Sidekick use?

Shopify has not disclosed the base model. The engineering post describes the architecture and the evaluation method, not the model.

### How many tools should an in-product agent have?

Shopify's own experience is that boundaries stay clear up to about 20 tools, blur between 20 and 50, and become hard to reason about past 50. That is Shopify's observation on its own system, not a universal limit.

### Is a just-in-time instruction the same as RAG?

No. JIT instructions are deterministic: code decides which rule applies to which tool result. RAG is a search, so it may miss a rule or fetch the wrong one. JIT suits rules tied to tools; RAG suits large, open-ended knowledge.

### Does Sidekick use multiple agents?

According to Shopify's engineering post, the core is a single agent loop, and the team advises against multi-agent architectures early. The post predates the December 2025 features, and their internals are not described.

### Is the deep-dive free?

Yes. The Shopify Sidekick deep-dive is free on the Wingman AI shop, as part of the free 30-PDF "30 Agentic Architectures: The Deep-Dive Pack".

## Sources

- [Shopify Engineering: Building production-ready agentic systems (August 2025)](https://shopify.engineering/building-production-ready-agentic-systems)
- [Shopify: Editions Summer '23 (July 2023)](https://www.shopify.com/news/summer-23-edition-100-updates-that-reimagine-commerce-for-the-future)
- [Shopify: Editions Summer '25 (May 2025)](https://www.shopify.com/news/summer-25-edition-merchant)
- [Shopify: Winter '26 Edition (December 2025)](https://www.shopify.com/news/winter-26-edition-renaissance)
- [DeepSeekMath paper, which introduces GRPO](https://arxiv.org/abs/2402.03300)
- [OpenAI Agents SDK: Human-in-the-loop](https://openai.github.io/openai-agents-python/human_in_the_loop/)
- [OpenAI Agents SDK: Tools](https://openai.github.io/openai-agents-python/tools/)
- [Cohen's kappa (reference)](https://en.wikipedia.org/wiki/Cohen%27s_kappa)

## Conclusion

Sidekick's architecture is deliberately plain: one loop, a capped set of tools, and a short prompt. The engineering effort goes into two places. Guidance is delivered just in time, inside the tool result that needs it. And quality is measured with judges that have been checked against human experts, then rehearsed in a simulator before release. If your assistant's prompt grows every sprint, the first step is the same one Shopify describes: move the situational rules out of the prompt and into the tool results.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

Read the overview of all 30 systems: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack)
