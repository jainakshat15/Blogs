# How Codex Works: Inside OpenAI's Stateless, Cache-Friendly Coding Agent Loop

![How Codex works: one stateless loop over an append-only transcript, with a sandboxed shell](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/02-cover.jpg)

## Introduction

Codex is OpenAI's coding agent. It runs in the terminal, in an IDE extension, in the Codex desktop app, in the cloud and in CI, and one harness powers all of them. You describe a task, and it reads code, runs commands, edits files and runs tests, then hands you a diff or a pull request. It can also review pull requests on GitHub.

What makes Codex useful to study is that OpenAI has written down how its loop works in unusual detail. In [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop) (23 Jan 2026), OpenAI explains how the harness builds prompts, keeps them cache-friendly, sandboxes the shell and compacts long sessions. That makes Codex the clearest public example of an agent designed around prompt caching and a sandbox.

If you have written a `Runner` loop with the OpenAI Agents SDK, most of this will feel familiar. The interesting part is the discipline around the prompt.

**[Get the free Codex deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Codex at a glance

| Question | Answer |
|---|---|
| **What** | A coding agent that runs your shell for you. It reads code, runs commands, edits files and runs tests, then returns a diff or a pull request. |
| **Who** | Built by OpenAI. Used by individuals and teams from a terminal, an IDE, the Codex app, the cloud or CI. |
| **When** | Open-source CLI in April 2025, cloud agent on 16 May 2025, GPT-5-Codex on 15 Sep 2025, loop write-up on 23 Jan 2026, desktop app on 2 Feb 2026. |
| **Where** | Locally, commands run inside an OS sandbox (Seatbelt on macOS, bwrap on Linux, a native sandbox on Windows). In the cloud, each task gets its own container. |
| **Why** | A real fix can take hundreds of tool calls in one turn. If every call sent a different prompt, cost and latency would explode. |
| **How** | One stateless loop over an append-only list. Each request is the previous request plus new items, so the prompt cache hits. Shell commands run in a sandbox; anything outside it needs your approval. |
| **Which pattern** | Single agent loop, context engineering (append-only transcript, AGENTS.md chain, compaction) and a light planning tool (`update_plan`). |

Some numbers from OpenAI's own writing: the agent may make **hundreds of tool calls in a single turn**, and the default budget for all AGENTS.md files joined together is **32 KiB** ([OpenAI engineering post](https://openai.com/index/unrolling-the-codex-agent-loop)). There are **3 sandbox modes**: read-only, workspace-write and danger-full-access ([Codex docs](https://learn.chatgpt.com/docs/agent-approvals-security)). OpenAI reported **3 million weekly Codex users** in April 2026 ([OpenAI](https://openai.com/index/next-phase-of-enterprise-ai/)), up from 1.6 million in late February. Those user counts are vendor-reported, not audited.

## The problem it solves

Long coding tasks are expensive in a specific way. The agent calls the model again after every tool call, and each call carries the whole history. Without care, a turn with a few hundred tool calls means a few hundred large, slightly different prompts. Each one is billed and processed from scratch. On top of that, the agent is running shell commands on a real machine, so a single bad command can do real damage.

The deep-dive's analogy: **a contractor working on a fenced job site, with a logbook.** Every action goes into a logbook that is only ever added to, never erased. Anything that would leave the site needs the gatekeeper's OK.

| The fenced job site | Inside Codex |
|---|---|
| The contractor decides the next job | The model plus the harness loop |
| The logbook: add lines, never erase | The append-only transcript, so each request extends the last and caches |
| Site rules pinned at each gate | The AGENTS.md chain, one file per folder |
| The fence around the site | The sandbox: shell commands run with file and network limits |
| The gatekeeper | The approval policy: commands that need more access ask you first |
| A full logbook gets a summary page | Compaction near the context limit |

The insight is simple: never rewrite the past. If every request is the old request plus something new, caching makes long runs cheap, and the run is easy to replay and audit.

## The architecture

![Codex architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/02-arch.jpg)

The diagram shows an inner loop (model, approval, shell, output) inside a harness that builds the same prompt head every time, appends every result and fences the shell. The 17 components:

1. **You.** Give the task, approve escalations, review the result.
2. **Surfaces.** CLI, IDE, desktop app, cloud and CI, all using the same harness.
3. **Codex harness loop.** Call the model, run the tool call, append the output, repeat until the model replies with a message.
4. **Prompt builder.** Assembles the request with the same order of parts every time.
5. **Base instructions.** The model prompt plus the tool list.
6. **Sandbox rules.** A developer message that tells the model its limits.
7. **AGENTS.md chain.** One file per folder from the project root down to the working directory, capped at 32 KiB in total.
8. **Environment context.** The working folder and shell.
9. **Responses API.** Streams reasoning and tool calls back to the harness.
10. **Prompt cache.** Hits only on an exact prefix of a previous request.
11. **Approval policy.** Decides when to ask you for more access.
12. **shell tool.** The one tool Codex sandboxes.
13. **update_plan.** The model's own step list, kept inside the loop.
14. **MCP tools.** External tools. They are not sandboxed by Codex and must guard themselves.
15. **Compact endpoint.** Shrinks the input list near the limit.
16. **Transcript.** Every item, only ever appended.
17. **OS sandbox or container.** Where commands actually run.

Three ideas carry the design:

- **A fixed prompt order.** Input items always come in the same order: sandbox rules, optional developer instructions from `config.toml`, the AGENTS.md files, the environment, then your message. Stable parts go first so they can be cached. AGENTS.md is read from every folder between the root and the working directory, so the most specific rules come last.
- **Stateless requests.** According to OpenAI's post, Codex doesn't use `previous_response_id`. It sends the full list each time with `store=false` and carries encrypted reasoning forward. This supports Zero Data Retention and makes every run replayable from its log.
- **A fence and a gatekeeper, kept separate.** The sandbox mode decides where commands may run. The approval policy (`on-request`, `never` or `granular`) decides what happens when a command needs more. The default "Auto" preset is workspace-write plus on-request.

In the cloud, a task gets its own container. A setup script runs first with internet and secrets. The secrets are then removed and the agent phase runs offline unless you allow a list of domains. `codex exec` runs the same loop headless, read-only by default, with JSONL events you can log and resume.

## A task, step by step

![Codex walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/02-walk.jpg)

In the CLI, on the default "Auto" preset, you type: *"The CSV export breaks on names with commas. Fix it."* This is an illustrative trace built from documented behaviour (our interpretation), not a captured log.

**Phase 1: build and look**

1. Your message arrives. Sandbox: workspace-write. Approvals: on-request.
2. The harness lays out the items: sandbox rules, AGENTS.md from the root and from `src/export/`, the working directory, then your message.
3. The whole list goes to the Responses API with `store=false`. Nothing depends on server-side state.
4. The model streams a plan through `update_plan`: reproduce, fix quoting, add a test, run the suite.
5. It asks to search the code with `rg "csv"`. Reading fits inside the sandbox, so nobody is asked.
6. The command runs under the OS sandbox: workspace writable, network off.
7. The output is appended. The next request is the old one plus new items, so the cache hits.

**Phase 2: act**

8. The model edits `export.py` to use the standard library `csv` writer. Writing inside the workspace is allowed in this mode.
9. It then wants a third-party CSV library. That needs the network, which the sandbox blocks.
10. Under on-request, Codex asks to run the install outside the sandbox. You say no: "stdlib only".
11. Your answer is added as a new item. Nothing earlier is edited, so the prefix still holds.

**Phase 3: verify and finish**

12. The model adds a test for `"Smith, Jo"` and runs the suite inside the sandbox. All green.
13. The transcript is still under `auto_compact_limit`, so there is no compaction this turn.
14. The model replies with a message instead of a tool call. The turn is over.
15. You see the diff and the test output, and decide whether to commit.

Two things never happen in this trace: an earlier item is never changed, and a command never leaves the sandbox without your yes. The first keeps the run cheap. The second keeps it safe.

## Key design decisions and trade-offs

- **Stateless requests instead of server-held threads.** This supports Zero Data Retention and replay. The cost is bigger requests, which only caching makes cheap.
- **Append-only history.** OpenAI notes that cache hits are only possible for exact prefix matches, so nothing earlier is edited. The cost is a list that only grows, which is why compaction is needed.
- **Config changes as new messages.** If you switch sandbox mode mid-session, the change is appended rather than edited into the head. This keeps the cache warm, but the model must notice that a later rule overrides an earlier one. Changing tools, model or sandbox can still cause a cache miss.
- **Sandbox the shell only.** The shell is where most damage can happen. The cost: MCP tools sit outside the fence. The docs say plainly that they must enforce their own guardrails.
- **Sandbox mode plus approval policy.** Routine work inside the fence never interrupts you. You have two settings to understand instead of one. Our interpretation: fewer, better prompts beat many.
- **Server-side compaction.** Past `auto_compact_limit`, Codex calls the `/responses/compact` endpoint, which returns a shorter list that includes an opaque compaction item. Our reading: you can't inspect what was kept, the call after it misses the cache, and it ties you to one API.

The pattern behind all eight, in our reading of OpenAI's post and docs: never rewrite the past, and fence the shell.

## When not to use this pattern, and how it fails

### When not to use it

The Codex shape pays off when a task needs many steps and can run in a fenced box. It is a poor fit for:

- **One-shot answers.** A billing question needs one lookup and one reply. There is nothing to cache or compact.
- **Tasks that need live access to many web services.** The design assumes the network is off.
- **Prompts that must change every call.** With no stable head, the caching benefit disappears.
- **Tools you can't sandbox and can't trust.** Fix that first.

Good fits are long tasks with dozens of tool calls per turn, work with data-privacy needs, jobs that can run with the network off, and batch or CI runs where you replay and audit logs.

### Failure modes

| Failure | What the design does | What to add in your own build |
|---|---|---|
| Data exfiltration via injected text | Network off by default; cloud secrets removed before the agent phase | A domain allowlist, not "network on"; no keys in the agent's environment |
| An unfenced MCP tool deletes data | The docs state MCP tools aren't sandboxed by Codex | Least privilege and separate approvals for MCP servers |
| Cache busting after a mid-session tweak | Changes are appended as new messages | Track cache hit rate; keep the head frozen |
| Runaway turn | A visible plan via `update_plan`; you can interrupt | A max-turns cap and a token budget per task |
| Lost detail after compaction | Compaction keeps a model-chosen summary item | Keep lasting rules in AGENTS.md |
| Rules cut off past 32 KiB | A fixed byte budget; root files load first | Short AGENTS.md files; check the joined size in CI |

The rule of thumb from the PDF: put the fence in the operating system, not in the prompt. Then ask a human only when the work truly needs to leave it.

## Build a mini version yourself

The core of the pattern in Python with the OpenAI Agents SDK, condensed from the deep-dive's kit: a fixed opening head, a stateless agent, a shell tool gated by an approval policy, and a check that every model call extends the previous one exactly.

```python
import json
from agents import Agent, ModelSettings, RunConfig, Runner, function_tool

READS = ("ls", "cat", "rg", "git status", "git diff")
CHECKS = ("pytest", "ruff")

async def approval_policy(_ctx, args, _id) -> bool:   # True = pause and ask
    cmd = args.get("command", "").strip()
    return not cmd.startswith(READS + CHECKS)

@function_tool(needs_approval=approval_policy)
def shell(command: str) -> str: ...                   # prod: Seatbelt / bwrap / VM

class PrefixCheck:                                    # was the past left untouched?
    def __init__(self): self.last, self.breaks = [], 0
    def __call__(self, data):
        now = [json.dumps(i, sort_keys=True, default=str) for i in data.model_data.input]
        self.breaks += now[: len(self.last)] != self.last
        self.last = now
        return data.model_data                        # watch only, never rewrite

agent = Agent(name="codex", tools=[shell, apply_edit, update_plan],
              model_settings=ModelSettings(store=False))   # stateless

def opening_items():                                  # the frozen, cached head
    return [{"role": "developer", "content": "Sandbox: workspace-write. Network off."},
            {"role": "user", "content": f"# AGENTS.md\n{agents_md_chain()}"}]

async def run_turn(transcript, check):
    cfg = RunConfig(call_model_input_filter=check)
    return await Runner.run(agent, transcript, max_turns=200, run_config=cfg)
```

The full 138-line runnable kit adds the AGENTS.md chain walker with the 32 KiB budget, a write policy for workspace-write, the pause-approve-resume loop, compaction that keeps the stable head, and `/mode` changes that are appended instead of edited in. The PDF also has templates for `AGENTS.md`, a nested folder `AGENTS.md`, `~/.codex/config.toml`, a headless CI recipe and a skill file, plus a rollout checklist and three adapt-it recipes (a notebook analyst, an infra-as-code fixer and a test-writing bot).

**[Get the free Codex deep-dive with the full kit →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. Why does it matter that each request is a prefix of the next?**
Prompt caching only hits on an exact prefix match. An append-only history means almost every call reuses the cached part. That keeps long, tool-heavy turns affordable and fast.

**2. Which Codex tool is sandboxed, and why only that one?**
Only the shell tool is covered by the Codex sandbox, because it is the tool that can touch files and the network directly. MCP tools are outside it and must enforce their own guardrails. A good answer shows you know where a guarantee ends.

**3. The user switches the sandbox mode mid-session. How do you tell the model?**
Append a new developer message with the new rules. Don't edit the earlier one, because that breaks the cached prefix. Make the new rule explicit so it clearly overrides the old one.

**4. Your agent's token bill doubled after a release. Where do you look first?**
Check the cache hit rate: did something start changing the head on every call? Timestamps, random IDs or reordered tools in the prompt are common culprits. Then look at turn counts, since a prompt change can cause longer loops.

The PDF has 21 questions with model answers across fundamentals, design, trade-offs, scaling, safety and behavioural rounds, plus a whiteboard walkthrough for "Design a coding agent like Codex that runs locally and in the cloud".

## Key takeaways

- Codex is one stateless loop: call the model, run the tool, append the output, stop when the model replies with a message.
- The prompt has a frozen head in a fixed order, and history is only ever appended, so prompt caching stays effective.
- Stateless requests make each run replayable from a JSONL log and support Zero Data Retention.
- The sandbox (where commands run) and the approval policy (when to ask) are separate settings.
- Only the shell is sandboxed. MCP tools sit outside the fence and need their own guardrails.
- In the cloud, secrets and internet are for setup only. The agent phase runs offline by default.

## FAQ

### Does Codex keep conversation state on OpenAI's servers?

According to OpenAI's engineering post, no. Codex doesn't use `previous_response_id`. It sends the full input list each time with `store=false` and relies on prompt caching to keep that cheap.

### What are the Codex sandbox modes?

Read-only, workspace-write and danger-full-access. Locally they are enforced by the OS: Seatbelt on macOS, bwrap plus seccomp on Linux and a native sandbox on Windows. Network is off by default, and folders such as `.git` and `.codex` stay read-only even in a writable workspace.

### How does Codex load AGENTS.md in a monorepo?

It reads one file per folder from the project root down to the working directory, with `AGENTS.override.md` taking priority in a folder. Files are joined root first, so deeper rules come later. The default total budget is 32 KiB.

### Is the deep-dive free?

Yes. The Codex deep-dive is free on the Wingman AI shop as part of the free 30-PDF pack, 30 Agentic Architectures: The Deep-Dive Pack.

## Sources

- [OpenAI: Unrolling the Codex agent loop (23 Jan 2026)](https://openai.com/index/unrolling-the-codex-agent-loop)
- [OpenAI: Introducing Codex (16 May 2025)](https://openai.com/index/introducing-codex/)
- [OpenAI: Introducing upgrades to Codex (15 Sep 2025)](https://openai.com/index/introducing-upgrades-to-codex/)
- [OpenAI: Introducing the Codex app (2 Feb 2026)](https://openai.com/index/introducing-the-codex-app/)
- [Codex docs: Approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security)
- [Codex docs: Cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environment)
- [Codex docs: AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [Codex docs: Non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode)
- [OpenAI: Next phase of enterprise AI (8 Apr 2026)](https://openai.com/index/next-phase-of-enterprise-ai/) (vendor-reported user count)
- [OpenAI: Scaling AI for everyone (27 Feb 2026)](https://openai.com/index/scaling-ai-for-everyone/) (vendor-reported user count)
- [GitHub: openai/codex](https://github.com/openai/codex)
- [OpenAI Agents SDK: Human-in-the-loop](https://openai.github.io/openai-agents-python/human_in_the_loop/)

## Conclusion

Codex shows how much of an agent's cost and safety is decided by plain engineering choices: a fixed prompt order, a history you never rewrite, and a fence enforced by the operating system. If you are building a long-running agent, design the prompt layout for caching first, measure the cache hit rate, and know exactly where your sandbox ends.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

For what we found across all 30 systems, read the overview: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack).
