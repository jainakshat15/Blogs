# How DoorDash Dasher Support Works: RAG Over Solved Cases and a Two-Tier Guardrail

![How DoorDash Dasher Support works: retrieval over solved cases and a two-tier guardrail](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/22-cover.jpg)

## Introduction

DoorDash built a RAG chatbot to help Dashers, its delivery drivers, with problems on the road: missing pay, app trouble, questions about deliveries. On its own, a support chatbot is not new. What makes this one worth studying is the guardrail. As reported, DoorDash runs a cheap check on every reply and an expensive LLM check only on the replies that look wrong.

One note on sources before we start. DoorDash's own engineering posts returned an HTTP 403 to our fetcher, so the architecture in this article comes from [ZenML's LLMOps summary](https://www.zenml.io/llmops-database/rag-based-dasher-support-automation-with-llm-guardrails-and-quality-monitoring) of DoorDash's 2024 post and from [InfoQ's 2026 article](https://www.infoq.com/news/2026/03/doordash-llm-chatbot-simulator/) on the follow-up work. We label the details as reported throughout. Treat the specifics as provisional until you check them against DoorDash's own posts.

If you build support bots with LangGraph, RAG or the OpenAI Agents SDK, the core idea transfers directly: spend your expensive checks only where there is doubt.

**[Get the free DoorDash Dasher Support deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## DoorDash Dasher Support at a glance

| Question | Answer |
|---|---|
| **What** | A support chatbot for delivery drivers. It answers questions about pay, the app and deliveries, using past resolved cases and the help articles that fixed them. |
| **Who** | Built by DoorDash, used by Dashers, who are independent contractors. The system reportedly assists "thousands of Dashers daily", with human agents behind it. |
| **When** | DoorDash described the RAG system, guardrail and judge in 2024 (a search listing dates the post 17 September 2024). A 2026 follow-up, reported by InfoQ on 13 March 2026, added a chatbot simulator. |
| **Where** | Inside the Dasher support flow. Before it, a flow-based system reportedly resolved only a small subset of issues automatically, and the knowledge base was hard to search and English-only. |
| **Why** | Wrong answers about pay are costly. A made-up policy or a promise about pay hurts trust and can break rules, so every reply must be grounded in the knowledge base before it is sent. |
| **How** | Summarise the chat, retrieve similar solved cases, draft from their articles, then run a cheap similarity check. Only flagged drafts get an LLM evaluator. |
| **Which pattern** | A fixed retrieval pipeline, plus tiered guardrails with a human fallback, plus an offline LLM judge and regression tests. |

The headline numbers are DoorDash's own claims as reported by ZenML: **90% fewer hallucinations** and **99% fewer severe compliance issues** after the guardrail ([ZenML](https://www.zenml.io/llmops-database/rag-based-dasher-support-automation-with-llm-guardrails-and-quality-monitoring)). No baselines were given, so these figures can't be put in context. The models used and the escalation rate are not disclosed.

## The problem it solves

A support bot that answers from a knowledge base has two jobs. It must find the right article for a messy, multi-turn chat, and it must not say anything the article doesn't. The second job is the hard one at volume. A single heavier guardrail model on every message was reportedly too slow and costly. Checking nothing is not an option when the topic is someone's pay.

The everyday analogy from the deep-dive: picture a support desk. A rep looks up how similar calls were solved and drafts an answer from the binder. A quick checker compares it with the binder. Only if something looks off does a supervisor read it closely. If it is still wrong, a senior agent takes the call. Once a week, someone reviews recorded calls and fixes the binder.

| A well-run help desk | Inside Dasher Support |
|---|---|
| The rep notes the real issue | Issue summariser |
| The rep finds similar solved tickets | Case retriever and knowledge base (KB) |
| Answer only from the binder | Prompt template and response LLM |
| A quick check against the binder | Tier 1: semantic similarity |
| A supervisor reads the odd ones | Tier 2: LLM evaluator |
| A senior agent takes over | Human fallback |
| Weekly QA of recorded calls | LLM Judge and Promptfoo |

## The architecture

![DoorDash Dasher Support architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/22-arch.jpg)

As reported, this is a fixed pipeline, not a free-roaming agent. All components below come from the ZenML and InfoQ summaries.

**Online, on every message**

1. **Dasher.** Asks for help in chat.
2. **Issue summariser.** Condenses the multi-turn chat into the core issue. The summary, not the raw chat, becomes the search query.
3. **Resolved cases and KB.** Past cases, each linked to the KB article that resolved it.
4. **Case retriever.** Finds the top-N similar past cases and their articles.
5. **Prompt template.** Tells the model to answer only from the retrieved articles.
6. **Response LLM.** Drafts a grounded reply.
7. **Tier 1: similarity.** An in-house semantic similarity check compares the draft with KB article segments using a sliding window. It runs on every draft, so it must be fast.
8. **Tier 2: LLM evaluator.** Runs only on flagged drafts. It gets the draft, the articles and the chat, judges whether the reply is grounded and compliant, and explains why when it isn't.
9. **Reply sent.** Only after passing every check.
10. **Human agent.** A failing draft is regenerated or handed to a person.

**Offline, the quality loop**

11. **Transcripts.** Sampled for review.
12. **LLM Judge.** Scores transcripts on five aspects: retrieval correctness, response accuracy, grammar and language, coherence to context, and relevance. Each is checked by a stronger LLM or by regex rules, and human reviewers sample transcripts to calibrate it.
13. **Quality fixes.** Work on the KB (rewriting articles, removing misleading terms, a KB portal for writers), on retrieval (concise queries, the best embedding model available) and on prompts (splitting them, avoiding negative phrasing, adding examples).
14. **Chat simulator.** The 2026 work, reported by [InfoQ](https://www.infoq.com/news/2026/03/doordash-llm-chatbot-simulator/): an LLM customer simulator built from real transcripts, with mocked service APIs and an evaluator calibrated against humans. Engineers reportedly run "hundreds of simulated conversations within minutes".
15. **Promptfoo regression.** [Promptfoo](https://www.promptfoo.dev/docs/configuration/expected-outputs/) runs predefined tests on every prompt change and blocks deployment of failures. New production issues become new tests.

## A task, step by step

![DoorDash Dasher Support walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/22-walk.jpg)

This is an illustrative trace built from the reported design (our interpretation), not a captured log. The first draft gets flagged on purpose. A Dasher writes: "I finished a delivery yesterday but the pay isn't showing."

1. The message arrives with the conversation so far.
2. The summariser reduces it to one line: "payment missing for a completed delivery".
3. That summary becomes the retrieval query.
4. Similar resolved cases come back, each linked to the article that fixed it.
5. The articles, chat and summary fill the prompt template.
6. Draft 1 adds "you'll be paid within an hour", which no article says.
7. Tier 1 runs a sliding-window similarity check. That sentence matches no KB segment, so the draft is flagged.
8. Only now does the expensive LLM evaluator run.
9. It reads the articles, chat and draft and returns: "promises a payout time the KB doesn't state".
10. The draft is regenerated with that rationale as feedback.
11. Draft 2 says: "Wait 24 hours after the pay period ends, then report it in Earnings."
12. Every sentence matches the article, so tier 1 passes it and it is sent.
13. Had draft 2 failed too, the case, summary and draft would have gone to a human agent, who answers the Dasher.

Most replies stop at tier 1. The expensive check, the retry and the human only appear when the cheap check raises a hand. That is what keeps cost and latency down.

## Key design decisions and trade-offs

| Decision | What DoorDash chose | The alternative | Why, and the cost |
|---|---|---|---|
| Shape | A fixed RAG pipeline | A tool-using agent loop | Our interpretation: answers come from a known KB, so fixed steps are cheaper and easier to test. Cost: no actions beyond answering. |
| Retrieval | Similar solved cases, then their articles | Search the KB text directly | Cases carry proof of what fixed a real problem. Cost: needs good case-to-article links. |
| Query | Summarise the chat first | Embed the raw conversation | A clean issue is a better query. Cost: an extra LLM call, and summary errors spread. |
| Guardrail | Cheap tier 1, LLM tier 2 if flagged | One heavy check on every reply | A single heavy model was reportedly too slow and costly. Cost: tier 1 can pass fluent but wrong replies. |
| On failure | Regenerate, then a human | Retry until it passes | Bounded retries keep latency sane. Cost: needs a staffed queue. |
| Metrics | Five judge metrics, LLM or regex | One overall quality score | Each metric points to a fix. Cost: five things to calibrate. |
| Deploys | Promptfoo blocks failing prompts | Manual review of prompt edits | Repeatable and fast. Cost: string tests miss subtle meaning. |
| Root cause | Fix the KB content itself | Patch prompts around bad docs | Bad articles produce bad answers however good the prompt. Cost: needs writers and a KB portal. |

Two details are worth calling out. First, DoorDash reportedly notes that latency still ranges from sub-second to tens of seconds, so the cascade does not make the system fast, only affordable. Second, the 2026 work found that overloaded context caused hallucinations. A structured "case state" layer for tool history reportedly cut them by roughly 90% before deploy ([InfoQ](https://www.infoq.com/news/2026/03/doordash-llm-chatbot-simulator/)). Most of the fixes in this system are content, retrieval and prompt hygiene, not model changes.

## When not to use this pattern, and failure modes

### When not to use it

This shape fits high-volume Q&A over a knowledge base where wrong answers cost money or trust: driver, rider, seller or courier support, and internal IT or HR helpdesks. Our reading suggests other designs when:

- **The bot must take actions**, such as refunds or account edits. Add deterministic tools with approval gates, or route to a person.
- **There is no knowledge base**, or nobody maintains it. Build the KB first.
- **Stakes are low**, like a store opening-hours bot. Plain RAG plus a weekly sample review is enough.
- **Volume is very low.** Just use a person.
- **Answers are creative**, with no single right text to check against.

### Failure modes

| Failure | What it looks like | What helps |
|---|---|---|
| Invented policy or pay | "You'll be paid within an hour." No article says so. | Tier 1 flags weak matches; tier 2 checks grounding. Add a "never promise" list in code. |
| Compliance breach | The bot asks for a password or gives legal advice | Tier 2 checks compliance. Add regex rules for hard "never say" items, before any LLM. |
| Fluent but wrong | Uses KB words, says the opposite | Only flagged drafts reach tier 2, so this can slip through. Tune the threshold on labelled data. |
| Wrong retrieval | A bad summary fetches the wrong cases | Retrieval correctness is a judge metric. Log the summary next to each answer. |
| Stale KB article | A correct-looking answer from an outdated page | KB rewrites and a portal. Give articles owners and review dates. |
| Prompt regression | A tweak fixes one case and breaks three | Promptfoo blocks failing prompts; incidents become tests. |
| Slow replies | Generation, checks and retries take tens of seconds | Tier 2 only on flagged drafts; a latency budget per tier; one retry max. |
| Context overload | Raw logs in context cause hallucinations | A structured case state layer (2026, reported). |

The "fluent but wrong" row is the main blind spot of a similarity check: it measures closeness of wording, not truth. The deep-dive's kit includes a test case that shows a policy violation still scoring well on similarity.

## Build a mini version yourself

Here is the core of the pattern in LangGraph, condensed from the kit: a fixed summarise, retrieve, generate graph, then a cheap tier on every draft and an LLM tier only when flagged.

```python
from langgraph.graph import END, START, StateGraph

PASS_AT, MAX_TRIES = 0.5, 2     # tune the threshold on labelled transcripts

def tier1(t):
    """Every sentence must be close to some window of a retrieved article."""
    segs = [w for a in t["articles"] for w in windows(a)]
    sents = [s for s in split_sentences(t["draft"]) if s.strip()]
    score = min(max(cosine(vec(s), w) for w in segs) for s in sents) if sents else 0
    return {"tier1": score}

def after_tier1(t):
    return "send" if t["tier1"] >= PASS_AT else "tier2"

def after_tier2(t):
    ok, retry = not t["feedback"], t["tries"] < MAX_TRIES
    return "send" if ok else "generate" if retry else "human"

g = StateGraph(Ticket)
for fn in (summarise, retrieve, generate, tier1, tier2, send, human):
    g.add_node(fn.__name__, fn)
for a, b in ((START, "summarise"), ("summarise", "retrieve"),
             ("retrieve", "generate"), ("generate", "tier1")):
    g.add_edge(a, b)
g.add_conditional_edges("tier1", after_tier1, ["send", "tier2"])
g.add_conditional_edges("tier2", after_tier2, ["send", "generate", "human"])
g.add_edge("send", END); g.add_edge("human", END)
graph = g.compile()
```

The draft's score is its weakest sentence, so one unsupported claim is enough to flag it. The evaluator's reason becomes feedback for the single retry, and a second failure goes to a human. The conditional edges use the [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).

The free PDF includes the full 136-line runnable kit on LangGraph (tested on `langgraph` 1.3). It adds the case-to-article knowledge store, the summariser, the sliding-window similarity, the LLM evaluator and a regression suite that exits non-zero to block a deploy. It also has prompt and config templates, a rollout checklist and three adapt-it recipes.

**[Get the free DoorDash Dasher Support deep-dive and kit →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. What is a tiered (cascaded) guardrail?**
A cheap check runs on every output, and an expensive one runs only on outputs the cheap check flags. As reported, DoorDash uses similarity first and an LLM evaluator only if flagged. It keeps cost and latency low without dropping the careful check.

**2. Why retrieve past resolved cases, not just KB articles?**
A solved case is evidence that an article fixed a real problem. Cases also match how users describe issues, while articles match how writers describe them. Linking cases to articles gives you both: real phrasing and trusted content.

**3. What can a similarity check not catch?**
Replies that reuse KB words but change the meaning: negations, wrong numbers, or policy breaks phrased in KB terms. So add hard rules in code and a second tier. Never ship similarity alone.

**4. Should you improve the prompt, the retrieval or the KB first?**
Look at the judge metrics. If the wrong articles were fetched, fix retrieval. If the right articles were fetched but the answer was wrong, fix the prompt. If the articles are wrong or missing, fix the KB, because no prompt can help.

**5. Hallucinations rose after a context change. What do you do?**
Check whether raw logs or events overloaded the context. Structure the tool history into a compact case state. Validate the change with a simulator and a hallucination metric before deploy.

The PDF has 22 questions with model answers in six groups, plus a whiteboard system-design walkthrough for "Design a support chatbot like DoorDash's Dasher Support".

## Key takeaways

- **Check everything cheaply, and spend money only on doubt.** A similarity tier on every draft and an LLM tier only on flagged drafts is the reported core of the design.
- **Summarise before you search.** A one-line issue is a much better retrieval query than a long chat.
- **Retrieve solved cases, not only articles.** Cases carry proof of what fixed a real problem.
- **Plan the failure path.** One retry with the evaluator's reason, then a human with the context attached.
- **Fix the knowledge base.** Many hallucination fixes are content and retrieval work, not model changes.
- **Gate prompt changes like code.** A regression suite that grows with every incident.

## FAQ

### Is DoorDash Dasher Support an agent?

As reported, it is a fixed RAG pipeline with guardrails rather than a free-roaming, tool-using agent. Our interpretation is that a fixed pipeline fits because answers come from a known knowledge base.

### What model does DoorDash use for Dasher Support?

The models are not disclosed in the sources we used. Neither are the escalation-to-human rate, the similarity threshold or the window size.

### How reliable are the 90% and 99% figures?

They are DoorDash's own claims, reported by ZenML, with no baselines given. We print them as reported and do not compare them with any other system.

### What is Promptfoo used for here?

As reported, Promptfoo runs predefined tests on every prompt change and blocks deployment if any fail. New production issues are added as new tests, so the suite grows over time.

### Is the deep-dive free?

Yes. The DoorDash Dasher Support deep-dive is free on the Wingman AI shop, as part of the free 30-PDF "30 Agentic Architectures: The Deep-Dive Pack".

## Sources

- [ZenML LLMOps database: RAG-based Dasher support automation](https://www.zenml.io/llmops-database/rag-based-dasher-support-automation-with-llm-guardrails-and-quality-monitoring) (main source for the architecture and numbers)
- [DoorDash Engineering: LLM-based Dasher support automation (2024)](https://careersatdoordash.com/blog/large-language-modules-based-dasher-support-automation/) (original post; not readable by our fetcher)
- [InfoQ: DoorDash LLM chatbot simulator (March 2026)](https://www.infoq.com/news/2026/03/doordash-llm-chatbot-simulator/)
- [DoorDash Engineering: Simulation and evaluation flywheel](https://careersatdoordash.com/blog/doordash-simulation-evaluation-flywheel-to-develop-llm-chatbots-at-scale/) (original 2026 post; not read directly)
- [Promptfoo docs: assertions and metrics](https://www.promptfoo.dev/docs/configuration/expected-outputs/)
- [LangGraph docs: Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)

## Conclusion

The reported DoorDash design is a useful reminder that a production support bot is mostly not the model. It is a well-kept knowledge base, a good retrieval query, a cheap check on every reply, a careful check on the doubtful ones, and a human who takes over when both fail. Offline, a judge with five narrow metrics and a regression gate stop the same mistakes from shipping twice. If you are putting a bot in front of users where wrong answers cost money, start by finding your cheap check.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

Read the overview of all 30 systems: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack)
