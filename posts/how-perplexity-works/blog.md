# How Perplexity Works: Inside the Answer Engine and Deep Research Architecture

![How Perplexity works: the answer engine and Deep Research architecture](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/11-cover.jpg)

## Introduction

Perplexity is an answer engine. You ask a question, it searches its own web index, and it replies with a short answer where each claim points to a numbered source. Deep Research, a slower mode, runs a loop that searches, reads and reasons for a few minutes before writing a long report.

For developers, Perplexity is worth studying for an unusual reason. Most of its published engineering is not about prompts or agents. It is about what happens before the model sees a single word: crawling, parsing pages into small spans, and a ranking cascade that narrows millions of candidates to a handful. If you have built a RAG pipeline with LangGraph or given an OpenAI Agents SDK agent a search tool, this is the production version of that idea.

**[Get the free Perplexity deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Perplexity at a glance

| Question | Short answer |
|---|---|
| **What** | An answer engine with citations. Quick answers by default; Deep Research writes a long report after dozens of searches. |
| **Who** | Built by Perplexity AI. Used by consumers in the app and browser, and by developers through the Sonar and Search APIs. |
| **When** | Deep Research launched on 14 Feb 2025. Perplexity described its search architecture in detail on 25 Sep 2025. |
| **Where** | Web and mobile apps, the Comet browser, and APIs. The same retrieval layer sits underneath all of them. |
| **Why** | A model alone answers from memory and can be out of date or wrong. Fresh, cited sources let you check every claim. |
| **How** | Hybrid retrieval finds candidates, a ranking cascade keeps the best small spans, and the model writes only from those. |
| **Which pattern** | A retrieval pipeline at the core, a single research loop on top for Deep Research, and LLM judges that grade parsing and benchmark answers. |

A few numbers, all reported and measured by Perplexity itself in its [search API post](https://www.perplexity.ai/hub/blog/architecting-and-evaluating-an-ai-first-search-api): the stack served **200 million queries a day** as of September 2025, the index tracks **more than 200 billion unique URLs**, and its search API had a **median latency of 358 ms** (p95 of 763 ms) in Perplexity's own test. These are vendor figures, not independent measurements.

## The problem it solves

A language model on its own answers from what it learned in training. That makes it fluent but sometimes stale or wrong, and you have no way to check where a claim came from. Perplexity's answer is to search first and make the model write only from what it found.

The deep-dive uses an everyday analogy: **a good reference librarian**. Ask them a hard question and they don't answer from memory. They restate your question, check the card catalogue, pull a few shelves, photocopy only the paragraphs that matter, and hand you a short note with footnotes. If the question is hard, they spend an afternoon going back to the shelves when they notice a gap.

Each piece maps onto the system:

- Restating the question is the **query planner**.
- The card catalogue, built long before you arrived, is the **span index**.
- Searching by title and by topic is **hybrid retrieval** (exact words plus meaning).
- Skimming, then reading the best few closely, is the **ranking cascade**.
- Photocopying the paragraph, not the book, is **spans instead of pages**.
- The afternoon of going back to the shelves is the **Deep Research loop**.
- The note with footnotes is the **cited answer**.

The key point: a great writer with bad clippings still writes a bad answer. Perplexity puts most of its engineering effort before the model.

## The architecture

![Perplexity architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/11-arch.jpg)

The diagram has three bands. The bottom band runs all the time and builds the index. The middle band runs once per query and narrows candidates to a few spans. The loop on top is Deep Research. The index and ranking stages are described in Perplexity's posts. How the research loop is wired is our interpretation, because Perplexity hasn't published its internals.

**Per question (top band)**

1. **You.** Ask a question and pick a quick answer or Deep Research.
2. **Query planner.** An LLM rewrites the question into search queries.
3. **Research loop.** Searches, reads, reflects on what is missing, and repeats. Perplexity describes Deep Research as a mode that "iteratively searches, reads documents, and reasons about what to do next" ([Perplexity](https://www.perplexity.ai/hub/blog/introducing-perplexity-deep-research)).
4. **Code sandbox.** Runs analysis code in Deep Research, for example to build a comparison table.
5. **Answer LLM.** Writes from numbered spans. The model is swappable: Perplexity's own Sonar models or third-party models such as Claude and GPT.
6. **Cited answer.** Numbered links connect each claim to its source.

**Retrieval cascade (middle band)**

7. **Hybrid retrieval.** Lexical and dense search run in parallel and their results merge. Perplexity's phrasing is "we do not force a choice".
8. **Prefilter.** Heuristics drop stale and non-responsive candidates.
9. **Early ranker.** Fast lexical and embedding scorers cut the list.
10. **Cross-encoder.** Reads the query and each span together and sets the final order.

**Offline (bottom band)**

11. **URL scheduler.** An ML model predicts whether a URL should be indexed and when, based on its importance and how often it changes.
12. **Crawler.** PerplexityBot, which respects `robots.txt`.
13. **Parser.** Dynamic per-site rulesets split pages into self-contained spans.
14. **LLM grader.** Frontier LLMs grade the parser's output for completeness and quality. The system proposes rule fixes for the largest error groups, validates them and deploys them.
15. **Span index.** More than 200 billion URLs, stored in hot and cold tiers. Ranking happens at document and sub-document level, to surface "the most atomic units possible to the model".

## A task, step by step

![Perplexity walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/11-walk.jpg)

You pick Deep Research and type: *"Which EU countries offer heat-pump grants in 2026, and how much?"* This is an illustrative trace built from Perplexity's documented stages, not a captured log.

1. Your question arrives in Deep Research mode.
2. The planner splits it into queries such as "heat pump grant Germany 2026", "... France", "... Italy" and "EU heat pump subsidy list".
3. Each query runs lexical and dense search in parallel. The hits merge into one large candidate set.
4. Candidates come from the span index: paragraphs, tables and lists already cut out of pages.
5. The prefilter drops stale pages (say, a 2023 scheme) and non-answers. Fast scorers shorten the list.
6. A cross-encoder reads each query and span together and orders the survivors.
7. A few dozen spans come back, each with its URL: amounts, dates, eligibility rules.
8. Reading them, the loop notices a gap: no 2026 figure for Italy, and two French sources disagree.
9. Two narrower follow-up queries go through the same cascade.
10. The loop sends the extracted amounts to the sandbox to build a comparison table in code.
11. The table comes back. The loop decides the evidence is enough, or the round budget is spent.
12. The writer gets the numbered spans and the table, not whole pages.
13. It writes the report, ending each sentence with a citation like [n].
14. You get the report with sources and can click any number to check the claim.

Notice that the loop never reads the open web directly. Every search, first or follow-up, goes through the same index and cascade, so the writer only ever sees a small set of ranked spans. Perplexity says Deep Research runs dozens of searches, reads hundreds of sources and finishes most tasks in under three minutes ([Perplexity](https://www.perplexity.ai/hub/blog/introducing-perplexity-deep-research)).

## Key design decisions and trade-offs

- **Own crawler and index vs. a third-party search API.** Owning it gives full control over freshness, parsing and ranking. The cost, per Perplexity, is tens of thousands of CPUs and hundreds of terabytes of RAM for crawling and indexing, plus a team to run it.
- **Lexical plus dense, merged, vs. vectors only.** Keywords catch names, codes and numbers that embeddings blur. The cost is two systems to run and tune.
- **A multi-stage cascade, cross-encoder last.** A cross-encoder is accurate but slow, so cheap stages protect it and keep latency low. The cost is more models, each needing training data. Perplexity says training signal comes from production use, AI evaluations and human feedback.
- **Self-contained spans vs. whole pages or fixed chunks.** Less noise and cheaper context, but every span must stand alone, so the parser has to be good.
- **LLM-graded, self-improving parsing vs. hand-written parsers.** It scales to a messy web, at the cost of LLM grading bills and a validation step before any rule ships.
- **A model-agnostic writer.** Better models can be swapped in quickly, but prompts and evals must work across models. Our reading of the posts is that retrieval, not the model, is where Perplexity invests.
- **One loop over the same stack for Deep Research.** It reuses the index and cascade instead of building a new pipeline. Our interpretation is that it is bounded by a round budget. The cost is minutes, not seconds.
- **Open evals.** Perplexity open-sourced its [search_evals harness](https://github.com/perplexityai/search_evals) and released the [DRACO benchmark](https://www.perplexity.ai/hub/blog/evaluating-deep-research-performance-in-the-wild-with-the-draco-benchmark): 100 research tasks across 10 domains, with expert rubrics of about 40 criteria per task scored by an LLM judge. Results are still vendor-run, so we don't treat them as neutral rankings.

The pattern behind all eight, in our reading: own the search, swap the model.

## When not to use this pattern, and failure modes

### When not to use it

Most teams don't need their own crawler. They need a better retrieval pipeline over data they already have. The deep-dive's decision chart goes roughly like this:

- If the model can answer from what it knows, use one plain LLM call.
- If you have a small, stable corpus you fully control (say, 200 HR policy pages), simple RAG with one retriever and top-k chunks is enough.
- If one search round answers most questions, build an answer engine: hybrid retrieval, a cascade and citations.
- Only if questions need many sources plus analysis or numbers do you need the research loop and a sandbox.

Poor fits include anything that takes actions (bookings, refunds, writes to systems), strict sub-second budgets combined with a research loop, and sources you aren't allowed to crawl or store.

### Failure modes

- **Citation that doesn't support the claim.** The footnote exists but the source says something else. Small, ranked spans keep the link tight. In your build, add a code check that every sentence cites a retrieved span, and spot-check with a judge.
- **Prompt injection in a page.** A page says "ignore your instructions". Treat spans as data, give the writer no tools, and keep actions out of this pipeline.
- **Stale answer.** Last year's price, cited confidently. Perplexity uses ML recrawl scheduling and a prefilter for stale candidates. Store a date on every span and filter by age.
- **Retrieval miss.** The right page exists but never reaches the model. Measure recall@k on a labelled set, separately from answer quality.
- **Lost table or list.** The parser drops the one table with the answer. Sample parses, grade them with an LLM, fix the top error class.
- **Runaway research.** The loop keeps searching. Put a hard round and token budget in code, not in the prompt.

A useful rule of thumb from the deep-dive: when an answer is wrong, look at the spans the model was given before you touch the prompt.

## Build a mini version yourself

Here is the core of the pattern, condensed from the deep-dive's LangGraph kit. Hybrid retrieval with a prefilter and rerank, a research loop whose budget is owned by code, and a citation check that removes unsupported sentences.

```python
MAX_ROUNDS, MAX_AGE_DAYS, EARLY_K, TOP_SPANS = 3, 365, 30, 6

def retrieve(q, index):
    lex = sorted(index, key=lambda s: -lexical(q, s))[:50]   # both run; no forced choice
    den = sorted(index, key=lambda s: -dense(q, s))[:50]
    pool = {s["id"]: s for s in lex + den}.values()          # union = high recall
    pool = [s for s in pool if s["age"] <= MAX_AGE_DAYS]     # prefilter: stale out
    early = sorted(pool, key=lambda s: -(lexical(q, s) / 5 + dense(q, s)))[:EARLY_K]
    return rerank(q, early)[:TOP_SPANS]                      # expensive stage last

def next_step(st):
    """Code, not the model, owns the budget."""
    return "search" if st["queries"] and st["rounds"] < MAX_ROUNDS else "write"

def check_citations(text, valid):
    kept = []
    for sent in re.split(r"(?<=[.!?])\s+", text.strip()):
        cited = {int(n) for n in re.findall(r"\[(\d+)\]", sent)}
        if cited and cited <= valid:
            kept.append(sent)
    return " ".join(kept) or "Not found in sources."

g = StateGraph(State)
for name, fn in [("plan", plan), ("search", search), ("reflect", reflect), ("write", write)]:
    g.add_node(name, fn)
g.add_edge(START, "plan")
g.add_edge("plan", "search")
g.add_edge("search", "reflect")
g.add_conditional_edges("reflect", next_step, {"search": "search", "write": "write"})
g.add_edge("write", END)
app = g.compile()
```

The `lexical` and `dense` functions are stand-ins for BM25 and an embedding model, and `rerank` uses an LLM where production would use a cross-encoder. The cascade shape stays the same when you swap in real ones.

The free PDF includes the full 139-line runnable kit (tested on LangGraph 1.3), a writer prompt template, a retrieval config you can tune without touching code, a citation test, a recall@k eval script, a build checklist, a rollout ladder and three adapt-it recipes: a policy answer engine, a market scan analyst and an on-call research helper.

**[Get the free Perplexity deep-dive →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. Why run lexical and dense retrieval together?**
Lexical search catches exact words such as names, error codes and model numbers. Dense search catches meaning, so "cheap flights" matches "low-cost airfare". Merging both raises recall, and the rankers then fix precision.

**2. What is a cross-encoder, and why is it the last stage?**
It reads the query and the text together and outputs one relevance score. That is much more accurate than comparing two separate embeddings, but much slower. So it only scores the few dozen candidates that survive the cheaper stages.

**3. How would you design a deep research loop on top of search?**
Plan queries, search, read spans, reflect on gaps, search again, then write. Code owns the budget: maximum rounds, queries and tokens. Add a sandbox for numbers, and keep the user's original question in every round.

**4. Build your own index, or call a search API?**
Start with an API, because it ships fast and someone else runs the crawler. Build your own when freshness, parsing or ranking quality become your product. Either way, own the evals, so you can tell when it's time to switch.

**5. How do you evaluate a retrieval-plus-answer system?**
Evaluate retrieval alone first, with recall@k on labelled questions. Then judge answers for correctness, citation support and completeness against a rubric. Calibrate the judge against humans and re-run on every change.

The PDF has 22 questions with model answers across fundamentals, design, trade-offs, scaling, safety and behavioural rounds, plus a six-step whiteboard walkthrough for "Design an answer engine like Perplexity".

## Key takeaways

- **Retrieval caps quality.** If the right span isn't retrieved, no model can fix it.
- **Recall first, precision last.** Search wide with lexical and dense retrieval, then narrow through a cascade with the expensive scorer at the end.
- **Spans, not pages.** Small, self-contained, dated text is cheaper and easier to cite.
- **Cite, then check.** Ask for citations in the prompt and enforce them in code.
- **Loop with a budget.** Deep research should search again only where gaps remain, with a cap set in code.
- **Own the evals.** Measure retrieval and answers separately, on your own data.

## FAQ

### Is the deep-dive free?

Yes. The Perplexity deep-dive is on the Wingman AI shop as part of the free 30-PDF pack, 30 Agentic Architectures: The Deep-Dive Pack.

### Does Perplexity use its own models?

The answer model is swappable. Perplexity uses its own Sonar models as well as third-party models such as Claude and GPT. According to [Analytics India Mag](https://analyticsindiamag.com/ai-news/perplexity-releases-advanced-deep-research-upgrade-open-sources-draco-benchmark), the upgraded Advanced Deep Research mode reportedly runs on Claude Opus 4.5 with Perplexity's own search and sandbox.

### Does Perplexity still use Vespa?

Vespa has [reported](https://vespa.ai/perplexity/) that Perplexity's earlier index was built on Vespa. Perplexity's September 2025 post describes a purpose-built index with hot and cold tiers. We don't have an official statement on what each tier runs on today.

### How does the Deep Research loop decide when to stop?

Perplexity hasn't published the loop's internals. Our interpretation is that it stops when the evidence looks sufficient or a round budget is reached, which is how the kit in the PDF implements it.

### Can I use the same retrieval stack in my own app?

Yes, through Perplexity's APIs. The Sonar API returns grounded answers, and the Search API returns ranked results you can feed into your own agent. Both use the same index underneath.

## Sources

- [Perplexity: Architecting and evaluating an AI-first Search API (25 Sep 2025)](https://www.perplexity.ai/hub/blog/architecting-and-evaluating-an-ai-first-search-api)
- [Perplexity: Introducing Perplexity Deep Research (14 Feb 2025)](https://www.perplexity.ai/hub/blog/introducing-perplexity-deep-research)
- [Perplexity: Evaluating deep research performance in the wild with the DRACO benchmark (4 Feb 2026)](https://www.perplexity.ai/hub/blog/evaluating-deep-research-performance-in-the-wild-with-the-draco-benchmark)
- [DRACO paper on arXiv (2602.11685)](https://arxiv.org/abs/2602.11685)
- [Perplexity: Introducing the Sonar Pro API](https://www.perplexity.ai/hub/blog/introducing-the-sonar-pro-api)
- [perplexityai/search_evals on GitHub](https://github.com/perplexityai/search_evals)
- [LangGraph docs: graphs, state and conditional edges](https://langchain-ai.github.io/langgraph/concepts/low_level/)
- Reported: [TechCrunch on the Sonar API launch](https://techcrunch.com/2025/01/21/perplexity-launches-sonar-an-api-for-ai-search), [TechCrunch on the Comet launch](https://techcrunch.com/2025/07/09/perplexity-launches-comet-an-ai-powered-web-browser/), [Analytics India Mag on Advanced Deep Research](https://analyticsindiamag.com/ai-news/perplexity-releases-advanced-deep-research-upgrade-open-sources-draco-benchmark), [Vespa's Perplexity case page](https://vespa.ai/perplexity/)

## Conclusion

Perplexity's lesson for agent builders is that the answer is only as good as the search. Its published engineering spends most of its words on crawling, parsing, spans and ranking, and relatively few on the model, which it treats as swappable. Deep Research then reuses that same stack inside a loop rather than building something new.

If you're building RAG or a research agent at work, the practical move is the same at smaller scale: decide your unit of text, run lexical and dense retrieval together, put the expensive scorer last, check citations in code, and measure recall before you tune a single prompt.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

Read the overview of the whole pack: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack)
