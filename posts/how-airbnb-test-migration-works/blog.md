# How Airbnb's LLM Test Migration Works: A State Machine, Hard Validators and Patient Retries

![How Airbnb's LLM test migration works: a per-file state machine with validators and retries](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/23-cover.jpg)

## Introduction

In 2024, Airbnb moved about 3.5K React test files from Enzyme to React Testing Library (RTL). According to Airbnb, the work took about six weeks, against an estimated 1.5 years by hand ([Airbnb Tech Blog](https://airbnb.tech/?p=366)). An LLM did most of the rewriting.

The interesting part is what the LLM was not allowed to do. It did not plan, choose steps or decide when a file was finished. A fixed state machine decided every step, the LLM only did the "fix" work, and Jest, ESLint and the TypeScript compiler decided when a file was done. This is a workflow with LLM steps, not an autonomous agent, and that narrowness is the reason it worked at scale.

If you have a large, boring code change ahead (a test framework swap, a library upgrade, a JavaScript to TypeScript move), this is the most directly reusable architecture in the pack. Everything here comes from Airbnb's April 2025 engineering post.

**[Get the free Airbnb test migration deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Airbnb's test migration at a glance

| Question | Answer |
|---|---|
| **What** | An LLM pipeline that converted React component tests from Enzyme to RTL, file by file, and kept going until each file passed its tests, lint and type checks. |
| **Who** | Airbnb's frontend platform engineers. An internal tool, not a product. Engineers ran it, tuned the prompts on failing files and finished the last files by hand. |
| **When** | A mid-2023 hackathon proved the idea. A 2024 pipeline did the work. Airbnb published the write-up on 1 April 2025. |
| **Where** | Over Airbnb's frontend codebase: about 3.5K test files, with steps running on hundreds of files at once. Airbnb doesn't say which machines or CI it ran on. |
| **Why** | Enzyme was old, and RTL had been the standard for new tests since 2020. But the old Enzyme files still guarded real code. Deleting them would leave coverage gaps, and a manual rewrite was estimated at 1.5 years. |
| **How** | Each file walks a fixed path: refactor, fix Jest, lint, fix lint, fix types, done. A failing check sends its errors back to the LLM, which retries until the check passes or a limit is hit. |
| **Which pattern** | A deterministic workflow with LLM steps, plus a generate-and-check validator loop, plus context engineering. |

The key numbers, all from [Airbnb's post](https://airbnb.tech/?p=366): about 75% of files passed in the first 4-hour bulk run, 97% after 4 days of tuning, and prompts ran to 40K to 100K tokens with up to 50 related files. Airbnb does not name the model ("frontier models") or publish the dollar cost, so we don't guess either.

## The problem it solves

Large migrations are too varied for a codemod and too large for people. A codemod rewrites code with exact syntax rules, which breaks on varied code, and Enzyme tests vary a lot. A free-roaming agent is flexible, but at 3.5K files it is hard to measure, hard to rerun and hard to trust. Airbnb's hackathon showed an LLM could translate the files. The real effort went into making it finish.

The everyday analogy from the deep-dive: imagine translating 3,500 product manuals into a new language. You don't hire one genius to do it all in one go. You set up a desk. Each manual goes through the same steps, a strict checker reads every page and sends rejected pages back with notes, and the trickiest few go to a senior translator at the end.

| A translation bureau | Inside Airbnb's pipeline |
|---|---|
| The in-tray of manuals | The file queue, about 3.5K test files |
| A fixed desk procedure | The per-file state machine |
| The translator | The LLM fix step |
| Glossary and past translations | The context collector |
| The strict checker | Jest, ESLint, TypeScript |
| A sticker on each folder | The status stamp inside each file |
| The senior translator | Human cleanup of the last files |

The insight: if code can say "this file is done", you can let the LLM try as many times as it takes.

## The architecture

![Airbnb test migration architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/23-arch.jpg)

The components come from Airbnb's post. The layout and grouping in the diagram are our drawing of the steps Airbnb describes.

1. **Engineer.** Runs sweeps, tunes prompts and finishes the leftover files.
2. **Migration CLI.** Reruns files by step and path pattern, for example `llm-bulk-migration --step=fix-jest --match=project-abc/**`.
3. **File queue.** About 3.5K files, with hundreds in flight at once.
4. **Per-file state machine.** A fixed set of steps. A file moves to the next step only when the current step's check passes.
5. **Component and test.** The source being tested and the latest version of the test file.
6. **Sibling tests.** Passing tests from the same folder, which show local habits like helpers and mocks.
7. **Guide and few-shot examples.** Migration rules and hand-written worked examples.
8. **Prompt builder.** Up to 50 related files, 40K to 100K tokens per prompt.
9. **LLM fix step.** Rewrites the whole file on each try.
10. **Jest.** Do the migrated tests pass?
11. **lint --fix and ESLint.** A deterministic autofix first; the LLM only handles what remains.
12. **TypeScript compiler.** Type errors go back to the LLM.
13. **Retry controller.** A configurable attempt limit per step.
14. **Status stamp.** An auto-generated `MIGRATION STATUS` comment in each file with per-step results. For Jest it records passed, failed, total, skipped and a success rate.
15. **Sample, tune, sweep.** Engineers fix the prompt on 5 to 10 failures, then rerun everything that still fails.
16. **Human cleanup.** Just under 100 files, finished by hand over about a week, starting from the LLM's best attempt.
17. **Migrated test file.** All checks green, ready for review.

Airbnb says the main driver of success was picking the right related files, not perfecting the prompt wording.

## A task, step by step

![Airbnb test migration walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/23-walk.jpg)

The steps and checks are Airbnb's. The file `ListingCard.test.tsx`, its errors and the counts are our illustration, not a captured log.

1. The file leaves the queue. Hundreds of other files are running at the same time.
2. The context collector gathers the component source, the test, passing sibling tests, the migration guide and examples.
3. These go into one prompt, here about 60K tokens (Airbnb's range was 40K to 100K).
4. Step 1, refactor: the whole file comes back rewritten with `render` and `screen` instead of `shallow`.
5. Step 2 starts with a check: run Jest on this one file.
6. Two tests fail, for example "Unable to find role 'button'", because the old test clicked an inner element directly.
7. Retry 1: the errors and the newest version of the file go back to the LLM with the same rich context.
8. The LLM switches to `getByRole` and `userEvent.click`.
9. Jest passes. `lint --fix` runs with no LLM; one lint error remains and goes to the LLM.
10. After every check, the stamp comment is updated: Jest passed, lint fixed, types pending.
11. `tsc` complains about a mock's type. One more fix-and-check round clears it.
12. All steps are green, so the file is stamped done and goes into a batch for review.
13. Files still failing after the attempt limit are listed by step and error.
14. Engineers tune the prompt on 5 to 10 of them, then rerun just that step for just those paths.

The LLM never decides what happens next. Code picks the step, runs the check and chooses between retry, next step or hand-off. One bad answer costs a retry, not a broken file.

## Key design decisions and trade-offs

| Decision | What Airbnb chose | The alternative | Why, and the cost |
|---|---|---|---|
| Control | A fixed state machine per file | An autonomous agent that plans its own steps | Progress is measurable per step and any step can be rerun. Cost: works only when the steps are known in advance. |
| Stopping rule | Jest, ESLint and tsc decide | The LLM says "done", or an LLM judge | A pass is a pass. Cost: checks prove the code runs, not that the test still tests the right thing. |
| Failures | Brute-force retries with errors | Perfect the prompt first | Airbnb found retries worked better than prompt work alone. Cost: tokens; long-tail files took 50 to 100 tries. |
| Context | Big prompts, up to 50 related files | A small prompt with just the file | Local examples carry the team's habits. Cost: 40K to 100K tokens per call, paid on every retry. |
| Unit of work | One file at a time, in parallel | One agent working across the repo | Failures stay small and parallelism is easy. Cost: changes that span files need a different plan. |
| Improving | Breadth-first: tune on samples, resweep all | Fix files one by one | One prompt fix helps hundreds of files. Cost: needs tooling to rerun by step and path. |
| State | A status comment inside each file | A separate job database | Our interpretation: zero extra infrastructure, and it travels with the file. Cost: comments to strip at the end. |
| The last 3% | Humans finish, from the LLM draft | Keep retrying until 100% | Past a point, retries cost more than an engineer. Cost: about a week of manual work. |

On retries, Airbnb reports that simple and medium files usually passed within 10 tries, while a long tail took 50 to 100. When files reached that range, the team judged automation had hit its ceiling and switched to humans. The pattern behind all eight choices, in our reading of Airbnb's post: let code own the process, and let the LLM own the hard edit.

## When not to use this pattern, and failure modes

### When not to use it

The deep-dive's decision flowchart (our interpretation) asks four questions: is it the same kind of change in many files, can code check each file automatically, can each file be done on its own, and is a codemod enough? Poor fits include:

- **A pure syntax rule.** Renaming `log.warn(x)` to `logger.warning(x)` is a job for an AST codemod: faster, cheaper and exact.
- **Redesigns** where each file needs a decision, such as splitting a monolith. Plan it with people and use a coding agent on single, well-defined tasks.
- **Code with no tests or type checks to lean on.** Build the check first.
- **Changes that must land in many files at once.** Split into stages, for example shared modules first, then callers.
- **A few dozen files.** Just do them by hand.

### Failure modes

| Failure | What it looks like | What helps |
|---|---|---|
| Lost test intent | Tests pass because an assertion was dropped or softened | Airbnb reports coverage and intent were kept, but checks alone can't prove it. Our suggestion: compare assertion counts before and after; review diffs in batches. |
| Edits outside the file | The LLM "fixes" a test by changing the component | The post describes no separate scope check. Reject any diff outside the test file in code. |
| Retry cost blow-up | A few files eat most of the token budget | A configurable attempt limit per step, then humans. |
| Systematic error | The same mistake in hundreds of files | Sample, tune and resweep: one prompt fix covers them all. |
| Flaky pass | A test passes once by luck, then fails in CI | Not described in the post. Run the final check 2 to 3 times before stamping done. |
| Wrong context | Examples from another team's style mislead the LLM | Siblings come from the same folder and project. |
| Leftover scaffolding | Status comments end up in the final code | A final step that strips stamps. |

The rule of thumb from the deep-dive: a validator proves the new code runs. It doesn't prove the new test still checks what the old one did. Add one cheap check for that, and keep humans on the diff.

## Build a mini version yourself

Here is the heart of the pattern in LangGraph, condensed from the kit. Each step has a check in plain code. The router, not the LLM, decides between fix, advance and human.

```python
from langgraph.graph import END, START, StateGraph

MAX_TRIES = 10                       # most files pass inside ~10 tries

STEPS = [      # (name, check(file) -> (ok, errors), may an LLM fix it?)
    ("refactor",  no_enzyme, True),
    ("fix-jest",  lambda f: run(["npx", "jest", "--silent", str(f)]), True),
    ("lint-fix",  lint_fix, False),                  # deterministic autofix
    ("fix-lint",  lambda f: run(["npx", "eslint", str(f)]), True),
    ("fix-types", lambda f: run(["npx", "tsc", "--noEmit", "-p", "."]), True),
]

def route_after_check(s):
    if s["ok"] or not STEPS[s["step"]][2]:
        return "advance"
    return "fix" if s["tries"] < MAX_TRIES else "human"   # limit = hand off

def route_after_advance(s):
    return "check" if s["step"] < len(STEPS) else END

g = StateGraph(FileState)
g.add_node("check", check)       # run the step's validator, update the stamp
g.add_node("fix", fix)           # LLM gets context + latest file + errors
g.add_node("advance", advance)
g.add_node("human", lambda s: {"status": {**s["status"], "owner": "human"}})
g.add_edge(START, "check")
g.add_conditional_edges("check", route_after_check, ["advance", "fix", "human"])
g.add_edge("fix", "check")
g.add_conditional_edges("advance", route_after_advance, ["check", END])
g.add_edge("human", END)
migrate_file = g.compile()
```

Every retry sees the newest version of the file plus the validator's errors, so progress accumulates. The graph is built with the [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview) `StateGraph` and conditional edges.

The free PDF includes the full 138-line runnable kit on LangGraph (tested on `langgraph` 1.3). It adds the context collector (sibling tests, guide, few-shot examples), the status stamp, and a parallel sweep with `--step` and `--sample` flags so you can tune on a few files and rerun any step. It also has prompt and config templates, a migration checklist and three adapt-it recipes.

**[Get the free Airbnb test migration deep-dive and kit →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. Is Airbnb's migration tool an "agent"? How would you describe it?**
It is a workflow: code fixes the order of steps, and the LLM fills in the steps. It is agentic only inside a step, where it retries from feedback. That narrowness is the point, because it makes the system predictable, measurable and easy to rerun.

**2. Why did they stop at 97% instead of pushing to 100%?**
The last files needed 50 to 100 tries, and each try costs tokens and time. Prompt changes no longer moved the number much. A human starting from the LLM's draft was cheaper for the last hundred or so files.

**3. Why not a codemod, and why not an autonomous coding agent?**
A codemod is exact but brittle on varied code, and Enzyme tests vary a lot. A free-roaming agent is flexible but hard to measure and rerun across 3.5K files. The pipeline sits between them: fixed steps, with flexible edits inside each step.

**4. All checks are green, but the test no longer tests the same thing. How do you catch it?**
Add a guard in code so the assertion count and test count can't drop. Send diffs to the owning team in small batches for review. Spot-check with mutation testing: break the component, and the test must fail.

**5. You run 3,500 files in parallel. What breaks first?**
Model rate limits, so add a semaphore and backoff. Then the validators: a full `tsc` run per file is slow, so type-check per project or cache. Then test runner and CI capacity, so shard workers and isolate each in its own copy.

The PDF has 22 questions with model answers in six groups, plus a whiteboard system-design walkthrough for "Design a system that migrates thousands of files with an LLM".

## Key takeaways

- **Code owns the process; the LLM owns the hard edit.** A fixed state machine decided every step.
- **The validator is the core of the design.** Jest, ESLint and `tsc` gave a yes or no that the loop could trust.
- **Retries with real errors beat prompt polishing alone**, according to Airbnb, as long as each retry starts from the newest file.
- **Context matters more than wording.** Up to 50 related files, especially passing sibling tests.
- **Tune breadth-first.** Fix the pipeline on a small sample of failures, then resweep everything.
- **Stop on purpose.** Plan the long tail and the human hand-off from day one.

## FAQ

### What model did Airbnb use?

Airbnb only says "frontier models". It does not name a model or version, and it does not publish the dollar cost per file or in total.

### How long did the migration take?

According to Airbnb, about six weeks end to end, against an estimated 1.5 years by hand. The first bulk run took 4 hours, tuning took 4 days, and the manual finish took about a week.

### How many files did humans finish?

Just under 100 files were finished by hand, starting from the LLM's best attempt, after automation reached 97%.

### Can I use this pattern for a JavaScript to TypeScript migration?

It fits any change where many files need the same kind of edit, each file can be done on its own, and a compiler or test can say yes or no. A JavaScript to TypeScript move, file by file, is listed as a good fit in the deep-dive.

### Is the deep-dive free?

Yes. The Airbnb test migration deep-dive is free on the Wingman AI shop, as part of the free 30-PDF "30 Agentic Architectures: The Deep-Dive Pack".

## Sources

- [Airbnb Tech Blog: Accelerating large-scale test migration with LLMs (April 2025)](https://airbnb.tech/?p=366)
- [Airbnb Engineering on Medium: the same post](https://medium.com/airbnb-engineering/accelerating-large-scale-test-migration-with-llms-9565c208023b)
- [Jest docs](https://jestjs.io/docs/getting-started)
- [React Testing Library docs](https://testing-library.com/docs/react-testing-library/intro/)
- [Enzyme docs](https://enzymejs.github.io/enzyme/)
- [LangGraph docs](https://docs.langchain.com/oss/python/langgraph/overview)
- [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (for the workflow vs agent terms; not about Airbnb)

## Conclusion

Airbnb's migration is a good counterweight to the idea that every LLM system should be an autonomous agent. The hackathon proved the LLM could translate a test file. The pipeline (fixed steps, hard checks, patient retries, rich context and a planned human finish) is what took it from a demo to 3.5K files. Before your own migration, answer one question first: which commands prove a file is done?

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

Read the overview of all 30 systems: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack)
