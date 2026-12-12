# How AlphaEvolve Works: Inside Google DeepMind's Evolutionary Coding Agent

![How AlphaEvolve works: an LLM proposes code, an evaluator scores it, and a database keeps the best](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/29-cover.jpg)

## Introduction

AlphaEvolve is Google DeepMind's evolutionary coding agent. You give it a working program and a way to score it. Gemini models propose changes to the code, automated evaluators score every new version, and a program database decides which versions become parents for the next round. It was [announced on 14 May 2025](https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/), and according to DeepMind it has found algorithms now running in Google's data centres, chips and model training.

For developers, AlphaEvolve is the clearest example of a generate-and-evaluate loop at scale. The LLM supplies variation, and code supplies the judgement. If you can write a scorer for a problem, an LLM becomes a search engine over programs. Most agents you build with the OpenAI Agents SDK or LangGraph ask the model to decide when it is done. AlphaEvolve never does.

**[Get the free AlphaEvolve deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## AlphaEvolve at a glance

| Question | Answer |
|---|---|
| **What** | An agent that evolves programs. It improves code you give it, such as a scheduling heuristic, a GPU kernel or a maths construction, keeping every version that scores well and building on the best ones. |
| **Who** | Google DeepMind. Used inside Google on data centres, hardware and Gemini training, and by mathematicians on open problems. Since late 2025 it is also offered on Google Cloud. |
| **When** | Blog post on 14 May 2025, whitepaper on arXiv in June 2025, Google Cloud private preview in December 2025, generally available in July 2026. |
| **Where** | Anywhere a program can be run and measured by a machine: a simulator, a benchmark, a test suite, a proof checker. On Google Cloud, your evaluator runs on your own machines. |
| **Why** | Hand-tuned heuristics and kernels hit a ceiling. An LLM can propose thousands of variations, and a scorer can test them all without getting tired or biased. |
| **How** | Generate, evaluate, select, repeat. A prompt with good parent programs goes to Gemini, which returns code diffs. Evaluators score each child, and the database keeps the best and most diverse ones. |
| **Which pattern** | A generate-evaluate loop with a fast and strong model cascade, plus deterministic code around the LLM: the model only proposes, and code applies the diffs, runs the evaluator and picks the parents. |

Results published by [Google DeepMind](https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/), measured on its own systems:

- A Borg scheduling heuristic recovers, on average, **0.7% of Google's worldwide compute**.
- A **23% faster kernel** in Gemini's architecture cut Gemini training time by **1%**.
- **48 scalar multiplications** for multiplying 4×4 complex matrices, improving on Strassen's 1969 method.
- On **50+ open maths problems**, it matched the best known answer in about **75%** of cases and improved on it in about **20%**.

We print these as reported and don't compare AlphaEvolve with other systems.

## The problem it solves

Experts spend years tuning heuristics and kernels until the gains get small. An LLM can generate many variations, but also confident code that is wrong, so on its own it is not a reliable optimiser.

The deep-dive's analogy: **it works like breeding better plants.** A plant breeder plants many seeds, measures every plant, keeps the best ones and cross-breeds them, season after season. They never need to know the genetics in advance: the measurement does the choosing.

- **The breeder picks the crop and the goal.** The engineer supplies a seed program and an evaluator, marking the code to evolve.
- **Many new seeds each season** are Gemini's proposed code diffs. Most are no better; a few are surprising. Flash supplies many ideas, Pro fewer, deeper ones.
- **Measuring every plant the same way**, with a ruler and not opinions, is the automated evaluator. Cheap checks run first.
- **A seed bank with labels** is the program database. It keeps the best and some odd ones worth keeping.
- **Cross-breeding the winners** is the prompt sampler, which puts parents, "inspiration" programs and scores into one prompt.
- **Separate fields** that try different lines and then swap seeds are island populations, so one idea can't take over.
- **Tasting before you sell** is human review. Experts read the winning code, and hardware changes are verified.

## The architecture

![AlphaEvolve architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/29-arch.jpg)

The core loop runs from the database to the sampler, to Gemini, to the diff applier, to the evaluation cascade and back to the database, thousands of times inside an asynchronous pipeline. The engineer supplies the seed, the context and the `evaluate()` code, then reviews what comes out.

| # | Component | What it does |
|---|---|---|
| 1 | Engineer | Picks the problem and sets the goal. |
| 2 | Seed program | Working code. Blocks marked with `# EVOLVE-BLOCK-START` and `# EVOLVE-BLOCK-END` may evolve; the rest is a frozen skeleton. |
| 3 | Explicit context | Optional instructions, equations, code or papers added to prompts. |
| 4 | Program database | Stores scored programs and balances quality with diversity. |
| 5 | Prompt sampler | Builds each prompt from parents, inspirations and their scores. |
| 6 | Gemini 2.0 Flash | Generates a high rate of candidate ideas (breadth). |
| 7 | Gemini 2.0 Pro | Adds occasional higher-quality ideas (depth). |
| 8 | Diff applier | Applies SEARCH/REPLACE diff blocks to the marked code. |
| 9 | Evaluation cascade | Easy stages first; a failure stops evaluation. |
| 10 | Evaluator pool | Runs evaluations in parallel. |
| 11 | Your `evaluate()` | Returns a dict of scalar metrics, all maximised. |
| 12 | Best program | Readable code, not a black box. |
| 13 | Human review | Experts read, verify and approve. |
| 14 | Production | Examples include Borg, a Gemini kernel and a TPU circuit. |

A few details from the [whitepaper](https://arxiv.org/abs/2506.13131) are worth knowing:

- **Diffs, not rewrites.** Gemini answers with SEARCH/REPLACE blocks for small, targeted edits to large files (whole blocks for very short code).
- **Rich prompts.** Each prompt holds earlier solutions with their scores. Optional extras include explicit context, rendered evaluation results and **meta-prompt evolution**, where the LLM also improves its own instructions. The whitepaper's ablations show that removing context or meta prompts hurts results.
- **The model split is not published.** DeepMind says Flash maximises breadth and Pro adds depth, but the paper doesn't publish how requests are divided.
- **The database** combines **MAP-Elites** (keep the best program for each kind of solution) with **island-based populations** (groups that evolve apart). The goal is to improve the best programs while keeping diversity.
- **Optional LLM feedback** can add scores for things code can't measure, such as simplicity.
- **The pipeline is asynchronous**, written with Python's `asyncio`: a controller, LLM samplers and evaluation nodes. The design goal is the number of ideas proposed and evaluated within a compute budget, not the speed of any one step.

AlphaEvolve grew out of [FunSearch](https://deepmind.google/discover/blog/funsearch-making-new-discoveries-in-mathematical-sciences-using-large-language-models/) (December 2023). According to the whitepaper's own comparison, FunSearch evolved a single Python function of 10–20 lines with small LLMs and millions of samples. AlphaEvolve evolves whole files of up to hundreds of lines in any language, with state-of-the-art LLMs, where thousands of samples suffice.

## A task, step by step

![AlphaEvolve walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/29-walk.jpg)

The goal: **"pack jobs onto as few machines as possible"** (bin packing). This is an illustrative trace (our interpretation) using the documented components and the numbers from our kit's offline run, not from DeepMind.

1. The engineer marks the `place()` function with EVOLVE-BLOCK markers and writes `evaluate()`: a lower bound divided by the number of bins used.
2. The seed, a plain first-fit heuristic, is scored once: 0.956, using 317 bins on the benchmark.
3. The seed goes into the database as the first member of every island.
4. A free worker asks for work on island 1.
5. The database returns a parent (usually the island's best) plus inspirations from other islands.
6. The sampler builds one prompt: the parent's code and scores, the inspirations, the task and any added context.
7. Most requests go to the fast model; a smaller share go to the stronger one.
8. The model returns a SEARCH/REPLACE edit: sort the items, largest first, before placing them.
9. The edit is applied inside the marked block only. If the SEARCH text isn't found, the child is dropped.
10. The child program goes to an evaluator.
11. Stage 1 runs one tiny case: every item placed, no bin overfull. Only then does stage 2 run the full benchmark.
12. The child uses 308 bins instead of 317, scoring 0.984. It becomes island 1's new elite and a future parent.
13. Workers keep going in parallel. Now and then the best program migrates to a weaker island.
14. When the budget runs out, the top scorer comes back as plain, readable code.
15. The engineer reads the diff and tests it on unseen data before it ships.

The model never decides whether a change is good. It only proposes a diff. Only the evaluator's score moves a program forward.

## Key design decisions and trade-offs

- **Evolve programs, not answers.** DeepMind cites interpretability, debuggability and easy deployment. Only ideas that code can express are reachable.
- **An automated evaluator is the judge.** A score can't be talked into anything, so hallucinations fail. The whitepaper names the limit plainly: AlphaEvolve only handles problems where an automated evaluator can be written.
- **A Flash and Pro ensemble.** Breadth from the fast model, depth from the strong one, with two models to run and tune. The paper's ablation shows weaker models alone do worse.
- **MAP-Elites and islands.** Diversity avoids getting stuck on one idea, at the cost of compute spent on programs that aren't the best yet.
- **A cascade, cheap stages first.** Broken children fail in seconds. Our interpretation: an idea that is weak on small cases may be cut too early.
- **Humans review the winner.** DeepMind notes the TPU change still had to pass hardware verification. A score is only as good as the evaluator.

## When not to use this pattern, and failure modes

### When not to use it

The first question decides almost everything: without an automatic scorer this pattern has nothing to stand on. Poor fits:

- Product copy, UX or anything judged by taste. No code can score a good onboarding email.
- Problems where one evaluation takes days.
- Code whose quality is "does the team like it".
- Places where a subtly wrong answer is a disaster.

Good fits include scheduling and packing heuristics, kernels with a speed benchmark, and maths problems with a checker. If the search space is small, the deep-dive suggests starting with best-of-N: ask for ten rewrites, time them, keep the fastest.

### Failure modes

An evolutionary search finds every weakness in your evaluator, on purpose or not.

| Failure | What it looks like | What to add in your build |
|---|---|---|
| Gaming the scorer | Code that is fast because it skips work the tests don't check. | Validity checks before any score; a hidden test set. |
| Overfitting the benchmark | Great on the evaluation data, worse in production. | A holdout set the loop never sees; shadow-run first. |
| Unsafe candidate code | An infinite loop, a huge allocation, a deleted file. | A sandbox per run: timeout, memory cap, no network. |
| Evaluation cost blow-up | Each child takes an hour and the budget is gone by noon. | A cheap stage 1 and a hard budget per run. |
| Noisy measurements | Timings vary run to run, so luck wins. | Not documented by DeepMind. Our suggestion: repeat timings, use medians, add a margin. |

## Build a mini version yourself

The kit builds the loop on the OpenAI Agents SDK: a seed with markers, a sandboxed cascade evaluator, an island database and a fast and strong model pair that return structured diffs. Here is the heart of it, condensed:

```python
import os, random
from pydantic import BaseModel
from agents import Agent, Runner

FAST, STRONG = os.getenv("FAST_MODEL"), os.getenv("STRONG_MODEL")
START, END = "# EVOLVE-BLOCK-START", "# EVOLVE-BLOCK-END"

class Edit(BaseModel):
    search: str
    replace: str
class Proposal(BaseModel):
    idea: str
    edits: list[Edit]

RULES = ("Edit ONLY code between EVOLVE-BLOCK markers. Return SEARCH/REPLACE edits; "
         "each `search` must appear exactly once. Goal: raise `score`.")
fast = Agent(name="fast", model=FAST, instructions=RULES, output_type=Proposal)
strong = fast.clone(name="strong", model=STRONG)

def apply(code: str, edits: list[Edit]) -> str | None:
    """Apply diffs inside the block only; the skeleton around it is frozen."""
    head, _, rest = code.partition(START)
    block, _, tail = rest.partition(END)
    for e in edits:
        if block.count(e.search) != 1:
            return None                          # bad diffs never reach the evaluator
        block = block.replace(e.search, e.replace)
    return head + START + block + END + tail

async def child(db, i: int) -> None:
    parent, inspirations = db.sample(i)          # usually the best, sometimes any elite
    agent = strong if random.random() < 0.2 else fast
    res = await Runner.run(agent, build_prompt(parent, inspirations), max_turns=1)
    code = apply(parent.code, res.final_output.edits)
    if code:
        db.add(Program(code, evaluate(code), i)) # only the score decides what survives
```

The full 139-line runnable kit adds a cascade evaluator that runs each candidate in a separate interpreter with a timeout, the island database with migration, an async loop and a human gate before the winner is saved. The PDF also has a seed template, an `evaluate.py` contract, a sandbox script, a checklist and three adapt-it recipes.

**[Get the free AlphaEvolve deep-dive with the full kit →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. Why does the evaluator matter more than the prompt here?**
Only scores move programs forward; the LLM just proposes. A hallucinated idea simply scores zero, so it can't mislead the search. The paper states its own limit: no automated evaluator, no AlphaEvolve.

**2. Why evolve programs instead of searching for answers directly?**
Code is readable, debuggable and easy to deploy, and DeepMind names these benefits. A program generalises to new inputs, while a single answer doesn't. Engineers can review a diff; they can't review a weight matrix.

**3. Each evaluation takes an hour. How do you keep this affordable?**
Use a cascade, so most bad children fail in seconds on small cases. Run evaluators in parallel behind an async controller, so nothing waits. Set a hard budget, and stop when the best score stops improving.

**4. The winning program is fast because it skips work. How do you prevent that?**
Run correctness checks before any score, and give zero if they fail. Keep hidden tests and a holdout set the loop never sees. Use several metrics, plus a human who reads the diff.

The PDF has 22 questions with model answers across fundamentals, design, trade-offs, scaling and cost, safety and behavioural rounds, plus a whiteboard walkthrough for "Design an evolutionary code optimiser like AlphaEvolve".

## Key takeaways

- **The evaluator is the product.** No automatic scorer, no pattern. Write it before any prompt.
- **The model proposes, code judges.** Diffs are applied, run and scored by deterministic code.
- **Keep the best and the different.** MAP-Elites and islands stop the search from collapsing onto one idea.
- **Spend cheap compute first.** A cascade kills broken children in seconds.
- **Discovery and deployment are separate steps.** Holdout data, human review and verification come before anything ships.

## FAQ

### Can I use AlphaEvolve myself?

Google Cloud offered it in private preview in December 2025 and made it [generally available](https://cloud.google.com/blog/products/ai-machine-learning/alphaevolve-is-available-for-everyone) in July 2026. You bring the seed program and the evaluator, which runs on your side, and the service runs the search. Or you can build a small version of the pattern yourself, as the kit does.

### What problems can it not handle?

Anything without an automated evaluator. The whitepaper states this limit directly. Problems judged by taste or by human opinion need a different pattern.

### Is it just FunSearch with a bigger model?

It grew out of FunSearch, but the whitepaper lists bigger changes: whole files instead of a single function, any language instead of Python only, evaluations that can run for hours on accelerators, richer prompts and several metrics at once.

### Is the deep-dive free?

Yes. It is free on the Wingman AI shop as part of the 30-PDF 30 Agentic Architectures pack.

## Sources

- [Google DeepMind: AlphaEvolve: A Gemini-powered coding agent for designing advanced algorithms (14 May 2025)](https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/)
- [AlphaEvolve whitepaper, arXiv 2506.13131 (16 Jun 2025)](https://arxiv.org/abs/2506.13131)
- [Google DeepMind: FunSearch (14 Dec 2023)](https://deepmind.google/discover/blog/funsearch-making-new-discoveries-in-mathematical-sciences-using-large-language-models/)
- [Google Cloud: AlphaEvolve on Google Cloud (Dec 2025)](https://cloud.google.com/blog/products/ai-machine-learning/alphaevolve-on-google-cloud)
- [Google Cloud: AlphaEvolve is available for everyone (Jul 2026)](https://cloud.google.com/blog/products/ai-machine-learning/alphaevolve-is-available-for-everyone)
- [InfoQ: AlphaEvolve generally available (Jul 2026)](https://infoq.com/news/2026/07/alphaevolve-generally-available) (reported)
- [OpenAI Agents SDK: Agents](https://openai.github.io/openai-agents-python/agents/)

## Conclusion

AlphaEvolve shows what an agent looks like when the model is never asked to judge its own work. Gemini proposes, an evaluator scores, a database remembers what worked, and people review the result before it ships. The engineering effort moves from prompts to the evaluator, and that is the part to copy. A good first step is to pick one slow or hand-tuned piece of code at work, write its evaluator this week, and try best-of-N before building the full loop.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

For the patterns shared across all 30 systems, read our overview: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack).
