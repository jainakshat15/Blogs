# How GitHub Copilot Coding Agent Works: Inside the Issue-to-Pull-Request Agent Architecture

![How GitHub Copilot coding agent works: an issue goes in, a throwaway runner does the work, a draft pull request comes out](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/03-cover.jpg)

## Introduction

GitHub's Copilot coding agent is a background agent. You assign it a GitHub issue, it works alone in a throwaway GitHub Actions machine, and it opens a draft pull request for you to review. In April 2026 GitHub renamed it **Copilot cloud agent**; the changelog calls it "Copilot cloud agent (formerly known as Copilot coding agent)". This post uses the original name because the deep-dive covers the issue-to-PR design it launched with, but both names refer to the same product.

The interesting thing about this agent is where its safety comes from. The agent loop itself is ordinary: explore, edit, build, test. What is unusual is the box it runs in and the review it must pass. Its guardrails are GitHub features most teams already trust: branches, pull requests, branch protection and CI. For anyone building a background agent at work, that is a useful lesson. You may not need a new approval screen. You may already have one.

**[Get the free Copilot coding agent deep-dive (part of the 30 Agentic Architectures pack) →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Copilot coding agent at a glance

| Question | Answer |
|---|---|
| **What** | A background agent that turns issues into pull requests. You assign it an issue (or ask from the agents panel, an IDE or the CLI) and it opens a draft PR. |
| **Who** | Built by GitHub. Used by developers with write access to a repo on a paid Copilot plan. Admins on Business and Enterprise plans must turn it on in policies. |
| **When** | Announced at Microsoft Build on 19 May 2025, generally available on 25 Sep 2025, renamed Copilot cloud agent on 1 Apr 2026. |
| **Where** | A fresh GitHub Actions runner per task, with the repo cloned, a firewall on outbound traffic and only the secrets you chose. It is destroyed when the session ends. |
| **Why** | Backlogs are full of well-defined chores, and teams already trust pull requests, branch rules and CI. The agent works through those instead of new approval screens. |
| **How** | Issue in, draft PR out, then a review loop. The agent explores, edits, builds and tests in the sandbox, pushes to a `copilot/` branch and responds to review comments until a human approves and merges. |
| **Which pattern** | A single agent loop inside the sandbox, wrapped by a deterministic workflow (provision, firewall, PR, review, CI), plus guardrail checks such as security scans and approvals. |

Key numbers from [GitHub Docs](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent): **one branch and one pull request per task**, and the agent can only push to `copilot/` branches. A session can run for a **maximum of 59 minutes**, which can't be extended. Actions org and repo secrets are **not passed in**; only secrets you add for the agent are ([GitHub Docs](https://docs.github.com/en/copilot/responsible-use/copilot-cloud-agent)). GitHub's [Octoverse 2026](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/) reports that over 40% of GitHub pull requests began as an agent's draft in September 2026. That figure covers every coding agent GitHub can detect, not only Copilot, and GitHub calls it a floor.

## The problem it solves

Most teams have a long tail of small, clear tasks: a flaky date test, a broken docs page, a dependency bump. Each one is easy but takes someone's time. An agent could do them, but two questions block adoption. Where does the agent run, so it can't damage anything? And how does a human approve the work without sitting and watching it?

The deep-dive's analogy: **it works like hiring a contractor.** You write a work order. A contractor takes it to their own workshop, fetches parts only from approved suppliers, and comes back with a proposal you sign off. They never get the keys to your office.

| Hiring a contractor | Inside Copilot coding agent |
|---|---|
| The work order | The GitHub issue and its comments |
| Their own workshop, cleared away after | An ephemeral Actions runner, destroyed after the task |
| Approved suppliers only | The agent firewall: outbound traffic limited to an allowlist |
| A site pass, not your office keys | Scoped secrets: only secrets added for the agent get in |
| A written proposal | A draft PR and session log on a `copilot/` branch |
| Someone else signs off | Review, CI approval and merge; the requester can't approve |

The insight: don't invent a new approval screen. Reuse the review workflow your team already trusts as the agent's human-in-the-loop.

## The architecture

![Copilot coding agent architecture diagram](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/03-arch.jpg)

An agent loop runs inside a throwaway Actions runner. Repo files configure it, a firewall and scoped secrets fence it, and every result must pass the pull-request path. The 17 components:

1. **Developer.** Needs write access to assign a task.
2. **Entry points.** An issue, the agents panel, an IDE, the CLI or mobile.
3. **Setup steps.** A workflow file (`copilot-setup-steps.yml`) that prepares the machine.
4. **Issue and comments.** The task text and its discussion.
5. **Custom instructions.** Repo rules in `.github/copilot-instructions.md` and path-specific `.github/instructions/*.instructions.md` files with an `applyTo` glob.
6. **Custom agents.** Named roles in `.github/agents/` with their own description, tools and MCP servers.
7. **MCP servers.** GitHub and Playwright by default, plus your own, configured as JSON in repo settings.
8. **Agent loop.** Explore, edit, build, test.
9. **Model.** Chosen per task.
10. **Tools.** Bash, file edits and MCP tools.
11. **Scoped secrets.** Only secrets added for the agent. MCP servers only see ones prefixed `COPILOT_MCP_`.
12. **Agent firewall.** Outbound traffic on an allowlist, on by default.
13. **`copilot/*` branch.** The only place the agent can push.
14. **Security scans.** CodeQL, secret scanning and dependency review on new code.
15. **Draft pull request.** The diff plus a session log, updated as the agent works.
16. **Reviewer.** Comments and approves. Cannot be the person who asked.
17. **CI workflows.** Run on the agent's PR only after a human with write access approves them.

A few details worth knowing:

- **The runner.** The setup job must be named `copilot-setup-steps`, and only keys such as `steps`, `permissions`, `runs-on`, `services` and `timeout-minutes` (max 59) are used. If a setup step fails, Copilot skips the rest and starts anyway.
- **The firewall.** GitHub hosts are always allowed, and a recommended allowlist (package registries, container registries, certificate authorities, Playwright browser hosts) is on too. Blocked requests are reported as a warning in the PR body or a comment. GitHub is direct about the limits: it covers processes the agent starts through its Bash tool, not setup steps or most MCP servers, and GitHub calls it "not a comprehensive security solution".
- **Least privilege.** The built-in GitHub MCP server gets a token that is read-only on the current repo. Commits are signed and name the requesting developer as co-author.

## A task, step by step

![Copilot coding agent walk-through](https://dailynews.yourwingmanai.com/shop/30-agentic-architectures/posts/03-walk.jpg)

Issue #482: *"CSV export fails for users with emoji in their names."* You assign it to Copilot and go to a meeting. This is an illustrative trace built from documented behaviour (our interpretation), not a captured session.

**Phase 1: assign and provision**

1. You assign #482 to Copilot. Only people with write access can.
2. GitHub starts a fresh Actions runner, clones the repo and creates `copilot/fix-emoji-export`.
3. `copilot-setup-steps.yml` installs dependencies. Only secrets added for the agent are passed in.
4. The agent reads the issue, its comments and `.github/copilot-instructions.md`.

**Phase 2: work alone**

5. It finds the export code and writes a failing test for a name with an emoji in it.
6. A package download goes to PyPI, which is on the recommended allowlist, so it is allowed.
7. A request to an unlisted host is blocked and noted for the PR body.
8. It fixes the encoding, then runs the build and the full test suite in the runner.
9. Signed commits, co-authored by you, go to a draft PR with a session log and a firewall warning.

**Phase 3: review loop**

10. The agent asks for review. You can't approve your own agent's PR, so a teammate does.
11. The teammate comments: "Also cover names with right-to-left marks."
12. The comment starts a new session. The agent adds a test and a fix, and pushes again.
13. Workflows don't run on the agent's PR until someone with write access approves them.
14. CI and security scans pass.
15. The teammate approves, branch protection still applies, and a human merges.

You were in a meeting for all of it. Every human moment (assign, review, approve CI, merge) uses a GitHub feature your team already used before agents existed.

## Key design decisions and trade-offs

- **Asynchronous by design.** You assign and walk away. This frees people from watching, but mistakes surface later, in a PR, not mid-keystroke.
- **The pull request is the human gate.** Instead of approving each tool call, people review the diff. It uses habits teams already have. The cost is no veto on individual steps inside the sandbox.
- **A throwaway Actions runner.** Clean, isolated and built on existing infrastructure. The cost is setup on every run and a 59-minute cap.
- **An allowlist firewall, on by default.** Package installs work and unknown hosts don't. Builds can break until you extend the list.
- **Only secrets added for the agent.** An injection can't leak what isn't there. Teams have to manage a separate set of secrets.
- **CI waits for a human yes.** This stops a changed workflow file from running with your CI secrets, at the cost of an extra click.

The pattern behind all eight, in our reading of GitHub's docs: a throwaway box in, a reviewable PR out.

## When not to use this pattern, and how it fails

### When not to use it

The issue-to-PR shape works best for clear, checkable, single-repo chores. Poor fits:

- **Vague ideas that need back-and-forth.** "Make search faster" has no spec yet. Explore live with an agent in the editor, then file a sharp issue.
- **Changes across many repos at once.**
- **Work that needs production secrets or deploys.**
- **Anything longer than about an hour of work**, given the 59-minute session cap.

Good fits are backlog chores with a clear issue and a test, small bugs, docs fixes, dependency bumps, and adding tests to under-covered code, in teams that already have branch protection and CI.

### Failure modes

| Failure | What the design does | What to add in your own build |
|---|---|---|
| Injected issue text | Only write-access users can assign; hidden characters are filtered; the firewall limits egress | Treat issue text as untrusted; never give the agent deploy rights |
| Poisoned CI (a PR edits a workflow to print secrets) | Workflows on agent PRs wait for write-access approval | Review workflow-file changes first; CODEOWNERS on `.github/` |
| Leak through a side door | The firewall covers the Bash tool, not setup steps or most MCP servers | Least-privilege MCP tokens; audit setup steps like code |
| Insecure code merged | CodeQL, secret scanning and dependency checks | Make these checks required, not advisory |
| Vague issue, wrong fix | Comments send it back; plan and research modes (2026) | An issue template with "done when" and a test |
| Runs out of time | A hard 59-minute limit | Split work into issues of an hour or less |

The rule of thumb from the PDF: let the agent do anything inside a box you can throw away. Let nothing leave the box without passing the same review a person's work would.

## Build a mini version yourself

The deep-dive's kit splits the work in two: **LangGraph** owns the fixed steps and pauses for review, and an **OpenAI Agents SDK** agent does the coding in a throwaway copy of the repo. Here is the core, condensed:

```python
from agents import Agent, Runner
from langgraph.graph import StateGraph, START, END
from langgraph.types import Command, interrupt
from langgraph.checkpoint.memory import InMemorySaver

coder = Agent(name="copilot", tools=[read_file, edit_file, run, fetch],  # fetch = allowlist
              instructions="Work alone on the issue. Smallest fix, run tests, summarise.")

def code(t):                                   # the agent loop inside a graph node
    ask = t["issue"] + (f"\nReviewer feedback: {t['feedback']}" if t.get("feedback") else "")
    out = Runner.run_sync(coder, ask, max_turns=60)
    return {"log": t["log"] + [out.final_output], "feedback": ""}

def review(t):                                 # the PR is the human gate
    who, _, said = str(interrupt(t["pr"])).partition(":")
    if said.strip() != "approve":
        return Command(goto="code", update={"feedback": said.strip()})
    if who.strip() == REQUESTER:               # no self-approval
        return Command(goto="review")
    return Command(goto="ci")

def ci(t):                                     # CI waits for a human yes
    return {"status": "run CI" if interrupt("Run workflows? [y/N]") == "y" else "CI not run"}

g = StateGraph(Task)
for name, fn in [("provision", provision), ("code", code), ("open_pr", open_pr),
                 ("review", review), ("ci", ci)]:
    g.add_node(name, fn)
g.add_edge(START, "provision"); g.add_edge("provision", "code")
g.add_edge("code", "open_pr"); g.add_edge("open_pr", "review"); g.add_edge("ci", END)
graph = g.compile(checkpointer=InMemorySaver())   # state survives each pause
```

The full 132-line runnable kit adds a fresh sandbox copy per task with setup steps, scoped `COPILOT_*` environment variables, a `fetch` tool behind an allowlist that records blocked hosts, and a draft PR body with firewall warnings, the session log and the diff. The PDF also has templates for `copilot-setup-steps.yml`, `copilot-instructions.md`, a path-specific instructions file, an agent-ready issue template, a custom agent and an MCP config, plus a rollout checklist and three adapt-it recipes (an analytics ticket bot, a docs-fix agent and an upgrade bot).

**[Get the free Copilot coding agent deep-dive with the full kit →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

## Interview questions to practise

**1. Why is the pull request the human-in-the-loop, not tool-call prompts?**
The agent works while you are away, so nobody is there to click "allow". Teams already review diffs in PRs, so there is no new UI to learn. Inside a throwaway box, single steps matter less than the final diff.

**2. Why can't the developer who asked approve the agent's PR?**
Otherwise one person could steer and approve unseen changes. The rule forces a second set of eyes on every agent change. It is the same idea as "no self-merge" rules for people.

**3. Why gate CI on agent PRs? Doesn't it slow things down?**
CI often holds secrets, and a PR could change the workflow that uses them. One approval click is cheap next to a leaked deploy key. Pair it with CODEOWNERS on workflow files.

**4. Where does the agent firewall not help?**
Setup steps and most MCP servers run outside it, and allowed hosts can still be misused. GitHub itself says it is not a complete security solution, so you add other layers.

The PDF has 21 questions with model answers across fundamentals, design, trade-offs, scaling, safety and behavioural rounds, plus a whiteboard walkthrough for "Design an issue-to-pull-request agent for a large company".

## Key takeaways

- The Copilot coding agent turns an issue into a draft PR inside a fresh, throwaway Actions runner.
- Its human-in-the-loop is the pull request, not per-step approval prompts.
- The fence is an outbound allowlist plus scoped secrets. It covers the Bash tool, not setup steps or most MCP servers.
- Two humans are always involved: the requester can't approve, and CI waits for a write-access yes.
- The issue is the prompt. A clear "done when" with a test does more than a clever system prompt.

## FAQ

### Is Copilot coding agent the same as Copilot cloud agent?

Yes. GitHub renamed it on 1 April 2026. The changelog describes "Copilot cloud agent (formerly known as Copilot coding agent)", and it can now also plan, research, or work on a branch without a PR.

### How long can a Copilot coding agent session run?

A maximum of 59 minutes per session, according to GitHub Docs. It can't be extended, so larger work should be split into smaller issues.

### Can the agent read my repository and organisation secrets?

No. Actions org and repo secrets are not passed in. Only secrets you add for the agent are available, and MCP servers only see ones prefixed `COPILOT_MCP_`.

### Is the deep-dive free?

Yes. The Copilot coding agent deep-dive is free on the Wingman AI shop as part of the free 30-PDF pack, 30 Agentic Architectures: The Deep-Dive Pack.

## Sources

- [GitHub blog: Meet the new coding agent (19 May 2025)](https://github.blog/news-insights/product-news/github-copilot-meet-the-new-coding-agent/)
- [GitHub changelog: Copilot coding agent is generally available (25 Sep 2025)](https://github.blog/changelog/2025-09-25-copilot-coding-agent-is-now-generally-available/)
- [GitHub blog: Welcome home, agents (Agent HQ, 28 Oct 2025)](https://github.blog/news-insights/company-news/welcome-home-agents/)
- [GitHub changelog: PR throughput and time to merge metrics (19 Feb 2026)](https://github.blog/changelog/2026-02-19-pull-request-throughput-and-time-to-merge-available-in-copilot-usage-metrics-api/)
- [GitHub changelog: Research, plan and code with Copilot cloud agent (1 Apr 2026)](https://github.blog/changelog/2026-04-01-research-plan-and-code-with-copilot-cloud-agent/)
- [GitHub Docs: About Copilot cloud agent](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent)
- [GitHub Docs: Customize the agent environment](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/customize-the-agent-environment)
- [GitHub Docs: Customize the agent firewall](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/customize-the-agent-firewall)
- [GitHub Docs: Risks and mitigations](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations)
- [GitHub Docs: Responsible use of Copilot cloud agent](https://docs.github.com/en/copilot/responsible-use/copilot-cloud-agent)
- [GitHub Docs: Extend the agent with MCP](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/extend-cloud-agent-with-mcp)
- [GitHub Octoverse 2026 (28 Oct 2026)](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/) (all detectable agents, reported by GitHub)

## Conclusion

The Copilot coding agent shows that a background agent can be safe without new approval machinery. Give it a box you can throw away, fence the network and secrets, and send every result through the same pull-request review a person's work would get. If you are building one at work, start by finding the review step your team already trusts and make that the agent's gate.

**[Get all 30 Agentic Architectures deep-dives free →](https://shop.yourwingmanai.com/products/30-agentic-architectures-deep-dive-pack)**

For what we found across all 30 systems, read the overview: [30 Agentic Architectures: How Production AI Agents Are Actually Built](https://dailynews.yourwingmanai.com/blog/30-agentic-architectures-deep-dive-pack).
