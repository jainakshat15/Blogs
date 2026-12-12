# How Manus Works: Inside the Cache-First Context Engineering of a General-Purpose Agent

![How Manus works: one agent loop, engineered around the KV-cache](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/27-cover.jpg)

## Introduction

Manus is a general-purpose agent. You give it a goal, such as "compare these suppliers and build a slide deck", and it browses, runs code and writes files inside a cloud virtual machine, then hands you the deliverable. It was built by Butterfly Effect, a Singapore-based startup, and Meta agreed to acquire it in December 2025, [reportedly for about $2B](https://techcrunch.com/2025/12/29/meta-just-bought-manus-an-ai-startup-everyone-has-been-talking-about) (a Wall Street Journal figure; terms were not published).

The reason Manus is in our pack is not the product. It is an engineering post the team published in July 2025, [Context Engineering for AI Agents](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus), which is unusually concrete about how to lay out a long agent's context so it stays cheap, fast and on track. The core is a single agent loop. What Manus changed is everything around how that loop's context is built.

If you have an agent built on the OpenAI Agents SDK or LangGraph that runs for dozens of tool calls and costs more than you expected, these rules apply directly.

**[Get the free Manus deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Manus at a glance

| Question | Answer |
|---|---|
| **What** | A general agent with its own computer. It browses, runs code and writes files in a cloud VM, then hands back the deliverable. |
| **Who** | Butterfly Effect, a Singapore-based startup, now part of Meta. Users are knowledge workers, not only developers. |
| **When** | Press dates the launch to spring 2025. The context-engineering post came on 18 Jul 2025 and Manus 1.5 on 16 Oct 2025. The Meta deal was reported on 29 Dec 2025. |
| **Where** | Manus says a dedicated cloud virtual machine runs behind every session, with a browser, a shell and a file system the agent controls. |
| **Why** | Long tasks are mostly re-reading. A typical task takes about 50 tool calls, and input outweighs output about 100 to 1. Without care, every step re-pays for the whole history and the goal drifts. |
| **How** | One loop, with context built for the cache: a stable prefix, an append-only log, tools masked instead of removed, files as memory, and a todo.md the agent keeps rewriting. |
| **Which pattern** | Context engineering (KV-cache-first layout, restorable compression, recitation) on top of a single agent loop. |

The three architecture numbers come from the [Manus post](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus): **about 50 tool calls** per typical task, an average **100:1 input-to-output** token ratio, and cached input that is **10x cheaper** in their example ($0.30 versus $3 per million tokens on Claude Sonnet). Manus has not said which base models it uses, so we don't name any.

## The problem it solves

A 50-step agent sends its whole growing history to the model on every step, so at a 100:1 ratio most of the budget goes to re-reading its own past. Cost and latency climb, and the original goal gets buried in the middle of a long context.

The deep-dive's analogy: **it works like a chef on a long shift.** A chef cooking a 50-step banquet doesn't memorise everything:

- The **recipe binder stays open at the same pages**, so there is no need to re-read the basics for every order. In Manus, that is the stable prefix and the KV-cache: the same prompt and tools on every call, so they stay cached.
- The **prep list on the wall** gets ticked off and is always in view. That is the todo.md file, rewritten each step so the plan sits at the end of the context.
- Prepared food goes into **labelled tubs in the fridge**. The counter stays clear and the label says where things are. That is the file system as memory: drop the page, keep the URL.
- **Every knife stays on the strip**, with guards on the ones not needed for this stage. That is "mask, don't remove": all tools stay defined, and a state machine blocks some.
- **Order tickets are spiked in sequence** and never rewritten. That is the append-only context.
- **The burnt pan stays on the side** as a reminder. Errors stay in context, so the model changes approach.

## The architecture

![Manus architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/27-arch.jpg)

An inner loop (model, tool mask, tools, observation) sits inside a context designed for the KV-cache and a VM the agent controls. The layout is our interpretation of the Manus post.

| # | Component | What it does |
|---|---|---|
| 1 | You | Give the goal and any files. |
| 2 | Manus app | Chat, a live view of the agent working, and deliverables. |
| 3 | Stable prefix | The system prompt plus every tool definition, never edited. |
| 4 | Append-only context | Every action, result and error, in order. History only grows. |
| 5 | todo.md recitation | The plan, rewritten and placed at the tail of the context. |
| 6 | Serializer | Stable, deterministic JSON, with small controlled variations. |
| 7 | KV-cache | Reuses the model's work on the unchanged prefix. |
| 8 | Agent loop | One action, one observation, repeat. |
| 9 | Agent LLM | Picks the next call. Manus has not named the model. |
| 10 | Tool mask | A context-aware state machine that limits which tools can be chosen. |
| 11 | Response prefill | Sets the mode: Auto, Required or Specified. |
| 12 | Name prefixes | Tool names like `browser_` and `shell_`, so whole groups can be masked. |
| 13 | Tools | Browse, run, read and write. |
| 14 | File system | Unlimited, persistent memory the agent reads and writes itself. |
| 15 | Restorable compression | Drop content, keep a pointer to it. |
| 16 | Wide Research | Parallel subagents, each a full general-purpose Manus instance. |
| 17 | Cloud sandbox VM | A dedicated machine per session. |

Manus's post describes six lessons, and they map onto these parts:

1. **Design around the KV-cache.** Manus calls the cache hit rate "the single most important metric" for a production agent. Keep the prompt prefix stable (no second-precise timestamp at the top), keep the context append-only, and serialize deterministically, because some JSON libraries reorder keys. One changed token early in the prompt invalidates everything after it.
2. **Mask, don't remove.** Adding or removing tools mid-task breaks the cache, because tool definitions sit near the front, and confuses the model when older steps mention a tool that has vanished. Manus keeps every tool defined and masks token logits instead.
3. **Use the file system as context.** Compression is restorable: drop a web page but keep its URL, drop a document but keep its sandbox path.
4. **Recite the plan.** On complex tasks Manus creates a todo.md and rewrites it step by step. Each rewrite puts the goals at the end of the context.
5. **Keep the wrong stuff in.** Failed actions and stack traces stay in context, so the model can change approach.
6. **Don't get few-shotted.** Near-identical history pulls the agent into a rut (Manus's example is a batch of 20 résumés). The fix is controlled variation in templates and order. Our interpretation: vary only the appended tail, never the cached prefix.

For breadth, [Wide Research](https://manus.im/blog/introducing-wide-research) fans out to parallel subagents, each one a full general-purpose Manus instance rather than a specialist role.

## A task, step by step

![Manus walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/27-walk.jpg)

The task: **"Compare three note-taking apps on price and sync, and write a report."** This is an illustrative trace built from the behaviour Manus describes (our interpretation), not a captured log.

1. Your message is appended after the stable prefix: the same prompt and tool list as always.
2. The state machine reads the context. No plan exists yet, so only `file_` tools are allowed.
3. Decoding is constrained. The reply is prefilled up to `{"name": "file_`, so nothing else can be chosen.
4. The model writes a todo.md checklist: one line per app, then "write report".
5. A plan now exists, so `browser_` tools are unmasked. The agent opens the first app's pricing page.
6. The 20,000-character page is saved to a file in the sandbox, such as `obs/page-3f2a.txt`.
7. The context keeps only the URL, the path and a short head. This is restorable compression.
8. todo.md is rewritten with item 1 checked off, so the plan sits at the very end of the context.
9. After all three apps, the agent runs `python table.py` to build the comparison table.
10. The script fails with `KeyError: 'price'`. The full trace stays in context.
11. The model reads the trace, fixes the key name and re-runs. The script exits cleanly.
12. It writes the report from the table and the saved pages, citing each URL.
13. A final todo.md rewrite marks every item done.
14. With no more tool calls, the turn ends (about a dozen calls here; Manus says a typical task uses about 50).
15. You get the report file and a short summary.

Nothing in the context was edited or deleted. The plan moved forward by being rewritten at the end, and big pages moved out to files, so the cached prefix stayed valid throughout.

## Key design decisions and trade-offs

- **Context engineering on frontier models, not training an agent model.** Manus says this ships improvements in hours, not weeks, and benefits from model progress. The cost: the team says it rebuilt its agent framework four times, a process it calls "Stochastic Graduate Descent".
- **One loop per task, parallel full instances for breadth.** Each Wide Research subagent is a general Manus instance, not a fixed role like "manager" or "coder". There are no specialist prompts, and coordination lives in the fan-out.
- **Stable prefix, append-only, deterministic.** This gives a high cache hit rate and much cheaper input. The cost is that nothing per-task or time-specific can sit at the top, and edits become appends.
- **Mask logits instead of loading tools on demand.** No cache breaks and no dangling tool references. It needs prefill or decoder control, and good name prefixes.
- **Files and restorable pointers instead of summaries.** Nothing is lost for good. The cost is extra read calls and a sandbox that persists for the whole task.
- **Recite todo.md at the tail.** A plain-language fix for goal drift, at the cost of a few hundred tokens per rewrite. Our interpretation: that is cheap next to a run that wanders.

Manus 1.5, released in October 2025, was described by the company as a re-architected engine that cut average task time from about 15 minutes (April 2025) to under 4 ([Manus](https://www.manus.im/blog/manus-1.5-release)). These are Manus's own figures.

## When not to use this pattern, and failure modes

### When not to use it

These context rules pay off on long, input-heavy runs. On a three-call task they barely matter. Poor fits:

- Short Q&A or a single lookup. It is overkill.
- Fixed pipelines where the steps never change.
- Anything moving money or sending email without supervision.
- Hosted APIs where you cannot control caching at all.

Good fits are research packs, data work, batch reviews of many similar items (fan out) and building a small tool in a sandbox.

### Failure modes

| Failure | What it looks like | What to add in your build |
|---|---|---|
| Prompt injection from the web | A page tells the agent to upload files or run a script. | No secrets in the sandbox; approval for uploads, emails and payments. Manus's post doesn't detail its injection defences. |
| Runaway cost | A 50-call task quietly becomes 300 calls. | Turn and token budgets per task; alerts on outliers. |
| Cache invalidation | Costs jump after a "harmless" prompt tweak. | Log cached tokens; a CI test that fails if the prefix changes. |
| Goal drift | At step 40 it polishes a detail nobody asked for. | Make the plan file mandatory before other tools unlock. |
| Few-shot rut | Item 15 of 20 gets the same verdict as item 14. | Vary templates; for big batches, fan out to fresh instances. |

## Build a mini version yourself

True logit masking needs decoder access or prefill support. With a closed API, the kit uses a stand-in (our interpretation, not Manus's method): a tool input guardrail in the OpenAI Agents SDK that rejects calls from masked groups, plus a helper that stashes big observations to files. Condensed:

```python
import hashlib, json
from dataclasses import dataclass
from pathlib import Path
from agents import ToolGuardrailFunctionOutput, tool_input_guardrail

BOX = Path("workspace").resolve()            # the sandbox folder
KEEP = 1_500                                  # chars of any observation kept in context
MASKS = {"plan": ("file_",), "act": ("file_", "browser_", "shell_")}

@dataclass
class Box:                                    # the harness's own state machine
    phase: str = "plan"                       # writing todo.md flips it to "act"

@tool_input_guardrail
def mask(data) -> ToolGuardrailFunctionOutput:
    box: Box = data.context.context
    if data.context.tool_name.startswith(MASKS[box.phase]):
        return ToolGuardrailFunctionOutput.allow()
    return ToolGuardrailFunctionOutput.reject_content(
        f"{data.context.tool_name} is masked in phase '{box.phase}'. Write todo.md first.")

def stash(kind: str, key: str, text: str) -> str:
    """Restorable compression: big output goes to a file; context keeps a pointer."""
    if len(text) <= KEEP:
        return text
    f = BOX / "obs" / f"{kind}-{hashlib.sha1(key.encode()).hexdigest()[:8]}.txt"
    f.parent.mkdir(exist_ok=True); f.write_text(text)
    return json.dumps({"source": key, "saved_to": str(f.relative_to(BOX)),
                       "chars": len(text), "head": text[:KEEP]}, sort_keys=True)

def keep_error(_ctx, err: Exception) -> str:  # the model sees the real exception
    return f"ERROR {type(err).__name__}: {err}"
```

The full 134-line runnable kit adds the grouped tools, a fixed tool list, a stable prefix, a hook that prints the cache hit rate on every model call, and an approval gate for risky shell commands. The PDF also has a prefix template, a sample `todo.md`, a test that fails CI if the prefix changes, a checklist and three adapt-it recipes.

**[Get the free Manus deep-dive with the full kit →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. What is the KV-cache, and why does it matter so much for agents?**
The KV-cache stores the model's work on a prompt prefix so a repeated prefix isn't recomputed. Agents resend a long, growing history every step, and Manus sees about 100 input tokens per output token. So the hit rate drives cost and latency: cached input was 10x cheaper in Manus's example.

**2. Why does Manus mask tools instead of removing them?**
Tool definitions sit near the front of the prompt, so changing them invalidates the cache for everything after. Old steps may also reference a removed tool, which confuses the model. A state machine constrains decoding instead, using response prefill and tool name prefixes.

**3. Your agent's cost per task doubled after a release. Where do you look?**
Start with the cached-token share per call, to see whether something started changing at the front of the prompt. Common culprits are a timestamp, a reordered JSON key or a tool added mid-task. Then check calls per task, to see whether the agent is looping or drifting from its plan.

**4. In a batch of 20 similar items, quality drops in the last few. What happened?**
Likely a few-shot rut: the model is copying its own repeated pattern from the history. Add controlled variation in templates and order, in the appended tail only. Or split the batch across fresh instances, the way Wide Research does.

The PDF has 22 questions with model answers across fundamentals, design, trade-offs, scaling and cost, safety and behavioural rounds, plus a whiteboard walkthrough for "Design a general-purpose agent like Manus".

## Key takeaways

- **Agents mostly re-read.** At 100:1 input to output, the cache hit rate is the number to watch.
- **Keep the front still.** Stable prefix, fixed tools, append-only history, sorted keys.
- **Mask, don't remove.** Narrow the choice by state; never churn the tool list mid-task.
- **Files are memory.** Compress only in ways you can undo, by keeping the URL or path.
- **Recite the plan.** A todo.md rewritten each step keeps goals in view.
- **Let errors teach.** Keep traces in context, and vary repetitive history.

## FAQ

### Which model does Manus use?

Manus has not officially stated which base models it uses. Its post quotes Claude Sonnet prices to illustrate cached versus uncached input, but that is a pricing example, not a statement of its model stack.

### Does this only work if I host my own model?

No. The cache-friendly layout (stable prefix, append-only history, deterministic serialization) helps with hosted APIs that offer prompt caching. True logit masking and response prefill need a model and server that let you write the start of the reply. With closed APIs, use tool-choice options or a guardrail, as the kit does.

### Did the architecture change after the Meta acquisition?

Any post-deal architecture changes are not public. The deep-dive is based on Manus's own posts from 2025.

### Is the deep-dive free?

Yes. It is free on the Wingman AI shop as part of the 30-PDF 30 Agentic Architectures pack.

## Sources

- [Manus: Context Engineering for AI Agents: Lessons from Building Manus (18 Jul 2025)](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)
- [Manus: Introducing Wide Research (31 Jul 2025)](https://manus.im/blog/introducing-wide-research)
- [Manus: Introducing Manus 1.5 (16 Oct 2025)](https://www.manus.im/blog/manus-1.5-release)
- [OpenAI Agents SDK: Guardrails](https://openai.github.io/openai-agents-python/guardrails/)
- [OpenAI Agents SDK: Human-in-the-loop](https://openai.github.io/openai-agents-python/human_in_the_loop/)
- [TechCrunch: Meta just bought Manus (29 Dec 2025)](https://techcrunch.com/2025/12/29/meta-just-bought-manus-an-ai-startup-everyone-has-been-talking-about) (reported)
- [The Batch, DeepLearning.AI: Meta strikes a deal to acquire Manus](https://www.deeplearning.ai/the-batch/meta-strikes-a-deal-to-acquire-manus-a-singapore-based-agentic-ai-startup-with-chinese-origins) (reported)

## Conclusion

Manus shows that a single agent loop can carry a general-purpose product if its context is treated as a data structure you design, not a chat log you accumulate. The six lessons are cheap to adopt: keep the front of the prompt still, never churn the tool list, move bulk to files with a way back, keep the plan at the tail, and let errors stay visible. A good first step is to log the cache hit rate of your longest-running agent for a week and fix whatever changes at the front of its prompt.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

For the patterns shared across all 30 systems, read our overview: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack).
