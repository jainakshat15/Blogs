# How Devin Works: Inside Cognition's Cloud Coding Agent With Parallel Readers and One Writer

![How Devin works: a VM per session, parallel retrieval agents, a single writer and a clean-context reviewer](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/05-cover.jpg)

## Introduction

Devin is Cognition's cloud "AI software engineer". You hand it a ticket in Slack, Jira, Linear, the web app or the CLI, and it works in its own virtual machine until it can open a pull request. You review that PR like a teammate's. Devin Desktop, which Cognition calls "the next generation of Windsurf", brings the same agents into the editor.

Devin is worth studying for two reasons. First, it shows what an asynchronous agent needs that an IDE assistant doesn't: its own computer, an environment it can build unattended, and a way to report back hours later. Second, Cognition's thinking on multi-agent design has been public and specific. In June 2025 it published an essay titled "Don't Build Multi-Agents". By 2026 it was shipping retrieval subagents, reviewers and Devins that manage other Devins. The rule that connects the two: many agents may read and think in parallel, but only one writes.

**[Get the free Devin deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Devin at a glance

| Question | Answer |
|---|---|
| **What** | A coding agent with its own computer. Devin plans, reads code, edits, runs tests and a browser inside its own VM, and opens a pull request. |
| **Who** | Built by Cognition. Engineering teams hand it backlog work: bugs, migrations, upgrades and security fixes. Cognition also owns Windsurf, now evolved into Devin Desktop. |
| **When** | Unveiled 12 Mar 2024, generally available 10 Dec 2024. Windsurf acquired July 2025, SWE-grep retrieval models October 2025, Devins managing Devins March 2026, Devin Desktop and Fusion June 2026. |
| **Where** | In the cloud, one dedicated VM per session (Linux, Windows or an Android emulator), reached from Slack, Jira, Linear, the web app, Devin Desktop or the CLI. |
| **Why** | Fixing a real bug means installing dependencies, running the app and clicking through it. A chat window can't do that, and your laptop shouldn't run untrusted code all day. |
| **How** | Many readers, one writer, and a fresh-eyed review. Retrieval agents read in parallel, a single agent writes and tests in the VM, and a reviewer that never saw the writer's reasoning checks the diff. |
| **Which pattern** | Orchestrator-workers (for reading and thinking only), a trained retrieval subagent, a clean-context reviewer, and the usual tool loop inside the VM. |

Key numbers from Cognition's blog: Devin crossed a **$1B annualized revenue run-rate** in September 2026, according to [Cognition](https://cognition.com/blog/1b-run-rate). Each session runs in **1 VM** with its own kernel, storage, network and compute ([Cognition](https://cognition.com/blog/what-we-learned-building-cloud-agents)). Its SWE-grep retrieval makes up to **8 parallel tool calls per turn, for at most 4 turns** ([Cognition](https://cognition.com/blog/swe-grep)). Cognition reports **up to 60% lower cost** with Fusion model routing, measured on its own benchmark ([Cognition](https://cognition.com/blog/devin-fusion)), so treat that one as a vendor-reported best case.

## The problem it solves

An agent that works while you're away has different needs from one you steer turn by turn. It must build an environment without help, run untrusted code safely for hours, wait on CI or a reviewer without burning compute, and hand back something a person can check quickly. And if you add more agents to go faster, they can start making conflicting changes.

The deep-dive's analogy: **it works like hiring a remote contractor.** The contractor takes a ticket off your board and works in their own workshop. Scouts read the plans first. One person does the cutting, so nothing clashes. An inspector checks the work before it comes back to you for sign-off.

| A remote contractor | Inside Devin |
|---|---|
| A ticket on the board | A session started from Slack, Jira or the CLI |
| Their own workshop and tools | A dedicated VM per session, with shell, editor and browser |
| A keycard for your rooms only | Scoped credentials: the session inherits the assigning engineer's permissions |
| Scouts read the plans first | The Fast Context retrieval subagent, returning file:line hits |
| Only one person cuts the wood | Single-threaded writes: helpers add reasoning, one agent makes changes |
| An inspector with fresh eyes | A clean-context reviewer that sees only the task and the diff |
| You sign off the delivery | A pull request; review comments go back to Devin |

The insight: let many agents read and think in parallel, but keep writing in one place. Every action hides small decisions, and two writers make conflicting ones.

## The architecture

![Devin architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/05-arch.jpg)

Cognition has not published an official architecture diagram, so the layout is the deep-dive's interpretation of its posts. A core (orchestrator, worker VM, tests) does the writing. Everything else feeds it context, limits what it can touch, or checks the result before a human sees it. The 15 components:

1. **You.** Assign a ticket, review the PR.
2. **Surfaces.** Slack, Jira, Linear, the web app, Devin Desktop and the CLI.
3. **Session orchestrator.** Plans, routes and tracks the session.
4. **Fusion router.** A cheaper sidekick model plus model switches mid-task.
5. **Models.** Frontier models and Cognition's own SWE-2.x models.
6. **Fast Context.** SWE-grep: fast, parallel retrieval.
7. **DeepWiki.** Auto-written docs for a repo.
8. **Worker VM.** Shell, editor and browser. The one writer works here.
9. **Scoped access.** Only the assigning engineer's permissions.
10. **Tests and E2E.** Run tests and click through the app inside the VM.
11. **VM snapshots.** Full machine state, so a session can sleep and resume.
12. **Audit log.** A tamper-evident record of actions.
13. **Managed Devins.** Child Devins for big tasks, each in its own VM.
14. **Reviewer.** A fresh-context bug check on diffs.
15. **Pull request.** Where a human takes over.

The main parts, in a little more depth:

- **Brain and machine.** Cognition has described separating the "brain" (the control system that holds model access and decides) from the "machine" (the VM that runs commands). This split comes from an interview with Cognition's Walden Yan, reported second-hand, not from formal documentation. What Cognition's own post does say is that each session "must inherit the dispatching engineer's permissions" and that every action is logged.
- **VMs, not containers.** Cognition says containers were a poor fit because they share a kernel. VM state (memory, processes, files) is snapshotted at the hypervisor level, so an idle session stops using compute and later "resumes exactly where it left off". Cognition built its own disk-snapshot format, Blockdiff, to make this fast.
- **Fast Context (SWE-grep).** Retrieval runs as a subagent on RL-trained models built for it, with a restricted tool set (grep, glob, read). Training rewards precise file and line hits, because, in Cognition's words, "polluting the context of the main agent was more detrimental than leaving some context out".
- **Managed Devins.** For big jobs, a coordinator Devin scopes the work and hands pieces to child Devins, each a full Devin in its own VM. It can message children mid-task, watch their usage, put them to sleep and read their trajectories. Each child usually ends in its own PR or report.
- **Fusion and review.** Fusion runs a frontier main agent with a cheaper sidekick, each with its own cached context. Small classifiers switch models during context compaction, when the cache is cold anyway. Devin Review checks diffs, and Cognition reports that clean-context reviewers catch more bugs.

## A task, step by step

![Devin walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/05-walk.jpg)

In Slack you write: *"@Devin add rate limiting to /export: return 429 after 10 calls a minute."* This is an illustrative trace built from Cognition's posts (our interpretation), not a captured log.

**Phase 1: set up and read**

1. The Slack message starts a session. The thread becomes the place Devin reports back.
2. A VM snapshot with the repo and dependencies is restored. Access is scoped to your permissions.
3. The orchestrator asks Fast Context: "Where is /export handled, and how are other limits done?"
4. Fast Context runs parallel greps and reads in its own context, up to 8 calls per turn and at most 4 turns.
5. A short, precise list comes back: `api/export.py:31`, `middleware/limits.py:12`.
6. A plan is written. The router keeps easy steps on a cheaper model and hard ones on a frontier model.

**Phase 2: write and test**

7. The only writer adds a limiter to the middleware and wires it to the route.
8. It runs the tests, starts the app and hits /export 11 times in the browser. The 11th call gets a 429.
9. Results flow back, and every command is written to the audit log.
10. The VM state is snapshotted, so the session can sleep and wake later without losing work.

**Phase 3: review and hand off**

11. A reviewer that never saw the reasoning reads the task and the diff, nothing else.
12. It flags one bug: "The counter never resets per window." The writer was blind to it.
13. The same writer fixes it and re-runs the tests. Still one writer.
14. A branch is pushed and a PR opened with a summary of what was tested.
15. You get a link in Slack and review. New review comments go back to Devin.

Three agents touched this ticket, but only one ever changed a file. The others only read or judged, so they could never disagree in code.

## Key design decisions and trade-offs

- **A dedicated VM per session.** Its own kernel gives real isolation for untrusted code, plus full-machine snapshots. VM fleets are heavier and slower to start than containers.
- **Brain outside the machine (reported).** A compromised VM can't reach the planner or model keys. Every tool call crosses a network boundary.
- **Parallel readers, one writer.** Writes carry hidden decisions, and two writers conflict. The cost is that writing is never parallel inside one change.
- **A trained retrieval subagent.** Fast, precise, and keeps noise out of the main context. Cognition has to train and serve its own models.
- **Model routing.** A cheaper sidekick handles routine steps and a frontier lead keeps the plan. Cognition found escalation fails when the weaker model is too weak to know when to ask.
- **A clean-context reviewer.** Fresh eyes aren't anchored on the writer's story. The cost is another model call and some false alarms.

On the apparent contradiction: the 2025 essay warned against parallel writers that don't share context. The 2026 designs keep writes single-threaded, and managed children each own a separate VM and PR. The pattern behind all eight, in our reading of Cognition's posts: parallelise reading and judging, serialise writing, isolate the machine.

## When not to use this pattern, and how it fails

### When not to use it

An async cloud agent pays off when work can be described up front and checked afterwards. Poor fits:

- **Vague product work.** "Make onboarding nicer" or "redesign the pricing page" are taste-heavy with no clear "done". Pair with an agent in the editor instead.
- **Repos with no tests and a manual setup.** The agent can't build the environment or prove its work.
- **Changes where one PR touches everything.**
- **Anything needing production write access.**

Good fits are backlog bugs with a clear repro and a test, dependency and framework upgrades across many repos, security findings with a known fix pattern, and migrations that split into independent PRs. Bumping a logging library in 30 services, for example, suits one manager session with one child and one PR per service.

### Failure modes

| Failure | What the design does | What to add in your own build |
|---|---|---|
| Leaked credentials via injected content | Scoped, per-engineer permissions; brain outside the VM (reported) | No long-lived secrets in the sandbox; short-lived tokens; egress allowlist |
| Conflicting writes | One writer per change; children in separate VMs and PRs | Exactly one agent holds write tools per working copy |
| Lazy LGTM on a big PR | Devin Review groups and explains the diff and flags likely bugs by severity | Size limits on agent PRs; required human review; CODEOWNERS |
| Context pollution | Retrieval runs in a subagent and returns a short file:line list | Cap tool output; send searches to a read-only helper |
| Silent children | The coordinator can message children and read their trajectories | Make children return findings and open questions |
| Weak model can't escalate | Classifiers and a strong main agent decide switches | Route on measured signals (test failures, retries) |

The rule of thumb from the PDF: give the agent its own machine and your smallest set of keys. Let it do anything inside the box, and nothing outside it without a pull request.

## Build a mini version yourself

The core of the pattern on the OpenAI Agents SDK, condensed from the deep-dive's kit: parallel read-only retrievers, a single writer whose model is picked by a router, and a reviewer that sees only the diff.

```python
import asyncio
from agents import Agent, Runner

def retriever(i):                             # read tools only, small turn budget
    return Agent(name=f"retriever-{i}", model=FAST, tools=[grep, read],
                 instructions="Read-only. Reply in <= 8 lines: path:line + why.")

async def fast_context(questions):            # parallel reads are safe
    runs = [Runner.run(retriever(i), q, max_turns=4) for i, q in enumerate(questions)]
    found = await asyncio.gather(*runs)
    return "\n\n".join(f"## {q}\n{r.final_output}" for q, r in zip(questions, found))

def writer(model):                            # the ONLY agent with edit and run
    return Agent(name="writer", model=model, tools=[grep, read, edit, run],
                 instructions="You are the only agent that changes files.")

reviewer = Agent(name="reviewer", model=STRONG, output_type=Review,
                 instructions="Review a diff you did not write. Real bugs only.")

async def session(task):
    plan = (await Runner.run(planner, task)).final_output
    context = await fast_context(plan.questions[:4])        # fan out reads
    coder = writer(STRONG if plan.hard else FAST)           # router
    result = await Runner.run(coder, f"{task}\n{plan.steps}\n{context}")
    for _ in range(2):                                      # bounded review loop
        review = (await Runner.run(reviewer, f"{task}\n{diff()}")).final_output
        if not review.bugs:
            break
        fix = {"role": "user", "content": "\n".join(review.bugs)}
        result = await Runner.run(coder, result.to_input_list() + [fix])
    return diff()                             # a patch, never a push
```

The full 140-line runnable kit adds a throwaway copy of the repo without `.git` or `.env` files, a scrubbed environment so no API keys reach the tools, a structured planner with a routing flag, an allowlist so only test commands run without approval, and a `devin.patch` output a human applies. The PDF also has templates for an agent-ready ticket, a session policy file, a pre-push hook that limits agents to `agent/*` branches and a brief for child sessions, plus a rollout checklist and three adapt-it recipes (dependency upgrades, a security fix agent and flaky-test triage).

**[Get the free Devin deep-dive with the full kit →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. Why does Devin give every session its own VM instead of a container?**
Containers share a kernel, so one compromised session could reach another's data. A VM has its own kernel, storage and network, and can be snapshotted whole. Snapshots let a session sleep while waiting on CI or a human, then resume exactly.

**2. What does "parallel readers, single writer" mean?**
Many agents may search, read and reason at the same time, but only one agent changes the files for a given change. Every action hides small decisions, and two writers make conflicting ones.

**3. Cognition wrote "Don't Build Multi-Agents" and then shipped managed Devins. Is that a contradiction?**
No. The 2025 essay warns against parallel writers that don't share context. The 2026 designs keep writes single-threaded, and extra agents add reading and judgment. Managed children each own a separate VM and PR, so they don't collide.

**4. A web page the agent opens contains a prompt injection. What limits the damage?**
The VM holds no long-lived secrets and only the engineer's scoped access. As Cognition describes it, the control plane isn't reachable from the VM. Network allowlists help, and nothing merges without a human-reviewed PR.

The PDF has 22 questions with model answers across fundamentals, design, trade-offs, scaling, safety and behavioural rounds, plus a whiteboard walkthrough for "Design an asynchronous coding agent that turns tickets into PRs".

## Key takeaways

- Devin gives each session a dedicated VM that can sleep and resume, so long, async tickets are cheap to wait on and safe to run.
- Retrieval runs in a fast, read-only subagent that returns a short file:line list, keeping the writer's context clean.
- Only one agent writes per change. Helpers, routers, reviewers and managers add reasoning, not edits.
- A reviewer that never saw the writer's reasoning checks the diff before a human does.
- Sessions inherit the assigning engineer's permissions, and every action is logged.
- The output is a pull request. A human always merges.

## FAQ

### What is Devin Desktop?

Cognition describes Devin Desktop as "the next generation of Windsurf", the IDE it acquired in July 2025. It makes an Agent Command Center the default view for local and cloud agents and their PRs.

### Is Devin a multi-agent system?

Partly. It uses retrieval subagents, a reviewer, a sidekick model and, for big jobs, a coordinator that manages child Devins. But writes stay single-threaded: one agent changes files for a given change, and each child works in its own VM and PR.

### Is the brain/machine split officially documented?

No. It comes from an interview with Cognition's Walden Yan, reported second-hand. Cognition's own posts do document the VM per session, the inherited engineer permissions and the audit log.

### Is the deep-dive free?

Yes. The Devin deep-dive is free on the Wingman AI shop as part of the free 30-PDF pack, 30 Agentic Architectures: The Deep-Dive Pack.

## Sources

- [Cognition: What We Learned Building Cloud Agents (23 Apr 2026)](https://cognition.com/blog/what-we-learned-building-cloud-agents)
- [Cognition: Multi-Agents: What's Actually Working (22 Apr 2026)](https://cognition.com/blog/multi-agents-working)
- [Cognition: Don't Build Multi-Agents (12 Jun 2025)](https://cognition.com/blog/dont-build-multi-agents)
- [Cognition: Devin can now Manage Devins (19 Mar 2026)](https://cognition.com/blog/devin-can-now-manage-devins)
- [Cognition: SWE-grep and SWE-grep-mini (16 Oct 2025)](https://cognition.com/blog/swe-grep)
- [Cognition: Devin Fusion (29 Jun 2026)](https://cognition.com/blog/devin-fusion) (cost figure on Cognition's own benchmark)
- [Cognition: Introducing Devin Desktop (2 Jun 2026)](https://cognition.com/blog/introducing-devin-desktop)
- [Cognition: Devin Review (21 Jan 2026)](https://cognition.com/blog/devin-review)
- [Cognition: crosses $1B annualized run-rate (25 Sep 2026)](https://cognition.com/blog/1b-run-rate)
- [Cognition: Introducing Devin (12 Mar 2024)](https://cognition.com/blog/introducing-devin)
- [Cognition: Devin is generally available (10 Dec 2024)](https://cognition.com/blog/devin-generally-available)
- [Cognition blog index (Windsurf, DeepWiki, Blockdiff)](https://cognition.com/blog)
- [DEV Community: Cognition deep-dive (interview summary, reported)](https://dev.to/gautammanak1/cognition-deep-dive-1mam)
- [OpenAI Agents SDK: Human-in-the-loop](https://openai.github.io/openai-agents-python/human_in_the_loop/)

## Conclusion

Devin's design is a careful answer to a simple question: how do you let an agent work for hours without watching it? Give it its own machine and your smallest set of keys, let helpers read and judge in parallel, keep writing in one place, and put a fresh reviewer and a human between the agent and your main branch. You can apply the same discipline to any background agent you build.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

For what we found across all 30 systems, read the overview: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack).
