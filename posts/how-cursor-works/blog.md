# How Cursor (Now Grok Build) Works: Inside the Editor Agent Trained in Its Own Harness

![How Cursor (now Grok Build) works: an agent loop with a model and code search trained inside the same harness](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/04-cover.jpg)

## Introduction

Cursor (now Grok Build) is an AI code editor, built on VS Code, with an agent that searches your code, edits files, runs commands and checks its work. It also has tab completion and a PR reviewer called Bugbot. Anysphere, the company behind Cursor, was acquired by SpaceX in 2026. The acquisition completed on 14 August 2026, and on 30 November 2026 the product was renamed Grok Build.

The name changed, but the engineering lesson is the same. Most teams building an agent pick a model and an off-the-shelf search, then write prompts. Cursor went further: it trains its own agent model and its own code-search embeddings inside the exact tools the agent uses in production. The deep-dive calls this model and harness co-design.

You probably won't train your own model. But the cheaper half of the pattern (log what your agent searches and uses, improve retrieval from that, checkpoint every edit) fits many teams.

**[Get the free Cursor (now Grok Build) deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Cursor (now Grok Build) at a glance

| Question | Answer |
|---|---|
| **What** | A code editor built on VS Code, with an agent that searches, edits, runs commands and checks its work, plus tab completion and PR review (Bugbot). |
| **Who** | Built by Anysphere, now part of SpaceX. Used by individual developers and companies. |
| **When** | Cursor 1.0 in June 2025, its own agent model (Composer) with 2.0 in October 2025, an agent-first Cursor 3 in April 2026, renamed Grok Build on 30 Nov 2026. |
| **Where** | Locally in your repo or a git worktree, in cloud VMs that can pause, fork and resume, or on self-hosted machines where only the tools run. |
| **Why** | An agent is only as good as what it finds and how well it uses its tools. A general model doesn't know your tools. |
| **How** | One loop, with a model and search tuned for it. The harness finds code by meaning and by text, a model trained in that harness edits and runs commands, and checkpoints make every edit undoable. |
| **Which pattern** | Single agent loop, retrieval with learned embeddings, coordinator-workers (Projects) and context engineering (rules files, self-summarisation). |

Every performance number Cursor publishes comes from its own tests, so treat them as vendor-reported. On its blog, Cursor reports **12.5% higher offline search accuracy** with its own embedding model ([Cursor](https://cursor.com/blog/semsearch)), **50% less compaction error** when the model summarises its own context ([Cursor](https://cursor.com/blog/self-summarization)), a median time to first search of **525 ms** when reusing a teammate's index, down from 7.87 s ([Cursor](https://cursor.com/blog/secure-codebase-indexing)), and **50M+ cloud-agent actions a day** on Temporal workflows as of June 2026 ([Cursor](https://cursor.com/blog/cloud-agent-lessons)).

## The problem it solves

A strong general model plugged into an editor still wastes steps. It doesn't know which search tool works best for which question, it reads files it doesn't need, and generic embeddings rank code that *looks* similar rather than code that is *useful* for the next step. In a large repo, poor retrieval means wrong edits.

The deep-dive's analogy: **a sous-chef trained in your own kitchen.** A talented chef from another restaurant still wastes time asking where the knives are and which jar holds the good salt. A sous-chef trained in your kitchen knows the layout and works fast, and you still taste each plate before it goes out.

| A sous-chef in your kitchen | Inside Cursor |
|---|---|
| Trained on your stations, not just cooking | Composer, RL-trained in the same tools it uses in production |
| Knows which jar holds what | Learned code search, with embeddings trained on what agents found useful |
| House rules on the wall | Rules files and AGENTS.md, loaded always, by file glob or when relevant |
| Photos of each stage | Checkpoints of edits, separate from git |
| A head chef running several cooks | The Projects coordinator, delegating to many agents |
| You taste before it's served | Diff review and Bugbot |

The insight: don't just plug a smart model into your tools. Tune, or at least evaluate, the model and the search inside the exact harness they will run in, using traces of your own agent.

## The architecture

![Cursor (now Grok Build) architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/04-arch.jpg)

An inner loop (model, run policy, tools, results) sits inside a harness fed by rules and a learned code index. Traces of past sessions train the search and the model. The tools run locally, in cloud VMs or on your own machines. The 17 components:

1. **You.** Prompt, steer, accept or reject.
2. **Surfaces.** The editor, the agents window, web and Slack.
3. **Agent harness.** Search, edit, run, check.
4. **Model choice.** Composer or a third-party frontier model, picked per task.
5. **Rules.** `.cursor/rules` files and AGENTS.md.
6. **Agent traces.** Past sessions, used as training data.
7. **Codebase index.** Files split into chunks, embedded, and kept in sync with a Merkle tree.
8. **Search tools.** Search by meaning, and exact grep.
9. **Checkpoints.** Snapshots of edits for undo, separate from git.
10. **Edit and terminal.** Apply edits and run commands.
11. **Run mode and hooks.** An allowlist, a sandbox and your own scripts.
12. **Local.** Your repo or a git worktree.
13. **Cloud VM.** One per agent; can pause, fork and resume.
14. **Temporal.** Durable execution for cloud runs.
15. **Self-hosted.** Your machines run the tools.
16. **Projects coordinator.** Directs many agents.
17. **Diff review.** Accept per file; Bugbot reviews PRs.

The parts that make Cursor different:

- **Composer, its own model.** A mixture-of-experts model trained with reinforcement learning on real coding tasks, using the same tools the product has. Rewards favour efficient, parallel tool use. Composer 2 started from the open Kimi K2.5 model, added code-heavy pretraining, then RL in realistic Cursor sessions. It is also trained to summarise its own context. Cursor's own launch post said frontier models still scored higher on its benchmark.
- **Search learned from agent sessions.** An LLM looks at a session and ranks what should have been retrieved earlier, and the embeddings are trained to match. Semantic search is used with grep, not instead of it. One caveat from the deep-dive: Cursor's December 2026 docs describe a fast local grep and an Explore subagent, and how semantic search fits today isn't stated.
- **Index sync.** The client builds a Merkle tree of file hashes (with encrypted paths) to find what changed, re-chunks only those files, and caches embeddings by chunk content. A new user can reuse a teammate's index, and the client only sees results for code it already has.
- **Run policy.** Allowlisted commands auto-run. Since Cursor 1.7, other commands can run in a sandbox with workspace read/write and no internet. Hooks such as `beforeShellExecution`, `afterFileEdit` and `stop` are set in `hooks.json` at enterprise, team, project or user level.
- **Durable cloud agents.** Each cloud agent gets a VM that can hibernate between messages and be checkpointed, restored and forked. Cursor described an early home-grown scheduler as "a fragile setup" at one nine of reliability; moving to Temporal got it past two nines.
- **Projects.** A coordinator (beta, September 2026) plans and directs other agents but "doesn't write code itself". Agents share context files that sync across the machines they use.

## A task, step by step

![Cursor (now Grok Build) walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/04-walk.jpg)

In the editor you type: *"Discount codes should be case-insensitive."* This is an illustrative trace built from Cursor's published behaviour (our interpretation), not a captured session.

**Phase 1: find**

1. Your message arrives with the open file and your chosen model (here Composer).
2. The harness adds rules: an "Always" rule, and a `billing/**` rule whose glob matches.
3. Rules, your message and the tool list go to the model.
4. The model runs two searches at once: semantic ("where are discount codes checked?") and grep for `discount_code`.
5. The top chunks from `billing/discounts.py` and its tests come back.

**Phase 2: change**

6. It reads both files in full before touching anything.
7. Before the edit, the file is checkpointed so you can restore it later.
8. It lower-cases codes on input and on lookup, and a fast apply step writes the change.
9. An `afterFileEdit` hook you set up runs the formatter.
10. `pytest` is on your allowlist, so it runs without asking.
11. It runs in the sandbox, with workspace access only and no internet. One test fails.

**Phase 3: verify and hand back**

12. An old test expected `"SAVE10"` and `"save10"` to differ.
13. The model updates the test to the new rule and re-runs the suite. Green.
14. You see the diff per file and accept it, or reject parts.
15. If you change your mind, restore the checkpoint and the chat stays. Otherwise, commit and Bugbot reviews the PR.

Notice the shape: two searches at once, then reads, then edits. That is the behaviour Cursor says it rewarded when training Composer.

## Key design decisions and trade-offs

- **Train its own model, inside the harness.** Faster, cheaper and tuned to its tools. The cost is a whole training stack (Cursor cites PyTorch, Ray and hundreds of thousands of sandboxes), and frontier models may still score higher.
- **Learned embeddings plus grep.** Finds code by meaning in big repos. You need an index to sync and a model to train.
- **Allowlist, sandbox and hooks for commands.** Fewer prompts, still contained. Sandbox support varies by OS, and hooks are yours to maintain.
- **Local checkpoints separate from git.** Undo mid-task without polluting history. No help with remote side effects such as a database write.
- **Temporal for long cloud runs.** Cursor moved off a fragile home-grown scheduler. The cost is a new dependency and its programming model.
- **A coordinator that only plans.** Our interpretation: one planner keeps ownership of the plan clear while many agents spread the work. The cost is more tokens and more diffs to review.

The pattern behind all eight, in our reading of Cursor's engineering posts: tune the model and the search to the harness, not the other way round.

## When not to use this pattern, and how it fails

### When not to use it

- **Small repos.** In a 40-file service, grep finds everything in seconds. An index adds cost and staleness for no gain.
- **Too few sessions to learn from.** Without traces, there is nothing to train or tune.
- **No eval.** If you can't tell a better model from a worse one, training is guesswork.
- **Teams that can't store embeddings off-machine.**

Good fits are large codebases (or document sets) an agent searches daily, products with many sessions to learn from, interactive work where undo must be instant, and long jobs that must survive crashes. A 300-service migration, for example, suits durable cloud VMs, one coordinator and many reviewable PRs.

### Failure modes

| Failure | What the design does | What to add in your own build |
|---|---|---|
| Destructive auto-run command | Allowlist, sandbox with no internet, `beforeShellExecution` hooks | A tiny allowlist; block git push and deploys in a hook |
| Prompt injection from a file, page or MCP result | Sandboxed commands; cloud VMs with network and secret policies | Treat tool output as data; no secrets in reach |
| Supplier change (a model is withdrawn or terms change) | Own models next to third-party ones. Cursor faced this in 2026. | A router you control and evals you can re-run in a day |
| Plausible but wrong chunk | Grep runs alongside semantic search | Log which results were used; tune ranking on that |
| Parallel agents collide | Separate worktrees or VMs; a coordinator assigns work | One owner per file set; merge through PRs |

The supplier-change row is not hypothetical. According to OpenAI's post on its decision about Cursor, OpenAI announced a wind-down of model supply after the SpaceX acquisition, then a new deal on 2 December 2026. The rule of thumb from the PDF: never depend on one model you don't control. Own the harness, the router and the evals, and treat any model as a swappable part.

## Build a mini version yourself

The deep-dive's kit builds the cheap half of the pattern on the OpenAI Agents SDK: hybrid search, a hook that records which retrieved chunks the agent actually used, and a model router. Here is the core, condensed:

```python
import json
from agents import Agent, RunHooks, Runner, function_tool

SHOWN = {}                                    # chunk id -> query that surfaced it

@function_tool
def codebase_search(query: str, k: int = 5) -> str:
    """Find code by meaning. Returns top chunks."""
    top = rank(INDEX, embed(query))[:k]       # swap in a real embedding model
    SHOWN.update({cid: query for cid, _ in top})
    return "\n\n".join(f"## {cid}\n{body[:600]}" for cid, body in top)

class RetrievalTrace(RunHooks):              # which shown chunks were really used?
    def __init__(self): self.used = set()
    async def on_tool_end(self, context, agent, tool, result):
        if tool.name in ("read_file", "edit_file"):
            args = json.loads(getattr(context, "tool_arguments", None) or "{}")
            self.used.add(args.get("path", ""))
    def flush(self):                          # free training labels for your retriever
        with open(".agent-retrieval-traces.jsonl", "a") as log:
            for cid, q in SHOWN.items():
                used = cid.rsplit(":", 1)[0] in self.used
                log.write(json.dumps({"query": q, "chunk": cid, "used": used}) + "\n")

def pick_model(task):                         # the router you own
    return FRONTIER if len(task) > 300 or "refactor" in task else FAST

async def run_turn(task):
    agent = Agent(name="cursor-agent", model=pick_model(task),
                  tools=[codebase_search, grep, read_file, edit_file, terminal])
    trace = RetrievalTrace()
    result = await Runner.run(agent, task, max_turns=50, hooks=trace)
    trace.flush()
    return result
```

The full 140-line runnable kit adds a chunked index, exact grep, a checkpoint before every edit with a `/restore` command, and a terminal tool where allowlisted commands auto-run and everything else pauses for approval. The PDF also has templates for glob-scoped and always-on rules, `hooks.json` with a guard script, a `BUGBOT.md` review file, the trace format and a script that turns traces into training triples, plus a rollout checklist and three adapt-it recipes (a support answer finder, a data catalog guide and a runbook helper).

**[Get the free Cursor (now Grok Build) deep-dive with the full kit →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. What does "model–harness co-design" mean?**
The model is trained or tuned inside the same tools and loop it runs in. Cursor's Composer was RL-trained with the product's own tools and harness. So it learns the tools' quirks and wastes fewer steps.

**2. Why use semantic search and grep together?**
Semantic search finds code by meaning, such as "where are discounts checked?". Grep finds exact names and strings that embeddings blur. Cursor reports that the combination gives the best results.

**3. Train your own model or use a frontier model?**
Your own model is faster, cheaper and tuned to your tools, but needs data, infrastructure and evals. A frontier model gives the strongest reasoning today with no training cost but less control. Cursor does both and lets users choose per task.

**4. A model provider cuts you off with three months' notice. What then?**
With a router you own, swapping is a configuration change. Re-run your eval suite on the fallback and fix prompts where it drops. Keep at least two tested models at all times.

The PDF has 21 questions with model answers across fundamentals, design, trade-offs, scaling, safety and behavioural rounds, plus a whiteboard walkthrough for "Design the agent for an AI code editor".

## Key takeaways

- Cursor (now Grok Build) runs one agent loop, but trains its model and its code search inside that same harness.
- Its embeddings are trained on agent sessions: what the agent should have retrieved earlier becomes the label.
- Semantic search and grep work together. Neither replaces the other.
- Commands pass an allowlist, a sandbox and hooks. Local checkpoints make edits undoable but don't cover remote effects.
- Long cloud runs use durable workflows (Temporal) so they resume instead of restarting.
- Keep models behind a router you own. Cursor's own model supply changed in 2026.

## FAQ

### Is Cursor now called Grok Build?

Yes. SpaceX completed its acquisition of Anysphere, Cursor's maker, on 14 August 2026, and the product was renamed Grok Build on 30 November 2026. According to the announcement, the IDE and third-party models stay, and the agent harness also ships in a terminal app.

### Does Cursor use a vector index or grep?

Both. Cursor's posts describe its own embedding model used together with grep. Its December 2026 docs describe a fast local grep and an Explore subagent, and they don't say exactly how semantic search fits today.

### Can I copy this without training a model?

Yes, and the deep-dive recommends starting there. Log every chunk your agent is shown and which ones it actually opens or edits. After a few weeks you have labels to tune a reranker or embeddings. Train a model only with lots of traces and a solid eval.

### Is the deep-dive free?

Yes. The Cursor (now Grok Build) deep-dive is free on the Wingman AI shop as part of the free 30-PDF pack, 30 Agentic Architectures: The Deep-Dive Pack.

## Sources

- [Cursor: Composer (29 Oct 2025)](https://cursor.com/blog/composer)
- [Cursor: Composer 2 technical report (27 Mar 2026)](https://cursor.com/blog/composer-2-technical-report)
- [Cursor: Self-summarization (17 Mar 2026)](https://cursor.com/blog/self-summarization) (vendor-reported figures)
- [Cursor: Semantic search (6 Nov 2025)](https://cursor.com/blog/semsearch) (vendor-reported figures)
- [Cursor: Secure codebase indexing (27 Jan 2026)](https://cursor.com/blog/secure-codebase-indexing) (vendor-reported figures)
- [Cursor: Cloud agent lessons (2 Jun 2026)](https://cursor.com/blog/cloud-agent-lessons)
- [Cursor: Self-hosted machines (2 Sep 2026)](https://cursor.com/blog/self-hosted-machines)
- [Cursor: Projects (10 Sep 2026)](https://cursor.com/blog/projects)
- [Cursor changelog 1.7: hooks and sandboxed terminals](https://cursor.com/changelog/1-7)
- [Grok Build docs: Hooks](https://docs.grok.com/build/agents-window/hooks)
- [Cursor: Joining SpaceX (14 Aug 2026)](https://cursor.com/blog/joining-spacex)
- [OpenAI: Our decision on Cursor following its acquisition by SpaceX](https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/)
- [Grok news: Cursor is now Grok Build (30 Nov 2026)](https://grok.com/news/cursor-is-now-grok-build)

## Conclusion

Cursor (now Grok Build) shows what happens when an agent team treats the model, the search and the harness as one system. Most teams can't train a model, but every team can log what its agent searches and uses, combine exact and semantic search, checkpoint every edit and keep models swappable. Start with the traces. They are free, and they are the data everything else depends on.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

For what we found across all 30 systems, read the overview: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack).
