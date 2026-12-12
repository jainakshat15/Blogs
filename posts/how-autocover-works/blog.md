# How Uber AutoCover Works: Inside the Multi-Agent Unit Test Generator and Its Validator Gate

![Uber AutoCover and Validator architecture, deep dive 19 of 30](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/19-cover.jpg)

## Introduction

AutoCover is Uber's internal tool for generating unit tests. Validator is the tool that decides which generated tests are good enough to keep. Both were built by Uber's Developer Platform team, and Uber engineers described the architecture in a peer-reviewed paper at ICSE 2026, in the Software Engineering in Practice track ([Rastenis, Chou, Roy Choudhary and Just, ICSE-SEIP 2026](https://homes.cs.washington.edu/~rjust/publ/auto_cover_icse_2026.pdf)).

The design is a clear example of a pattern that shows up again and again in production agents: narrow LLM agents for the creative work, deterministic code for everything that has a right answer, and a quality gate that is stricter than "the test passes". AutoCover runs many small agents in parallel, and only tests that clear the Validator reach the codebase.

This post uses two kinds of source, and labels them. Facts marked as from the **Uber paper** are from the ICSE paper. Facts marked **reported** come from a third-party summary of Uber's 2025 LangChain Interrupt conference talk ([ZenML LLMOps database](https://www.zenml.io/llmops-database/ai-powered-developer-tools-for-code-quality-and-test-generation)).

**[Get the free AutoCover deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## AutoCover at a glance

| Question | Answer |
|---|---|
| **What** | **AutoCover** generates, runs, checks and repairs unit tests. **Validator** checks code and tests against best practices and linters, either alone in the IDE or as AutoCover's gate. |
| **Who** | Uber's Developer Platform team, for engineers working in large monorepos. The talk summary puts this at about 5,000 developers and hundreds of millions of lines of code (reported). |
| **When** | Dogfooded from June 2024, rolled out in phases, and available to all Uber engineers from August 2025 (Uber paper). |
| **Where** | In the IDE in the background, from the command line on demand, and headless across repository shards, where it opens merge requests for owning teams (Uber paper). |
| **Why** | Engineers reported a median of four minutes per covered line when writing tests by hand (Uber paper). General coding assistants struggled with Uber's build system, generated mocks and throughput. |
| **How** | A LangGraph coordinator runs Preparer, Generator, Executor, Validator and Fixer agents. Many tests run in parallel; only those that pass the Validator are kept. |
| **Which pattern** | Coordinator and workers, a generate-evaluate loop, and a deterministic plus LLM hybrid. |

Key numbers:

- About **11% of all new tests** reviewed and added to Uber's codebase come from AutoCover ([Uber paper](https://homes.cs.washington.edu/~rjust/publ/auto_cover_icse_2026.pdf)).
- About **44% of viable tests** shown in the IDE are explicitly accepted by engineers (Uber paper, measured August to September 2025).
- Up to **100 test generations and 100 executions at once** on large files ([reported](https://www.zenml.io/llmops-database/ai-powered-developer-tools-for-code-quality-and-test-generation)).
- About **21,000 developer hours**, which Uber equates to a roughly 10% coverage rise (reported).

The paper also benchmarks AutoCover against named coding assistants. We leave that out, because vendor-run head-to-head comparisons aren't comparable.

## The problem it solves

Generating tests with an LLM is cheap. Trusting them is the hard part. A test can compile, pass, and still check nothing. It can assert on internal details and break on every refactor. It can be flaky. At Uber's scale, a generator without a strict gate would fill the codebase with tests nobody wants.

The everyday version is a restaurant kitchen. A busy kitchen doesn't have one cook make every dish start to finish. A head chef splits the order, line cooks work in parallel, a taster checks every plate against the house standard, and anything not good enough goes back to the station for a fix. Nothing leaves the pass unchecked.

- The head chef is the **LangGraph coordinator**.
- Prep before service is the **Preparer agent**: baseline coverage, scenario map, test file scaffold.
- Line cooks working at the same time are **Generators**, one per function or scenario.
- The oven that cooks at the set temperature every time is the **Executor**, which is deterministic.
- The taster is the **Validator**: best-practice rules, mutation testing, lint.
- "Back to station three" is the **Fixers**: small, reversible edits.
- The same taster serving every menu is the **Validator reused** in other products (reported).

The Validator sets the bar, so the generators can be fast and plentiful.

## The architecture

![AutoCover architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/19-arch.jpg)

A coordinator prepares the file, then fans out one worker per test case. Inside each worker, a loop of generate, run, validate and fix repeats within a budget. Only accepted tests are spliced in. Agent roles are from Uber's paper; the layout is our drawing.

| # | Component | What it does |
|---|---|---|
| 1 | Developer | Saves a file or runs a command. |
| 2 | IDE, CLI, headless | Three entry modes into one pipeline. |
| 3 | LangGraph coordinator | Runs the sub-graphs, fans out work, enforces budgets. |
| 4 | Preparer | Runs a build and coverage probe for a baseline, proposes happy-path and edge-case scenarios per function, and scaffolds the test file. If the first build fails, it calls the Fixer first. |
| 5 | Repo adapters | Language- and repo-specific commands (linters, build tools, mocks, import style). |
| 6 | Context retriever | Feeds only the relevant symbols to each worker. |
| 7 | Generators (many) | LLM workers that write new tests or extend existing ones, one per source function. A shared store deduplicates candidates. |
| 8 | Executor | Deterministic build, run and coverage. It replicates the test target **per test case** and runs each in a Bazel sandbox, so parallel runs don't collide and coverage can be attributed to each case. |
| 9 | Validator | The quality gate before keeping. |
| 10 | Fixers (many) | Targeted repairs per test case, in parallel. A "do no harm" policy reverts patches that break passing tests, and chronic non-improvers are frozen. |
| 11 | Best-practice registry | Machine-readable rules (id, severity, span, rationale, patch, confidence) with versioned examples. |
| 12 | AST splicer | Inserts accepted tests cleanly into the file. |
| 13 | Test file or merge request | An IDE comment, or a merge request for the owning team. |
| 14 | LLM gateway | Routing, fallbacks, caching and anonymising. |
| 15 | Code owner | Reviews and accepts the tests. |

The Validator is the heart of the design. A test is viable only if it **runs and raises code or scenario coverage**. Then the Validator applies the LLM-powered best-practices registry, a bounded **mutation test** and a final **lint** pass (Uber paper). Mutation testing is what catches tests that execute code but check nothing: a good test should fail when the code is subtly broken. Uber's paper calls the Validator a "policy gate".

According to the talk summary (reported), Validator also runs on its own in the IDE, flagging best-practice and security issues with a precomputed fix, and the same tools power UReview (pull request review) and a security scorebot. Uber wraps LangGraph in an internal framework called Lang Effect.

## A task, step by step

![AutoCover walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/19-walk.jpg)

An engineer edits `fare.go`, which has an `ApplySurge()` function, and saves. The stages and their order come from Uber's paper. The file, function and findings are illustrative (our interpretation).

1. The IDE extension waits five minutes after the last save, then starts a background run (Uber paper).
2. The coordinator starts the preparation sub-graph.
3. A build and coverage probe finds `ApplySurge()` half covered. A short LLM pass lists scenarios: surge cap, zero distance, rounding.
4. A prioritised scenario map goes to the generators, one per function.
5. Generators write table-driven candidate tests in parallel, skipping cases already tried.
6. The Executor gives each test case its own build target, so parallel runs don't collide, and measures coverage per case.
7. Only tests that compile, pass and add coverage or a new scenario move on to the Validator.
8. The Validator finds two problems. One test asserts on an internal field, a "change-detector". Another still passes when `>` is mutated to `>=`.
9. Both go to fixers, with the rule that failed and a matching good example.
10. The fixers make small edits: assert on the returned fare, add the boundary case. Any patch that breaks passing tests would be rolled back.
11. The patched tests run again and pass the Validator.
12. Accepted tests are spliced in with AST-aware edits, as table rows with clean imports. Name clashes are renamed deterministically.
13. The engineer sees each test as an IDE comment, with options to insert it, insert and ensure it passes, or dismiss it.

The LLM only writes and repairs. Building, running, measuring and splicing are deterministic, which is why many parallel attempts are safe.

## Key design decisions and trade-offs

Most of these are stated as design principles in Uber's paper. The costs include our interpretation.

- **Five specialised agents instead of one general coding agent.** Uber's paper says focused context means less ambiguity and fewer hallucinations. The cost is more moving parts to build and operate.
- **"Determinism first".** Build, run and splice happen in code. This is reliable and debuggable, but needs deep integration with each build system and language.
- **Acceptance means coverage or scenario gain, plus rules, plus mutants.** This blocks tests that check nothing. It costs compute per test, and some useful tests get rejected.
- **Per-test-case build targets.** Speed and clean coverage attribution, at the cost of cache and build-server load.
- **Fix in place and roll back if worse.** Repairing a nearly-right test is cheaper than generating a new one, and the exact error is a good prompt. It needs a retry budget and a freeze rule.
- **IDE, CLI and headless entry points.** This fits both new code and legacy backfills, but means three surfaces, each with its own latency budget.
- **A background run with a 5-minute debounce after save.** It feels instant without wasting runs while someone is just browsing code. Uber kept remote kill switches.
- **Different models per agent, with fallbacks.** Cost and capability are matched per task, with failover in incidents. Each swap needs its own evals.

The rollout order is a lesson in itself. Per the paper, the Validator-first phase (September to December 2024) came before the full parallel pipeline (January to March 2025) and before IDE background generation (April to August 2025). The gate was built before the volume.

Our one-line summary: let LLMs propose, let code dispose.

## When not to use this pattern, and failure modes

### When not to use it

The pattern needs an executable oracle (something code can run to check the output) and a quality bar beyond pass or fail. Without those, fanning out only multiplies mistakes. It is a poor fit for:

- Design docs or UX copy, where no code can check the result. Draft with an LLM and review with people.
- Fixing a single failing test, where "passes" is the goal. One coding-agent loop is enough.
- One-off scripts, where review is cheaper than building a pipeline.
- Repos with flaky builds, where the gate itself can't be trusted.
- Code with no owner to review the results.

### Failure modes

Several of these come straight from Uber's paper and user survey.

| Failure | What it looks like | What the design does | What to add |
|---|---|---|---|
| Tests that check nothing | High coverage, no real assertions. | Mutation testing; scenario coverage. | At least one killed mutant per accepted test. |
| Change-detector tests | Assert on internals; break on every refactor. | The Validator rejects them. | A rule with examples in your registry. |
| Flaky tests | Pass today, fail tomorrow. | Rules for hermetic I/O and seeded randomness; pinned toolchains. | Run accepted tests several times before keeping. |
| Fix makes it worse | A patch breaks tests that passed. | "Do no harm" rollback; chronic failures frozen. | A per-case retry cap. |
| Cost blow-up | Background runs on every file browse. | Debounce, priority lanes, caching, retry caps, kill switches. | Budgets per run, user and repo. |
| Scrubber breaks code | A PII filter rewrites `User` and breaks imports. | Tuned anonymiser plus syntax and import checks. | Test your redaction layer on real code. |
| Style and bloat | Verbose tests that ignore team idioms. | Survey feedback; repo conventions in the prompt. | Feed real examples from the repo. |

Rule of thumb from the deep-dive: if a step has a right answer, compute it.

## Build a mini version yourself

Here is the core of the pattern in LangGraph, condensed from the kit. A coordinator fans out one worker per scenario with `Send`. Each worker is a sub-graph that loops through generate, execute, validate and fix, with a retry budget.

```python
from langgraph.graph import END, START, StateGraph
from langgraph.types import Send

MAX_TRIES = 3

def fan_out(s: Run) -> list[Send]:       # one parallel worker per scenario
    return [Send("case", {"src": s["source"], "mod": s["module"], "scenario": sc, "tries": 0})
            for sc in s["scenarios"]]

def validate(c: Case) -> dict:
    if c["feedback"]:                     # didn't pass: straight to the fixer
        return {}
    bad = [msg for _, rx, must, msg in RULES if bool(re.search(rx, c["test"])) != must]
    muts = list(mutants(c["src"]))        # a good test fails on at least one mutant
    if not bad and muts and all(run_test(m, c["mod"], c["test"])[0] for m in muts):
        bad.append("survives every mutant: assertions too weak")
    if bad:
        return {"feedback": "validator: " + "; ".join(bad)}
    return {"accepted": [{"scenario": c["scenario"]["name"], "test": c["test"]}]}

def route(c: Case) -> str:
    if not c["feedback"]:
        return END
    return "fix" if c["tries"] < MAX_TRIES else "give_up"

w = StateGraph(Case)                      # the worker sub-graph
for name, fn in [("generate", generate), ("execute", execute), ("validate", validate),
                 ("fix", fix), ("give_up", give_up)]:
    w.add_node(name, fn)
w.add_edge(START, "generate"); w.add_edge("generate", "execute")
w.add_edge("execute", "validate"); w.add_edge("fix", "execute"); w.add_edge("give_up", END)
w.add_conditional_edges("validate", route, ["fix", "give_up", END])

g = StateGraph(Run)                       # the coordinator
g.add_node("prepare", prepare)
g.add_node("case", w.compile())
g.add_edge(START, "prepare")
g.add_conditional_edges("prepare", fan_out, ["case"])
g.add_edge("case", END)
```

The full kit in the free PDF is a ~139-line runnable file (`19_autocover_pattern.py`, tested on `langgraph` 1.3 with the OpenAI client). It adds an LLM scenario-mapping preparer, a generator and a minimal-edit fixer, a sandboxed and time-boxed executor that runs each test in its own temporary directory, a small rule registry (must assert; no sleeps, network or real clock), a bounded operator-swap mutation check, and reducers so parallel workers can append results safely. Accepted tests are written to a new file, never over an existing one. Because it runs LLM-written code, run it in a container or VM. The PDF also has templates, a checklist, and three adapt-it recipes: data-quality checks, a lint-fix bot and API contract tests.

**[Get the free AutoCover deep-dive →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. Why isn't a passing test good enough?**
A passing test may execute code but assert nothing useful, or test internals and break on every refactor. Uber adds coverage or scenario gain, best-practice rules and mutation testing before keeping a test.

**2. Why five specialised agents instead of one coding agent?**
Each keeps a small, focused context, which means less ambiguity and fewer hallucinations. Each can scale out on its own, such as many generators at once. Narrow agents can also be reused in other products.

**3. How would you run 100 test executions at once without collisions?**
Give every test case its own build target or sandbox. Use shared caches, pinned toolchains and no global state. Put bounded queues between stages and cap concurrency per user and repo.

**4. Mutation testing is expensive. Is it worth it here?**
It is the main defence against tests that check nothing. Bound it with a few mutant types and a capped number per test. Run it only on tests that already passed the cheaper checks.

**5. Your system executes LLM-written code. What are the risks?**
A test could touch the network, files or secrets. Sandbox every run with no credentials and limited network access, and add timeouts and resource limits. Never run generated code in a developer's main workspace.

The PDF has 22 questions with model answers in six groups, plus a whiteboard walkthrough for "Design an automated unit-test generator for a large monorepo".

## Key takeaways

- AutoCover splits test generation into **specialised agents**: Preparer, Generators, Executor, Validator and Fixers, run by a LangGraph coordinator.
- **LLMs only write and repair.** Build, run, coverage, splicing and lint are deterministic code.
- **The Validator is stricter than "it passes"**: coverage or scenario gain, best-practice rules, bounded mutation testing and lint.
- **Per-test-case isolation** makes large parallel fan-out safe and keeps coverage attributable.
- **Uber built the gate before the volume**, and shipped the command line before the IDE.

## FAQ

### Is AutoCover available outside Uber?

No. It is an internal Uber tool. The architecture is described in a paper by Uber engineers at ICSE 2026.

### Which languages does AutoCover support?

At general availability in August 2025, the paper lists Go, Java, TypeScript and Python.

### Which models does it use?

The paper names the models used per agent at the time, with fallbacks. Models change often, so the deep-dive treats those as a snapshot rather than the current setup.

### How do I know which facts are official?

Facts from the ICSE paper by Uber's engineers are marked as the Uber paper. Figures from Uber's 2025 conference talk come through a third-party summary and are marked reported, including the 5,000 developers, 100 parallel runs and 21,000 hours.

### Is the deep-dive free?

Yes. It's free on the Wingman AI shop as part of the 30-PDF 30 Agentic Architectures pack.

## Sources

- [Rastenis, Chou, Roy Choudhary, Just: Automated Software Test Generation at Industry Scale Using a Multi-Agent Architecture (ICSE-SEIP 2026)](https://homes.cs.washington.edu/~rjust/publ/auto_cover_icse_2026.pdf)
- [ICSE 2026 programme page for the paper](https://conf.researchr.org/details/icse-2026/icse-2026-software-engineering-in-practice/58/Automated-Software-Test-Generation-at-Industry-Scale-Using-a-Multi-Agent-Architecture)
- [LangGraph docs: Send and map-reduce](https://docs.langchain.com/oss/python/langgraph/use-graph-api)
- [LangGraph docs: Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)
- [ZenML LLMOps database: summary of Uber's Interrupt 2025 talk](https://www.zenml.io/llmops-database/ai-powered-developer-tools-for-code-quality-and-test-generation) (reported)

## Conclusion

AutoCover shows that a multi-agent system can be trustworthy at scale when the agents are narrow and the gate is strict. The LLMs propose tests and repairs. Deterministic code builds, runs and measures them. A Validator with rules, mutants and lint decides what is kept, and a person still accepts the result in the IDE or a merge request. If you are building any generate-and-check agent, write down what "good" means first, and build that check before you scale the generator.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

Read the overview of the full pack: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack)
