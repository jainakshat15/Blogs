# How Uber QueryGPT Works: Inside the Narrow-Step Text-to-SQL Architecture

![Uber QueryGPT architecture, deep dive 18 of 30](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/18-cover.jpg)

## Introduction

QueryGPT is Uber's internal tool for turning a plain-English question into SQL. An operations analyst types "completed trips per city yesterday" and gets back a query plus a short explanation of what it does, ready to run in the query editor. Uber described the system in an engineering post in September 2024 ([Uber Engineering](https://www.uber.com/blog/query-gpt/)).

The design is worth studying even if you never build text-to-SQL. Uber's first version used one prompt with similarity search, and it got worse as more tables were added. The fix was to split the work into a chain of narrow LLM steps, where each step picks from a short list and only the last step writes. Uber's post puts the lesson in a heading: "LLMs are excellent classifiers."

If you have built a RAG pipeline in LangChain or a graph in LangGraph, this is a clear, well-documented example of breaking one hard prompt into several easy ones.

**[Get the free QueryGPT deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## QueryGPT at a glance

| Question | Answer |
|---|---|
| **What** | Plain English in, SQL out, with a short explanation of the query. |
| **Who** | Built by Uber's data platform team. In limited release it served some Operations and Support teams: about 300 daily active users. |
| **When** | Proposed at Uber's Generative AI Hackdays in May 2023, then 20+ iterations of the algorithm before the 19 September 2024 post. |
| **Where** | Next to the query editor, over Uber's warehouse: hundreds of thousands of datasets, some tables with more than 200 columns. |
| **Why** | Writing a query by hand takes about 10 minutes, even for experts. Uber runs about 1.2 million interactive queries a month, and Operations writes about 36% of them. |
| **How** | An intent agent picks the business domain, a table agent proposes tables the user confirms, a prune agent drops unused columns, then one call writes the SQL. |
| **Which pattern** | A prompt chain of narrow LLM steps with a human stop, retrieval scoped to a domain, context pruning, and golden-set evals with an LLM judge. |

Key numbers, all from [Uber's September 2024 post](https://www.uber.com/blog/query-gpt/):

- About **10 minutes to write a query by hand, about 3 with QueryGPT** (Uber's estimate)
- About **1.2 million** interactive queries a month on the data platform
- About **300** daily active users in the limited release
- **78%** of those users said it cut the time to write a query

These come from a limited release and carry the 2024 date. Uber has not posted an update since, and it didn't publish an overall SQL accuracy figure.

## The problem it solves

Finding the right tables, columns and joins in a huge warehouse is slow. Uber's first version, built at the Hackdays, tried the obvious approach: embed the question, fetch 3 tables and 7 sample queries by similarity, and let one prompt write the SQL. According to Uber's post, accuracy fell as more tables were onboarded. Some wide schemas took 40,000 to 60,000 tokens on their own, and three of them exceeded the 32K limit of the largest model available then.

The everyday version is a reference librarian. Ask a good librarian a vague question and they don't search the whole building. They ask which subject, walk to the right section, show you two books to check, mark the relevant pages, and only then help you write your answer. QueryGPT copies that:

- "Which subject is this about?" is the **intent agent**.
- Sections with curated shelves are **workspaces**.
- Searching only that section is **scoped retrieval**.
- "These two books, right?" is the **table agent plus a "Looks good?" button**.
- Marking the pages you need is the **column prune agent**.
- Helping write the answer is the **SQL generator**.
- The library checking its own advice with questions it already knows the answer to is **golden-set evals**.

## The architecture

![QueryGPT architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/18-arch.jpg)

Three narrow LLM steps each pick from a short list over context scoped to one domain. A person confirms the tables. Only then does the generator write SQL.

| # | Component | What it does |
|---|---|---|
| 1 | Ops analyst | Asks the question, confirms the tables, runs the SQL. |
| 2 | Intent agent | Maps the question to one or more workspaces. It picks; it doesn't write. |
| 3 | Workspaces | Curated sets of tables and sample SQL per business domain. Uber ships 12 system workspaces (such as Mobility, Core Services, Platform Engineering, IT and Ads), and users can create custom ones. |
| 4 | SQL samples and schemas | Vector search, only inside the chosen domains. |
| 5 | Table agent | Proposes the tables to use. |
| 6 | "Looks good?" | The user confirms with a button or edits the list before any SQL is written. |
| 7 | Full table schemas | Columns and types; some tables are 200+ columns wide. |
| 8 | Column prune agent | Asks an LLM which columns the question needs and drops the rest. Uber says this cut tokens, cost and latency. |
| 9 | Uber instructions | Business rules, for example how to handle dates. |
| 10 | SQL generator | GPT-4 Turbo (1106) with a 128K context, per Uber's post. |
| 11 | SQL plus explanation | The output the user reads, then runs. |
| 12 | Validation agent | **Planned, not shipped** as of the post: it would fix made-up tables and columns. |
| 13 | Golden set and evals | Real questions with verified intent, tables and SQL, scored on five signals. |

The evaluation design is one of the most reusable parts of Uber's post. The golden set is built from real QueryGPT questions. It runs in two flows: **vanilla** (end to end) and **decoupled** (given the right intent and tables, to test later steps alone). Each run is scored on five signals: intent accuracy, table overlap (0 to 1), whether the query runs, whether it returns rows, and LLM-judged similarity to the golden SQL (0 to 1). Uber treats run-to-run swings of about 5% as noise.

## A task, step by step

![QueryGPT walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/18-walk.jpg)

An analyst types: "How many trips were completed in each city yesterday, by vehicle type?" The steps follow Uber's documented flow. Table names and the exact trace are illustrative (our interpretation).

1. The question arrives as plain English.
2. The intent agent, a short LLM call, picks from the workspace list: **Mobility**. Not Ads, not IT.
3. Retrieval is limited to that workspace's tables and sample queries.
4. Vector search finds similar SQL samples and relevant schemas, such as "completed trips per city yesterday".
5. Candidate tables and samples go to the table agent.
6. It proposes `trips` and `cities`, and the pipeline waits for the analyst.
7. The analyst confirms. They could edit the list, for example adding a vehicles table, and their list would win.
8. The full schemas of the confirmed tables go to the prune agent.
9. Of dozens of columns, it keeps the few the question needs: city, status, vehicle, timestamps and join keys.
10. Pruned schemas, the best samples and Uber's SQL instructions go to the generator.
11. One call writes the query and an explanation of what it counts and how dates are handled.
12. The analyst reads the explanation, checks it matches what they meant, and edits if needed.
13. They run it in the query editor under their own data permissions.

Only one step writes SQL, and it runs last on a small, checked context. Every earlier step is a choice from a short list.

## Key design decisions and trade-offs

- **A chain of narrow LLM steps instead of one big prompt.** Uber found its agents worked well on "a small unit of specialized work". The cost is more calls, more latency, and errors that can cascade from one step to the next.
- **Retrieval scoped to curated workspaces.** Far fewer wrong candidates. The cost is that workspaces need owners, and new tables are invisible until someone adds them.
- **The user confirms or edits the tables.** A wrong table means wrong SQL, however good the generator. Our reading: checking two table names takes seconds, while checking 40 lines of SQL takes minutes, so the human check sits where errors are cheapest to spot. The cost is one click per query.
- **Prune columns with an LLM instead of relying on a bigger window.** Uber still hit token-limit errors at 128K with several wide tables. The risk is cutting a needed column. Uber did not publish post-pruning token counts.
- **SQL plus an explanation.** Users can check the meaning before running it. The cost: a fluent explanation can hide a wrong query.
- **Vanilla and decoupled evals.** Decoupled runs show which step failed. The cost is curating golden intent and tables per question by hand.
- **LLM-judged SQL similarity instead of exact match.** Many different queries are correct. A judge can be wrong, so Uber pairs it with "runs" and "returns rows".
- **A limited release to chosen personas.** Uber advises picking users carefully, since they expect high accuracy. The cost is slower reach.

Our one-line summary: many small choices, then one small write.

## When not to use this pattern, and failure modes

### When not to use it

A narrow-step chain pays off when the warehouse is large and split into domains, and users can read SQL or sanity-check results. It is a poor fit for:

- A question asked the same way every week, like weekly revenue by region. Build a dashboard; no LLM needed.
- A startup with a dozen tables. Everything fits in context, so one prompt with retrieval is simpler. Add the chain when accuracy drops as tables grow.
- Executives who need a number, not a query.
- Unowned tables with cryptic column names.
- Writes, deletes or schema changes.
- Sub-second answers on a hot path.

### Failure modes

| Failure | What it looks like | What the design does | What to add |
|---|---|---|---|
| Made-up names | SQL uses `city_name`; the column is `name`. | Uber listed this as an open issue; a validation agent was planned. | Check names against the real schema in code; retry with the error. |
| Runs, but wrong | Returns rows that answer a different question. | Explanation for the user; LLM similarity in evals. | Show the explanation first; flag joins that differ from samples. |
| Data access leak | A query touches tables the user may not see. | Not described in Uber's post. | Run as the user, with their grants. Never a shared service account. |
| Wrong domain | Intent picks Ads for a trips question. | Intent accuracy is an eval signal; users can edit tables. | Log misroutes as new eval cases. |
| Token overflow | Several wide tables exceed the context. | Column pruning; Uber still saw limit errors at 128K. | Cap tables per query. |
| Vague question | "Show me the numbers for last week." | Uber planned a prompt enhancer. | Ask one clarifying question when intent confidence is low. |
| Runaway query | A full scan over billions of rows. | Not described. | Force a LIMIT and a date filter. |

Rule of thumb from the deep-dive: never trust a name the model wrote. Check every table and column against the real schema in code before anyone runs the query.

## Build a mini version yourself

Here is the core of the chain in LangGraph, condensed from the kit. Each node is one narrow call, and `interrupt()` pauses the graph for the "Looks good?" step. `ask()` is a small helper that makes one JSON-mode LLM call.

```python
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.types import interrupt

def intent(s):          # a classifier, not a writer
    menu = {k: w["about"] for k, w in WORKSPACES.items()}
    out = ask(f"Pick workspaces from {menu}. JSON {{\"workspaces\": [..]}}", s["question"])
    return {"workspaces": [w for w in out.get("workspaces", []) if w in WORKSPACES]}

def pick_tables(s):
    out = ask(f"Choose the fewest tables. Tables: {s['candidates']}", s["question"])
    return {"tables": [t for t in out.get("tables", []) if t in s["candidates"]]}

def confirm(s):         # the human "Looks good?" stop
    answer = interrupt({"proposed_tables": s["tables"]})
    return {} if answer == "ok" else {"tables": [t for t in answer if t in s["candidates"]]}

g = StateGraph(Q)
for name, fn in [("intent", intent), ("retrieve", retrieve), ("pick_tables", pick_tables),
                 ("confirm", confirm), ("prune", prune), ("generate", generate),
                 ("check", check)]:
    g.add_node(name, fn)
g.add_edge(START, "intent")
for a, b in [("intent", "retrieve"), ("retrieve", "pick_tables"), ("pick_tables", "confirm"),
             ("confirm", "prune"), ("prune", "generate"), ("generate", "check")]:
    g.add_edge(a, b)
g.add_conditional_edges("check", lambda s: "generate" if s["error"] and s["tries"] < 3 else END,
                        ["generate", END])
app = g.compile(checkpointer=InMemorySaver())   # the checkpointer makes pausing possible
```

The full kit in the free PDF is a ~140-line runnable file (`18_querygpt_pattern.py`, tested on `langgraph` 1.3 with the OpenAI client). It includes two sample workspaces with sample SQL, scoped retrieval, a column prune step that keeps join keys and never empties a table, a generator that returns SQL and an explanation, and a SQL checker. That checker is **our addition**, standing in for the validation agent Uber listed as future work: it allows only `SELECT`, builds an empty copy of the schema, runs `EXPLAIN` to catch made-up names, and feeds the error back for up to three tries. The PDF also has templates, a checklist, and three adapt-it recipes: a log search assistant, a CRM report builder and ticket analytics.

**[Get the free QueryGPT deep-dive →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. Why did Uber split the task into several agents?**
Version 1, one prompt with kNN retrieval, lost accuracy as tables grew. Uber found LLMs work well on "a small unit of specialized work". Each narrow step is also easier to test, tune and replace.

**2. Is QueryGPT an "agent" or a workflow? Does it matter?**
The path is fixed: intent, tables, prune, generate. That is a workflow, where each step is an LLM making one small decision. It matters for design, because fixed steps are easier to test and debug.

**3. Where would you put the human in the loop, and why there?**
At table selection, because it is the riskiest choice and the cheapest to check. Not at the SQL, because long queries are slow to review. Optionally at intent too, when the classifier is unsure.

**4. Why not just use a model with a bigger context window?**
Uber still hit token-limit errors at 128K with several wide tables. Irrelevant columns dilute attention and cost money on every call. Pruning gives a smaller, sharper context for less.

**5. Scores dropped 4% after a prompt change. Roll back?**
Uber treats swings of about 5% as noise, so look at the trend, not one run. Check the decoupled scores to find which step moved. Re-run a few times before deciding.

The PDF has 22 questions with model answers in six groups, plus a whiteboard walkthrough for "Design a text-to-SQL system for a 100,000-table warehouse".

## Key takeaways

- QueryGPT is a **fixed chain of narrow LLM steps**: intent, table choice, column pruning, then one SQL-writing call.
- **Scope retrieval to curated domains** before searching. Raw similarity over the whole warehouse returned poor matches in version 1.
- **Put the human check where errors are cheapest to spot.** Confirming two table names is faster than reviewing a query.
- **Treat context as a budget.** A bigger window did not fix wide schemas; pruning did more.
- **Evaluate each step alone as well as end to end**, with several signals beyond exact match.

## FAQ

### Is QueryGPT available outside Uber?

No. It is an internal tool. Uber described it in a public engineering post, which is the source for the deep-dive.

### What model does QueryGPT use?

Uber's September 2024 post names GPT-4 Turbo (1106) with a 128K context for the generator. Uber hasn't said whether this has changed.

### How accurate is it?

Uber did not publish an overall SQL accuracy figure. It published its evaluation method and the user-reported time savings.

### Did Uber ship the validation agent?

The post listed a validation agent and a prompt enhancer as future work. Uber hasn't posted an update since 2024, so we don't know. The kit includes our own deterministic checker as a stand-in.

### Is the deep-dive free?

Yes. It's free on the Wingman AI shop as part of the 30-PDF 30 Agentic Architectures pack.

## Sources

- [Uber Engineering: QueryGPT, natural language to SQL using generative AI (19 September 2024)](https://www.uber.com/blog/query-gpt/)
- [LangGraph docs: Interrupts (human-in-the-loop)](https://docs.langchain.com/oss/python/langgraph/interrupts)
- [LangGraph docs: Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)
- [SQLite docs: EXPLAIN](https://www.sqlite.org/lang_explain.html)

## Conclusion

QueryGPT's architecture is a lesson in decomposition. When one prompt started failing as the data grew, Uber didn't wait for a bigger model. It pulled each decision into its own small step, scoped the search to curated domains, put a person on the cheapest check, trimmed the context, and measured every step on its own. The same approach applies to any task where one hard prompt is quietly making five decisions at once.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

Read the overview of the full pack: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack)
