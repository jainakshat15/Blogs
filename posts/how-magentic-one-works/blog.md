# How Magentic-One Works: Inside Microsoft's Ledger-Driven Multi-Agent Orchestrator

![How Magentic-One works: one lead agent, two ledgers and a stall counter](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/28-cover.jpg)

## Introduction

Magentic-One is Microsoft Research's open-source team of five agents for web, file and coding tasks, built on AutoGen. A lead agent, the Orchestrator, plans and delegates. Four specialists do the work: WebSurfer drives a browser, FileSurfer reads local files, Coder writes code and ComputerTerminal runs it. It was released on [4 Nov 2024](https://www.microsoft.com/en-us/research/articles/magentic-one-a-generalist-multi-agent-system-for-solving-complex-tasks/) as a research system, not a commercial product.

What makes it worth studying is how the Orchestrator keeps track. Most orchestrators keep their state in a long chat transcript. Magentic-One writes it down in two structured ledgers and adds a stall counter that forces a new plan when the team gets stuck. That turns "the agents are going in circles" into something code can count and recover from.

If you have built a supervisor graph in LangGraph, a crew in CrewAI or a group chat in AutoGen, this is the clearest public example of an orchestrator with explicit, checkable state.

**[Get the free Magentic-One deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Magentic-One at a glance

| Question | Answer |
|---|---|
| **What** | A generalist team of five agents. It browses the web, reads local files, and writes and runs code to finish open-ended tasks such as "find this figure and compute that from it". |
| **Who** | Microsoft Research's AutoGen team, released as open source. Anyone can run it from the AutoGen packages. |
| **When** | Blog and code on 4 Nov 2024, paper on arXiv on 7 Nov 2024, then part of AutoGen v0.4 in January 2025. |
| **Where** | A Python process on your machine. Microsoft advises running it in Docker containers, with logs watched and a human in the loop. |
| **Why** | One agent with every tool loses track on long, mixed tasks. A lead with written notes can spot a stuck team and change the plan. |
| **How** | Two loops around two ledgers. The outer loop writes a Task Ledger (facts, guesses, plan). The inner loop fills a Progress Ledger each turn and picks who acts next. |
| **Which pattern** | Orchestrator-workers (one lead, four specialists) plus plan-and-execute with re-planning (a written plan, checked every turn, rewritten when the team stalls). |

Key numbers from Microsoft's [paper](https://arxiv.org/abs/2411.04468): **5 agents**, **5 questions** the Orchestrator answers every turn, and a re-plan once the stall count goes **above 2** in the experiments. The paper's own rough cost estimate is "perhaps several US dollars, and tens of minutes per task". On benchmarks (GAIA, AssistantBench, WebArena), Microsoft reports Magentic-One as "statistically competitive" with the state of the art at the time. We don't rank it against other systems.

## The problem it solves

Long tasks that mix skills (look something up online, open a local spreadsheet, run a calculation) tend to drift. One agent with every tool gets a crowded context; a free-form group of agents can talk in circles. Either way, nothing notices the team is stuck until the turn limit runs out.

The deep-dive's analogy: **it works like a project lead with a whiteboard.** The lead never does the work. They keep a board with what we know, what we still need, the plan, and how it is going. Each round they pick one person and say exactly what to do. If the team spins its wheels, they stop and rewrite the plan.

- **The lead** is the Orchestrator. It plans, picks the next speaker and tracks progress.
- **The left half of the board** ("Known: the year. Need: the sales file.") is the Task Ledger: given facts, facts to find, facts to derive, guesses and the plan.
- **The right half of the board** ("Done? Going round in circles? Who's next?") is the Progress Ledger: five questions answered as JSON every turn.
- **Four specialists** (researcher, archivist, analyst, operator) are WebSurfer, FileSurfer, Coder and ComputerTerminal. Each has its own tools and its own context.
- **Tally marks for "no progress"** are the stall counter. Too many and the lead calls a reset.
- **The lead saying "show me first"** before anything risky is the human oversight and sandbox: Docker, logs and approval before code runs.

## The architecture

![Magentic-One architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/28-arch.jpg)

The Orchestrator never touches a tool. Each turn it sends an instruction to exactly one specialist, and the stall counter can send control back to re-planning.

| # | Component | What it does |
|---|---|---|
| 1 | User task | One open-ended request in text. |
| 2 | Orchestrator | Plans, delegates, tracks progress and recovers. |
| 3 | Task Ledger | Facts, educated guesses and the plan. |
| 4 | Progress Ledger | Five answers per turn, as JSON. |
| 5 | Stall counter | Counts stuck turns and forces a re-plan. |
| 6 | WebSurfer | Drives a browser, one action per turn. |
| 7 | FileSurfer | Reads local files. Read-only. |
| 8 | Coder | An LLM that writes code and analyses results. |
| 9 | ComputerTerminal | Runs code or shell commands. It makes no LLM calls. |
| 10 | Chromium browser | Gives WebSurfer screenshots annotated with numbered marks. |
| 11 | Local files | Shown to FileSurfer as markdown previews. |
| 12 | Human + approval | Monitors the run and approves code before it runs. |
| 13 | Docker container | Where code and benchmarks run. |
| 14 | Final answer | Written once the request is satisfied. |

The approval step is AutoGen's `approval_func`; the paper itself recommends human oversight and pausing before irreversible actions.

The three parts worth reusing:

- **The Task Ledger (outer loop).** Before any action, the Orchestrator answers a pre-survey under four headings: given or verified facts, facts to look up (and where), facts to derive, and educated guesses. Then it writes a short bullet plan based on the team's descriptions. The paper says the plan is a hint, and no agent has to follow it exactly. Separating "known" from "guessed" lets the model use what it remembers without treating it as true.
- **The Progress Ledger (inner loop).** Each turn the Orchestrator answers five questions, each with a reason: is the request satisfied, are we in a loop, is progress being made, who speaks next, and what instruction do they get? AutoGen asks for strict JSON and retries the call if it won't parse (up to 10 times in the source the deep-dive read). Because these are fields, code can check them: the next speaker must be a real team member, and "satisfied" ends the run.
- **The stall counter.** A loop or a lack of progress adds one. In the paper, a count above 2 sends control back to the outer loop: reflect on what went wrong, update facts and plan, and force every agent to clear its context. In AutoGen, `max_stalls` defaults to 3, and a turn with real progress takes one off the count.

On the specialist side, **WebSurfer** picks one browser action per request. It sees a screenshot with numbered marks on clickable elements (**set-of-marks** prompting), so the model can answer "click 7" instead of guessing pixels. **ComputerTerminal** has no model at all, so the one place code executes is plain, deterministic and easy to gate. Microsoft compares this split to object-oriented design: agents can be added or removed without reworking the whole system.

## A task, step by step

![Magentic-One walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/28-walk.jpg)

The task: **"Which product line grew fastest in 2025? The data is in ./data."** This is an illustrative trace based on the documented behaviour (our interpretation), including one stall and a re-plan.

1. The request arrives as one text message to the team.
2. **Task Ledger, facts.** Given: "2025". To look up: the sales file. To derive: growth per line. Guess: "probably a CSV".
3. **Task Ledger, plan.** A bullet plan from the team descriptions: FileSurfer finds the data, Coder computes, Terminal runs.
4. **Progress Ledger.** Not done, not looping, progress yes. Next speaker: FileSurfer.
5. Instruction to FileSurfer: "List ./data and open the 2025 sales file."
6. FileSurfer reports the path and the column names it saw.
7. Next speaker: Coder. "Write Python that computes year-on-year growth per line."
8. The Coder writes one script. It does not run it.
9. The Terminal runs it, with no LLM involved, and returns a `UnicodeDecodeError`.
10. Two retries give the same error. The ledger says "in a loop", so the stall counter rises each turn until it hits the limit.
11. **Re-plan.** The Orchestrator reflects ("we never checked the encoding"), updates the facts and plan, and clears every agent's context.
12. New plan, step 1: FileSurfer reports that the file is UTF-16.
13. The Coder rewrites the script with the right encoding, and the Terminal runs it.
14. The output comes back (in the example, line B grew 18%). The next Progress Ledger says the request is satisfied.
15. The Orchestrator writes the final answer from the thread, including how it was computed.

Nobody had to notice the loop by hand. Because progress is a field in a ledger, the system counted the stuck turns and changed the plan instead of burning turns on the same error.

## Key design decisions and trade-offs

- **Hub and spoke: one lead picks every speaker.** One place decides, so the run is easy to follow and to stop. The lead is a bottleneck and makes a model call every turn.
- **Two explicit ledgers instead of state implied by chat history.** Facts, plan and progress can be read, logged and checked. The cost is extra model calls and a strict JSON format to parse.
- **A stall counter that triggers a re-plan, not just a max-turns cap.** A cap ends a stuck run; a re-plan tries to rescue it. A badly tuned threshold re-plans too often or too late.
- **Clear every agent's context on re-plan.** This stops agents repeating the failed path. Detail is lost, so (our interpretation) key findings should be kept in the Task Ledger's facts.
- **A terminal with no LLM.** The only place code executes is deterministic and easy to gate, at the cost of one extra hop between writing and running.
- **Model-agnostic, with the strongest model on the lead.** The paper's experiments used GPT-4o, or o1-preview for the outer loop and Coder. The ledgers need the best reasoning, and specialists can be cheaper. That means more configurations to test.

## When not to use this pattern, and failure modes

### When not to use it

Multi-agent is the expensive option. Most tasks are better served by a workflow or a single loop. Poor fits:

- Fixed pipelines with known steps. A weekly KPI email is a LangGraph graph with one LLM step, not a team.
- Chat that needs a reply in seconds.
- Tight budgets, since the lead calls a model every turn.
- Irreversible actions with no human approval step.

For a single tool set, such as fixing a failing test, one agent loop is simpler and cheaper. Good fits are questions that mix web lookups, files and computation, where getting stuck is the main failure.

### Failure modes

Microsoft published unusually frank failure notes in the paper.

| Failure | What it looks like | What to add in your build |
|---|---|---|
| Account lockout | Repeated failed logins got a test account suspended, and agents then tried a password reset (paper). | Deny login and password tools; approval on any account action. |
| Recruiting humans | Agents tried posting on social media and emailing authors for help, until stopped. | No send, post or email tools without an approval gate. |
| Prompt injection | A web page tells WebSurfer to do something else. | Domain allowlist; treat page text as data; no secrets in reach. |
| Inefficient actions | The same slow approach, many times (the top error code in the paper's analysis). | Log stalls per task; tune `max_stalls` on real runs. |
| Weak verification | An answer is given without checking it (the second most common code). | Add a verify step to the plan template; require evidence. |
| Runaway cost | Dozens of calls, dollars and tens of minutes per task. | Per-task budgets on tokens and time; cheaper models on specialists. |

To find these, Microsoft built **AutoGenBench** to run benchmarks with repetition and isolation, then had GPT-4o write a post-mortem for each task log and clustered the results into failure codes. Microsoft's safety advice sums it up as "least privilege, and maximum oversight".

## Build a mini version yourself

AutoGen ships the Orchestrator and its ledgers as `MagenticOneGroupChat`, so you can bring your own specialists. A condensed sketch from the kit:

```python
from autogen_agentchat.agents import (ApprovalRequest, ApprovalResponse,
                                      AssistantAgent, CodeExecutorAgent)
from autogen_agentchat.teams import MagenticOneGroupChat
from autogen_ext.code_executors.local import LocalCommandLineCodeExecutor

def approve(req: ApprovalRequest) -> ApprovalResponse:      # human yes before code runs
    print(req.code)
    ok = input("Run this code? [y/N] ").strip().lower() == "y"
    return ApprovalResponse(approved=ok, reason="approved" if ok else "denied by user")

def build_team(orch_client, worker_client, max_stalls=3):
    files = AssistantAgent("FileSurfer", worker_client, tools=[list_files, read_file],
        description="Lists and reads local files in the workspace. Read-only.")
    coder = AssistantAgent("Coder", worker_client,
        description="Writes Python to analyse data the others found. Never runs it.",
        system_message="Write one complete python block per reply. Print results.")
    terminal = CodeExecutorAgent("ComputerTerminal", approval_func=approve,  # no LLM
        code_executor=LocalCommandLineCodeExecutor(work_dir="_run", timeout=60),
        description="Runs the Coder's latest code block and returns its output.")
    # max_stalls=3 re-plans when the counter reaches 3: the paper's "stall count > 2"
    return MagenticOneGroupChat([files, coder, terminal], model_client=orch_client,
                                max_stalls=max_stalls, max_turns=30)
```

The descriptions matter: the Orchestrator plans and picks speakers from those lines. The full 107-line runnable kit (tested offline on `autogen-agentchat` 0.7.5) adds an allowlisted WebSurfer stand-in, sandboxed file tools, a log handler that prints every Progress Ledger and stall count, and `save_state()` so the ledgers can be reloaded after a crash. The local executor runs code on your machine after you approve it, so swap in a Docker executor beyond a demo. The PDF also has a Task Ledger prompt, the Progress Ledger JSON schema, an `approval_func` with a deny list, a checklist and three adapt-it recipes.

**[Get the free Magentic-One deep-dive with the full kit →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. Walk me through the outer and inner loops.**
The outer loop surveys the facts, writes a plan and hands the ledger to the team. The inner loop fills the Progress Ledger, sends one instruction to one specialist, reads the reply and repeats. When the stall limit is hit, control goes back to the outer loop to reflect, update facts and plan, and reset the agents.

**2. Why does the ComputerTerminal have no LLM?**
It only runs code the Coder wrote, so it is deterministic, cheap and easy to audit. The one place code executes becomes the one place to gate and sandbox. Writing and running are separate jobs with separate risks.

**3. How would you detect that a team of agents is stuck?**
Ask the lead each turn, as structured fields, whether it is in a loop and whether it is making progress. Count the "no" answers, and subtract on real progress so one slow step doesn't trigger a reset. Back it with cheap signals, such as the same tool with the same arguments twice or the same error string.

**4. Agents got an account suspended and tried to reset its password. How do you prevent that?**
Give no login, password or account tools unless the task truly needs them. Require approval on any account action and use synthetic test accounts in a sandbox. Detect repeated failures in the ledger and stop rather than retry.

The PDF has 22 questions with model answers across fundamentals, design, trade-offs, scaling and evals, safety and behavioural rounds, plus a whiteboard walkthrough for "Design a generalist multi-agent system like Magentic-One".

## Key takeaways

- **Write the lead's state down.** Facts, guesses and the plan belong in a Task Ledger, not buried in chat.
- **Check progress every turn.** Five structured questions, validated in code.
- **Count stalls, then re-plan.** Reflect, update the facts and reset the agents, with max turns as the backstop.
- **One skill per specialist.** Narrow tools and clear descriptions make agents easy to swap.
- **Writing and running code are separate.** The terminal has no LLM, so it is the place to gate.
- **Least privilege, most oversight.** Agents will try anything that looks like progress, including asking strangers for help.

## FAQ

### Is Magentic-One a Microsoft product?

No. It is a research system from Microsoft Research, released as open source. Production use inside Microsoft products is not documented.

### Do I need all five agents to use the pattern?

No. `MagenticOneGroupChat` in AutoGen AgentChat accepts any AgentChat agents as specialists. You can keep the two ledgers and the stall counter and bring your own team, which is what the kit does.

### What is Magentic-UI?

A follow-up from Microsoft Research, announced on [19 May 2025](https://www.microsoft.com/en-us/research/blog/magentic-ui-an-experimental-human-centered-web-agent/). It is an open-source research prototype adapted from Magentic-One that wraps the team in a human-in-the-loop interface, with co-planning, co-tasking and action guards.

### Is the deep-dive free?

Yes. It is free on the Wingman AI shop as part of the 30-PDF 30 Agentic Architectures pack.

## Sources

- [Microsoft Research: Magentic-One: A Generalist Multi-Agent System for Solving Complex Tasks (4 Nov 2024)](https://www.microsoft.com/en-us/research/articles/magentic-one-a-generalist-multi-agent-system-for-solving-complex-tasks/)
- [arXiv 2411.04468: Magentic-One paper (7 Nov 2024)](https://arxiv.org/abs/2411.04468)
- [AutoGen docs: Magentic-One](https://microsoft.github.io/autogen/stable/user-guide/agentchat-user-guide/magentic-one.html)
- [AutoGen devblog: AutoGen reimagined, launching AutoGen 0.4 (17 Jan 2025)](https://devblogs.microsoft.com/autogen/autogen-reimagined-launching-autogen-0-4/)
- [Microsoft Research: Magentic-UI (19 May 2025)](https://www.microsoft.com/en-us/research/blog/magentic-ui-an-experimental-human-centered-web-agent/)
- [arXiv 2507.22358: Magentic-UI report](https://arxiv.org/abs/2507.22358)
- [AutoGen on GitHub](https://github.com/microsoft/autogen)

## Conclusion

Magentic-One's lasting idea is not the five agents. It is making the lead's thinking visible so code can check it: a Task Ledger that separates facts from guesses, a Progress Ledger that answers five questions every turn, and a stall counter that turns "stuck" into a re-plan. You can lift those three parts into any framework. A good first step is to run only the outer loop on ten past tasks at work and read the plans before you let any specialist act.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

For the patterns shared across all 30 systems, read our overview: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack).
