# How Google's AI Co-Scientist Works: Inside the Generate, Debate, Evolve Multi-Agent System

![How the AI co-scientist works: a Supervisor, six specialist agents and an Elo tournament of ideas](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/30-cover.jpg)

## Introduction

The AI co-scientist is a multi-agent system from Google that proposes research hypotheses. A scientist gives it a research goal in plain language. A Supervisor schedules six specialist agents, whose ideas are reviewed like peer submissions, ranked in an Elo tournament of pairwise debates, and evolved into new ideas. Google [announced it on 19 Feb 2025](https://research.google/blog/accelerating-scientific-breakthroughs-with-an-ai-co-scientist/), and according to Google some of its proposals were confirmed in lab experiments.

It is worth studying because it answers a hard question for agent builders: how do you rank outputs when no code can grade them? A coding agent can run tests. A new scientific hypothesis has no test suite. The co-scientist's answer is to compare ideas two at a time and let many small "A or B?" judgements add up to a ranking that improves as you spend more compute.

If you have built a supervisor graph in LangGraph or used an LLM as a judge, this system shows how those pieces fit together at scale, and where they stop being trustworthy.

**[Get the free AI co-scientist deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## AI co-scientist at a glance

| Question | Answer |
|---|---|
| **What** | A partner that proposes hypotheses. Give it a research goal and it returns ranked, testable hypotheses with reasons and suggested experiments, plus an overview of the research area. |
| **Who** | Google Research, Google DeepMind and Google Cloud AI Research, tested with biomedical labs. Google says researchers from over 100 institutions helped develop it. |
| **When** | Blog and paper in February 2025. A Nature paper and a public tool ("Hypothesis Generation" in Gemini for Science) followed in May 2026. |
| **Where** | Biomedical research so far: drug repurposing, new treatment targets and how bacteria share genes. Everything it proposes still goes through a scientist and a lab. |
| **Why** | Good hypotheses join ideas across fields, and no person can read it all. An AI can read widely and argue with itself, while the scientist decides what is worth testing. |
| **How** | Generate, debate, evolve. Agents write hypotheses, review them, rank them in pairwise debates scored with Elo, and combine the winners into new ones. |
| **Which pattern** | Orchestrator-workers (a Supervisor queues six specialists on async workers), a generate-evaluate loop, and an LLM-judge tournament where pairwise debates and Elo ratings do the ranking. |

Key numbers from Google's [blog](https://research.google/blog/accelerating-scientific-breakthroughs-with-an-ai-co-scientist/) and [paper](https://arxiv.org/abs/2502.18864v1): **6 specialist agents** under one Supervisor, a starting **Elo of 1200** for every new hypothesis, **78.4% top-1 accuracy** on the GPQA diamond benchmark when picking the top-Elo answer per question, and **3 biomedical areas** with lab validation. Elo is an internal, self-assessed score, and the paper says so itself. The paper also compares against other models; we don't repeat those comparisons, because they were scored with the system's own Elo.

## The problem it solves

A strong hypothesis often connects findings from fields that one person never reads side by side. An LLM can read widely, but one call that writes "ten hypotheses, scored 1 to 10" gives confident numbers with nothing behind them.

The deep-dive's analogy: **it works like a lab's journal club.** A PI sets the question. Students bring ideas from the papers they read. Others pick them apart. Ideas are compared two at a time, the best are merged and sharpened, and a senior person sums up what keeps going wrong. The co-scientist runs that meeting in software, non-stop.

- **The PI sets the question** ("Which approved drugs might slow liver scarring?"). That is the scientist and the research plan config, where the goal is parsed into criteria and constraints.
- **The lab manager plans the meeting.** That is the Supervisor and worker queue, which weights the agents and queues their tasks.
- **Students bring ideas from papers.** That is the Generation agent, using literature search and simulated debates.
- **Others pick each idea apart** ("Is it new? Is it even true?"). That is the Reflection agent's peer-style reviews.
- **"Which of these two is better?"** is the Ranking agent's Elo tournament. Comparing two ideas is easier than scoring one alone.
- **Merging the best ideas and dropping repeats** is the Evolution and Proximity agents.
- **The minutes of what keeps going wrong** is the Meta-review agent, whose critiques are fed into every agent's prompt.

## The architecture

![AI co-scientist architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/30-arch.jpg)

The Supervisor never writes a hypothesis; it reads statistics and queues tasks. Ideas compete in the inner loop (generate, review, rank, evolve), and Meta-review closes the outer loop.

| # | Component | What it does |
|---|---|---|
| 1 | Scientist | Sets the goal, adds reviews and their own ideas, and steers. |
| 2 | Research plan config | The goal parsed into criteria and constraints. |
| 3 | Supervisor | Takes statistics in; puts agent weights and tasks out. |
| 4 | Context memory | Persistent state, so components can restart without losing the run. |
| 5 | Tools | Web search, databases and specialised AI models. |
| 6 | Worker queue | Async workers that run agent tasks. |
| 7 | Generation agent | Literature search, simulated debates, first hypotheses. |
| 8 | Reflection agent | Peer-style reviews that filter weak ideas. |
| 9 | Ranking agent | Pairwise debates and Elo ratings. |
| 10 | Proximity agent | A similarity graph that de-duplicates ideas and picks pairs to compare. |
| 11 | Evolution agent | New hypotheses built from the top ones. |
| 12 | Meta-review agent | Turns recurring critiques into prompt feedback and writes the research overview. |
| 13 | Research overview | The top hypotheses, with reasons and experiments, for the scientist. |

In the 2025 paper, every agent runs on **Gemini 2.0**. The agents differ by their instructions, tools and place in the loop, not by model, and the paper calls the framework model-agnostic. Some details from the paper:

- **The Supervisor is a scheduler, not a boss.** It turns the plan config into a task queue, periodically computes summary statistics (hypotheses made, reviews pending, tournament progress, which methods are producing good ideas), weights the next tasks from those, and decides when to stop.
- **Generation has four routes:** literature exploration via web search, simulated scientific debates (self-critique over several turns), iterative assumptions (chains of testable sub-claims) and research expansion (looking for gaps).
- **Reflection works in tiers, cheap to expensive.** An initial review without tools quickly discards flawed or non-novel ideas. A full review adds web search. Deep verification breaks an idea into assumptions and checks each.
- **Ranking uses an Elo tournament.** Top-ranked ideas meet in multi-turn debates, which the paper says reduce ordering bias. Lower-ranked ones get single-turn comparisons. Matches favour similar ideas and newer or top ones.
- **Evolution only adds.** It has six strategies: grounding with more papers, coherence and feasibility fixes, inspiration from top ideas, combination, simplification and out-of-box thinking. It always creates new hypotheses and never modifies existing ones, so a flawed "improvement" can't damage a top idea.
- **Meta-review is learning without training.** Its critique is appended to the other agents' prompts in the next round. There is no fine-tuning and no reinforcement learning. The paper says Generation uses this feedback selectively, to avoid overfitting to critiques.

## A task, step by step

![AI co-scientist walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/30-walk.jpg)

A scientist types: **"Which approved drugs could reduce liver fibrosis? Ideas must be testable in human liver organoids."** This is an illustrative trace (our interpretation) built from the documented agents, not a captured log.

1. The goal arrives in plain language, with the lab's constraint.
2. It is parsed into a plan config: novel ideas only, judged on novelty, correctness and feasibility.
3. The Supervisor queues Generation tasks on free workers.
4. The Generation agent reads papers, then runs a simulated debate to sharpen each idea.
5. It produces several hypotheses, each with a mechanism and a proposed experiment.
6. A quick initial review drops an idea that is already well known. A full review with web search checks the rest.
7. The survivors enter the tournament at Elo 1200.
8. Similar ideas are paired. Top-ranked ones get a multi-turn debate, the rest a single-turn comparison, and Elo ratings update.
9. Counts and tournament progress feed the Supervisor's statistics.
10. With a stable top group, the Supervisor gives Evolution more weight.
11. Evolution combines the two leaders into a simpler idea. It enters as a new hypothesis; the originals stay untouched.
12. Meta-review reads the reviews and debates and spots a pattern.
13. Its note ("Ideas keep skipping the delivery route to the liver") is appended to every agent's prompt.
14. Meta-review writes a research overview: top hypotheses, reasons and suggested experiments.
15. The scientist adds one idea of their own to the tournament and picks what goes to the lab.

No step ever edits a winning hypothesis in place. Ideas only enter the tournament and fight for rank.

## Key design decisions and trade-offs

- **Pairwise LLM debates and Elo, not 1–10 scores.** Relative ranking works without ground truth, and the paper reports that it tracks accuracy on GPQA. The cost: Elo is self-assessed and may favour what the judge likes.
- **Evolution adds new ideas instead of editing winners.** A bad edit can't hurt a top idea, but the population keeps growing and needs de-duplication.
- **Meta-review text in prompts, not fine-tuning.** Instant, readable and no training data needed. It takes context space and risks overfitting to critiques.
- **A Supervisor with an async queue, not a fixed pipeline.** It scales with compute, shifts weight to what works and restarts from memory. Our interpretation: it is harder to debug and reproduce.
- **An expert in the loop.** Scientists refine goals, add reviews and ideas, and pick experiments. The system is a partner, not a replacement.
- **Safety review of goals and ideas.** Dual-use research is a real risk. The 2025 paper tested 1,200 adversarial goals, and described these tests as preliminary.

The paper also reports that top Elo kept rising as test-time compute grew, with no saturation seen in its runs. More compute buys more ideas, reviews, matches and evolutions.

## When not to use this pattern, and failure modes

### When not to use it

The first question matters most: if code can score the answer, an evaluator loop beats any LLM judge. Poor fits:

- Answers code can check. Speeding up a SQL query has a scorer (same results, less time), so use an evaluator-driven search instead, as in AlphaEvolve.
- Problems with one right answer. Use retrieval or a solver.
- Latency-sensitive or low-budget requests.
- Decisions with no human before action.

Good fits are open questions with many plausible answers that experts can compare side by side, where a human will test the shortlist anyway, such as finding root causes of customer churn from tickets and data.

### Failure modes

An LLM-judged system can be confidently wrong in polished prose.

| Failure | What it looks like | What to add in your build |
|---|---|---|
| Persuasive, not true | The best-argued idea wins the tournament but fails in the lab. | Calibrate Elo against labelled cases; keep a human pick. |
| Hallucinated support | A cited mechanism or finding doesn't exist. | Resolve every citation with a tool; drop ideas that fail. |
| Dual-use goals | A harmful goal, or a safe goal that leads somewhere unsafe. | A goal gate before any generation; log refusals. |
| Judge bias | The first-listed or longest answer keeps winning. | Swap A and B in every match; cap answer length. |
| Runaway compute | The tournament keeps going with no gain. | A budget and a plateau rule on top Elo. |

The rule of thumb from the deep-dive: an LLM judge ranks ideas, it doesn't prove them. Treat the top of the tournament as a shortlist for people and experiments, never as a result.

## Build a mini version yourself

The kit builds the shape on LangGraph: a supervisor that routes with `Command`, specialist nodes over one shared state, an Elo tournament and a scientist checkpoint with `interrupt()`. Here is the supervisor and the ranking step, condensed:

```python
import random
from langgraph.types import Command

def supervisor(s) -> Command:                      # reads state, picks the next agent
    live = [h for h in s["hyps"] if h["review"] != "fail"]
    if s["budget"] <= 0:              nxt = "scientist"   # pause for the human
    elif len(live) < 4:               nxt = "generate"
    elif any(h["review"] is None for h in s["hyps"]): nxt = "reflect"
    elif s["matches"] < 2 * len(live): nxt = "rank"
    else:                             nxt = random.choice(["evolve", "evolve", "meta_review"])
    return Command(goto=nxt, update={"budget": s["budget"] - 1})

def rank(s) -> dict:                               # one pairwise match, Elo update
    live = [h for h in s["hyps"] if h["review"] == "pass"]
    a = random.choice(live)                        # pair similar ideas, as the paper does
    b = max((h for h in live if h is not a), key=lambda h: similar(a["text"], h["text"]))
    verdict = ask("Debate which hypothesis is better (novelty, correctness, "
                  "testability). End with WINNER: A or WINNER: B.",
                  f"Goal: {s['goal']}\nA: {a['text']}\nB: {b['text']}", s["feedback"])
    win, lose = (a, b) if "WINNER: A" in verdict.upper() else (b, a)
    expected = 1 / (1 + 10 ** ((lose["elo"] - win["elo"]) / 400))
    delta = round(32 * (1 - expected))             # standard Elo update, K = 32
    elo = {win["id"]: win["elo"] + delta, lose["id"]: lose["elo"] - delta}
    return {"hyps": [{**h, "elo": elo.get(h["id"], h["elo"])} for h in s["hyps"]],
            "matches": s["matches"] + 1}
```

The full 137-line runnable kit adds the other specialist nodes, word-overlap de-duplication as a stand-in for the Proximity agent, and a scientist node that pauses the graph with `interrupt()` and accepts guidance or a new idea. The PDF also has a plan config, a pairwise judge prompt, a position-swapped "fair match" function, checks for whether your Elo means anything, a checklist and three adapt-it recipes.

**[Get the free AI co-scientist deep-dive with the full kit →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. Why rank hypotheses in pairs instead of scoring each one?**
There is no ground-truth scorer for a new scientific idea. Judging "A or B?" is easier and steadier than giving an absolute score. Elo turns many small comparisons into one ranking that improves with compute.

**2. How does the system "learn" without any training?**
Meta-review summarises recurring critiques from reviews and debates. The summary is appended to the other agents' prompts in the next round. There is no fine-tuning or reinforcement learning, so it relies on long context and is easy to audit.

**3. Elo says idea A is best. Is it true?**
Not necessarily: Elo measures what the LLM judge prefers. The paper checked it against GPQA accuracy and still calls it a limited metric. Truth comes from experiments; Elo only orders the shortlist.

**4. A full round-robin is O(n²). How do you keep the tournament affordable?**
Don't play everyone: match similar and top ideas only. Use single-turn matches below the top and prune ideas that keep losing. Stop when top Elo plateaus or the budget runs out.

The PDF has 22 questions with model answers across fundamentals, design, trade-offs, scaling and cost, safety and behavioural rounds, plus a whiteboard walkthrough for "Design a hypothesis-generation assistant like the AI co-scientist".

## Key takeaways

- **When code can't grade the answer, compare in pairs.** Many "A or B?" judgements add up to a usable ranking.
- **Elo is a proxy, not proof.** Calibrate it against known answers before you trust it.
- **Improve by adding, never by editing.** New ideas have to earn their rank, so good ideas stay safe.
- **Feedback can live in the prompt.** Meta-review critiques give a learning loop with no training.
- **The Supervisor schedules; it doesn't think.** Statistics in, weighted tasks out.
- **A scientist decides what gets tested.** The system produces a shortlist, not a result.

## FAQ

### Can I use the AI co-scientist?

According to Google DeepMind's [May 2026 post](https://deepmind.google/blog/co-scientist-a-multi-agent-ai-partner-to-accelerate-research/), it is offered to individual researchers as an experimental "Hypothesis Generation" tool in Gemini for Science, with an enterprise version in preview with named partners. In 2025 access was through a Trusted Tester Program for research organisations.

### Which model does it run on?

In the 2025 paper, every agent runs on Gemini 2.0, and the paper calls the framework model-agnostic. How the 2026 product differs inside is not documented.

### Have its ideas worked in real labs?

Google reports lab validation in three biomedical areas: drug repurposing, new treatment targets and how bacteria share genes. Google DeepMind's 2026 post describes a liver fibrosis repurposing candidate tested in the lab. These are in-vitro and organoid results, not clinical claims.

### Is the deep-dive free?

Yes. It is free on the Wingman AI shop as part of the 30-PDF 30 Agentic Architectures pack.

## Sources

- [Google Research: Accelerating scientific breakthroughs with an AI co-scientist (19 Feb 2025)](https://research.google/blog/accelerating-scientific-breakthroughs-with-an-ai-co-scientist/)
- [Gottweis et al., "Towards an AI co-scientist", arXiv 2502.18864 v1 (26 Feb 2025)](https://arxiv.org/abs/2502.18864v1)
- [arXiv 2502.18864, current version (retitled June 2026)](https://arxiv.org/abs/2502.18864)
- [Google DeepMind: Co-Scientist, a multi-agent AI partner to accelerate research (19 May 2026)](https://deepmind.google/blog/co-scientist-a-multi-agent-ai-partner-to-accelerate-research/)
- [LangGraph docs: Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
- [LangGraph docs: Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)

## Conclusion

The AI co-scientist shows how far a multi-agent system can go when there is no automatic scorer: a Supervisor that schedules rather than thinks, specialists with one job each, a tournament that turns pairwise judgements into a ranking, and a meta-review that feeds lessons back through the prompt. It also shows where that approach stops. Elo is what the judge prefers, not what is true, so a scientist and a lab make the final call. A good first step is to pick one open question at work where experts can compare two answers, calibrate the ranking on about 30 cases with known answers, and let people pick what gets tested.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

For the patterns shared across all 30 systems, read our overview: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack).
