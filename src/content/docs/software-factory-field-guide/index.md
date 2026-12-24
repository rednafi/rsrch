---
title: "Software factories: a field guide, and how x-reify compares"
slug: software-factory-field-guide
description:
  What about 45 software factories, tools, essays and studies do step by step, stacked
  against the x-reify skill, with the core idea of each and a link to every source.
date: 2026-12-24
tags: [agents, software-factory, code-review, x-skills]
---

## The short version

- A software factory takes in work items and gives back tested code changes. Agents do the
  middle part.
- `x-reify` is the middle part. It is one careful loop that turns a ticket into a green
  draft pull request.
- Most of these teams would call the parts around that loop the factory: a queue, a sandbox,
  rules in code, and a watch on production. You do those parts by hand, or not at all.
- Several authors say to build the loop first. You did it in the right order.
- Your review is stricter than most. It blocks needless code, copied code and unreadable
  code. Few others say that they do.
- Your weakest point is enforcement. Your limits live in prompts. Stripe, Vercel, Shopify
  and the Claude Code team put the important ones in code.
- The big open question is who reads the code. HumanLayer stopped reading it in July 2025,
  and by November decided to rewrite from scratch.

I changed none of your skills.

## Contents

1. [The words people use](#the-words-people-use)
2. [Your factory today](#your-factory-today)
3. [Everyone side by side](#everyone-side-by-side)
4. [Your steps against theirs](#your-steps-against-theirs)
5. [Ideas to borrow](#ideas-to-borrow)
6. [Agreements and arguments](#agreements-and-arguments)
7. The sources, one by one: [AWS](#aws), [OpenAI](#openai), [Anthropic](#anthropic),
   [Cursor and Grok](#cursor-and-grok), [other companies](#other-companies),
   [tools and kits](#tools-and-kits), [essays](#essays),
   [critics and studies](#critics-and-studies)
8. [If you only read five](#if-you-only-read-five)
9. [Limits of this report](#limits-of-this-report)

## The words people use

There is no agreed meaning. Addy Osmani's three layers are the clearest:

```
+-- factory ------------------------------------------------+
|  a queue of work, many loops, one review gate, production |
|                                                           |
|   +-- harness -----------------------------------------+  |
|   |  tools, sandbox, rules, checks                     |  |
|   |                                                    |  |
|   |   +-- loop -----------------------------------+    |  |
|   |   |  agent writes --> check --> agent repairs |    |  |
|   |   +-------------------------------------------+    |  |
|   +----------------------------------------------------+  |
+-----------------------------------------------------------+
```

Two more words come up all the time:

- **Light** (or lit): a person reads the code before it ships.
- **Dark** (or lights-off): nobody reads the code. The name comes from a robot factory with
  no people in it.

Dan Shapiro has a scale from 0 to 5:

```
0  You type. AI completes a line.
1  AI does small tasks that you name.
2  You pair with AI.
3  AI writes. You review diffs all day.      <-- you review here
4  You write a spec, leave, and check later. <-- x-reify runs here
5  Specs go in, software comes out. Dark.
```

The arrows are my reading. `x-reify` runs without you, but you still read each pull request.

## Your factory today

This comes from your skill files, extensions and settings on 2026-12-24.

```
 x-rfc --> x-ticket --> you type "x-reify ENG-7"
                               |
                               v
   +------------------------ x-reify -------------------------+
   |                                                          |
   |  1 plan      check the need, find old code, save plan.md |
   |       |                                                  |
   |  2 owner     one agent keeps the item to the end         |
   |       |                                                  |
   |  3 build --> commit --> fresh review --> fix             |
   |                 ^                         |              |
   |                 +--- one more review -----+              |
   |       |                                                  |
   |  4 draft PR --> wait for CI --> repair (3 tries) -> green|
   |       |                                                  |
   |  5 report    PR, proof, choices, open disputes           |
   +----------------------------------------------------------+
                               |
                               v
              you read it --> x-merge --> watch base CI
```

What stands out:

- One agent plans and writes. A different, fresh agent reviews.
- The reviewer gets the plan and the diff. It never gets the author's reasons.
- The reviewer runs the proof itself. It also breaks the code once to see a test fail.
- There are at most two reviews before the pull request. A third can happen only after CI
  repairs that change behavior.
- It never merges and never posts comments.
- Several items run in parallel, one owner and one worktree each.
- `x-reify` replaced `x-exec` on 23 December. The approval stop after the plan went away the
  same day.

What sits around it:

- A bench tests every `x-` skill in two harnesses, with judges from two model families.
  `x-reify` has 14 cases and `x-review` has 11.
- `bench mine` collects your own corrections as candidates for new cases.
- `x-goal` keeps an agent working until a small model says that the goal is met.
- `x-jobs` runs scheduled agents. You have one job, and it does not start `x-reify`.
- I found no sandbox and no permission gate in your pi extensions or Claude Code settings.

## Everyone side by side

"Not said" means that the source does not say. It does not mean that they lack it.

### From request to code

| Factory              | What starts it                        | Who agrees the design                       | What runs the steps                        | Where it runs                                      |
| -------------------- | ------------------------------------- | ------------------------------------------- | ------------------------------------------ | -------------------------------------------------- |
| **x-reify (you)**    | You name a ticket, plan or request    | You, before the run. No stop after the plan | One agent that follows a skill             | A git worktree on your machine                     |
| AWS Emulator         | A failing test                        | Not said for fixes                          | A state machine in code                    | A cloud session with no internet                   |
| Strands Factory      | A mention, event or schedule          | It asks only if the design is unclear       | One agent, then a critic                   | A server for each session. The token stays outside |
| Kiro Crew            | A queue or a timer                    | No human approval described                 | Fixed stages with queues                   | A test pod runs the new code                       |
| Kiro agent team      | A task board, on a schedule           | A person approves the spec where needed     | One scheduled worker for each step         | Small virtual machines                             |
| OpenAI product team  | A prompt                              | Not said                                    | The agent. Lint rules set limits           | One running app for each worktree                  |
| OpenAI Symphony      | A Linear ticket in `Todo`             | The agent reviews its own plan              | Code schedules. The agent moves the ticket | One workspace for each ticket                      |
| Claude Code team     | An engineer or a Slack session        | People decide what to build                 | Engineer and agent. The gates are code     | Not said                                           |
| Lauren Tan, Grok Bot | Reports, releases, timers             | She reviews a list of findings              | A coordinator agent                        | Cloud machines                                     |
| Stripe Minions       | Slack, mostly                         | Not said                                    | Code steps mixed with agent steps          | A dev machine with no production access            |
| Shopify River        | A public Slack message                | Not said                                    | The agent                                  | A throwaway sandbox                                |
| Spotify Honk         | A prompt for many repos               | Not said                                    | Company systems around a narrow agent      | A locked-down container                            |
| Ramp Inspect         | Slack, GitHub, Linear, web            | Not said                                    | Not said                                   | A full dev setup in a sandbox                      |
| WorkOS Horizon       | A Linear issue moves to `In Progress` | A person reviews each issue                 | A service that reacts to webhooks          | A cloud sandbox                                    |
| Databricks           | A written mandate                     | A person approves feature requests          | A lead agent and a ticket board            | Sandboxes with limited tools                       |
| Vercel AI SDK        | A GitHub issue or pull request        | An agent writes the spec                    | A queue, one agent for each task           | A sandbox for each agent                           |
| Astro                | A GitHub issue label                  | Not said                                    | Labels as a state machine                  | GitHub Actions                                     |
| Factory Missions     | You run a command                     | You approve the plan                        | An orchestrator agent                      | Your machine or a container                        |
| Every                | You run a command                     | You approve the plan                        | Plugin commands                            | A worktree or branch                               |
| StrongDM             | Specs and scenarios                   | Not said                                    | Not said                                   | Not said                                           |

### From code to production

| Factory              | Proof                                      | Who reviews                                | Limit on repairs                         | Who merges                            | After the merge                                |
| -------------------- | ------------------------------------------ | ------------------------------------------ | ---------------------------------------- | ------------------------------------- | ---------------------------------------------- |
| **x-reify (you)**    | Tests seen to fail, the plan's Proof, CI   | One fresh agent, then you                  | 2 reviews, then 3 tries for each problem | You, with `x-merge`                   | `x-merge` watches base CI for up to 15 minutes |
| AWS Emulator         | Tests that passed on real AWS              | Agents only                                | None given                               | The gate                              | Release every 2 hours, test builds from zero   |
| Strands Factory      | Tests that fail without the change         | A fresh agent, a critic, a maintainer      | 2 reviews, 3 goal attempts               | A maintainer approves                 | Not said for a single change                   |
| Kiro Crew            | Over 80 checks, one verdict                | Agents by role and model family            | None given                               | Automatic for simple changes          | Release tests, hourly checks                   |
| Kiro agent team      | A page that shows each check               | Agents, then a person                      | It stops when it goes in circles         | A person                              | A worker reads production data                 |
| OpenAI product team  | The agent drives the app and records video | Agents. People may                         | Until the agents agree                   | Often the agent                       | Cleanup agents on a schedule                   |
| OpenAI Symphony      | Ticket checks and green CI                 | Bots, then a person                        | 20 turns for each run                    | A person approves, the agent lands it | Not said                                       |
| Claude Code team     | Running the app                            | Agents vote. Then 0, 1 or 2 people by risk | 3 rounds, then rethink                   | A merge queue                         | Flags, staged release, daily outcome data      |
| Lauren Tan, Grok Bot | Using the app like a user                  | Verifier agents                            | Not said                                 | Mostly agents                         | She samples it. Agents test each release       |
| Stripe Minions       | Lint and selected tests                    | A second engineer                          | 2 CI runs                                | After human review                    | Not said                                       |
| Shopify River        | Tests                                      | A person must approve                      | Not said                                 | Not said                              | Security work: check the default branch        |
| Spotify Honk         | Build, tests, a scope judge                | The owning team                            | Not said                                 | The owning team                       | Not said                                       |
| Ramp Inspect         | Tests, before and after screenshots        | A person                                   | Not said                                 | Not said                              | Not said                                       |
| WorkOS Horizon       | Lint, build, tests                         | A person                                   | Not said                                 | A person approves                     | Starts the next unblocked issue                |
| Databricks           | End-to-end tests, recordings               | A reviewer agent and engineers             | Not said                                 | Agents, if the mandate allows         | Not said                                       |
| Vercel AI SDK        | A live test as evidence                    | An agent scores it, then a person          | Not said                                 | A person                              | Opens the backports                            |
| Astro                | A failing test and a preview build         | The person who reported the bug            | Not said                                 | Not said                              | Not said                                       |
| Factory Missions     | Validators click through the app           | Agents, at each milestone                  | Not said                                 | Not said                              | Not said                                       |
| Every                | Tests, browser tests, a video              | 14 agents, then a person                   | Not said                                 | After a person approves               | The owner watches it                           |
| StrongDM             | Scenarios kept outside the code            | No people, by rule                         | Not said                                 | Not said                              | Not said                                       |

## Your steps against theirs

| Your step      | What you do                                                          | What others do                                                                                       | How you compare                            |
| -------------- | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| Take in work   | You type the ticket ID                                               | A queue, label, webhook or timer starts it                                                           | Behind, by choice                          |
| Check the need | Look for finished work, old code and a cause                         | Vercel and Astro reproduce the bug first. River checks that the problem still exists                 | Even                                       |
| Design         | A saved plan with types, tests and proof                             | HumanLayer, Every and Factory Missions get a yes before the build. Strands plans in a few lines      | More detail than most, but you see it last |
| Unclear choice | Take the option that is easy to undo, and report it                  | Kiro does the same, but asks a person when the choice is hard to undo                                | One half is missing                        |
| Build          | One agent keeps the item from start to end                           | Strands and Symphony do this. Vercel and Astro use one agent for each step                           | Even. Both ways work                       |
| Isolation      | A worktree with your own access                                      | Sandboxes with few or no secrets                                                                     | Behind                                     |
| Proof          | Break the code, see the test fail, run the real thing                | Strands and Uber's benchmark also check that tests can fail. Cursor and OpenAI add video             | Ahead on tests, behind on visual proof     |
| Review         | A fresh agent with no author reasons                                 | Strands does the same. The Claude Code team uses several agents that vote                            | Strong                                     |
| What blocks    | Bugs, plus needless, copied or unclear code                          | Most describe bugs, security and standards                                                           | Stricter                                   |
| Stop rule      | 2 reviews, then 3 tries for each problem                             | Stripe 2 CI runs, Strands 2 reviews, Claude Code team 3 rounds                                       | Even                                       |
| CI             | Wait, rerun once, repair                                             | Vercel stops after 2 repairs. Symphony's agent also lands the change                                 | Even                                       |
| Human review   | You read every pull request                                          | By risk at Anthropic and Kiro Crew. Everything at Stripe and Vercel                                  | Safe, but you are the limit                |
| Merge          | A separate skill that you call                                       | Vercel's template has no merge tool at all                                                           | Same idea, weaker lock                     |
| After merge    | Watch base CI                                                        | Rollout agents, error watch, outcome data                                                            | Behind                                     |
| Learn          | Suggest a rule after a repeated mistake. The bench finds corrections | WorkOS reads session logs and proposes a fix. The Claude Code team tests on real incidents every day | Good parts, not connected                  |

### Your strong points

**You block copied code.** A 2026 study scored agent changes at 1.87 times the redundancy of
human changes. It covers one repository. Reviewers did not seem to notice. Your review
blocks this by rule.

**You block unreadable code.** METR asked maintainers to judge AI changes that pass the
tests. They would not merge about half. Code quality was one of the main reasons.

**You test your own factory.** Uber, Vercel, Lauren Tan and the Claude Code team describe
evals. Many of the others do not mention any.

**Your review ends.** One pull request at Anthropic went through more than fifty rounds in a
night. Yours can't, if the agent follows the rule.

### Your weak points

**Nothing outside the agent enforces your rules.** "MUST NOT merge" is a sentence in a
prompt. Shopify says it best: "Prompts are the right place to express judgment and the wrong
place to express a guarantee."

**The agent has your access.** It runs on your machine. Strands keeps the GitHub token away
from the shell. Vercel's template tries to keep write access out of it too.

**A bad design costs you a full run.** You see the design in the pull request. Then the
code, tests, review and CI are already paid for.

**The builder knows the exam.** Your Proof is in the plan, and the builder reads the plan.
StrongDM keeps its scenarios outside the codebase. Google's tutorial gives the tester only
the spec.

## Ideas to borrow

These are ideas only. They are in the order that I would try them.

1. **Ask only when a choice is hard to undo.** This comes from the Kiro agent team. Stop
   after the plan if it changes stored data, a public interface or security. Run straight
   through for the rest. You keep most of the speed that you gained on 23 December.
2. **Put three rules in code.** Block merges, force pushes and pushes to the default branch
   in a pi extension. The prompt rules stay for judgment.
3. **Show me the risk first.** Put a risk tier at the top of the report: low, medium or
   high. `x-merge` already has a list of risky areas. You could then read low-risk changes
   fast and high-risk ones slowly.
4. **Hide one check from the builder.** The planner writes one extra scenario to a separate
   file. Only the reviewer reads it.
5. **Try a reviewer from another vendor.** Kiro Crew and Vercel do this. No source here
   measures the gain, but your bench could.
6. **Connect the learning loop.** Run `bench mine` on a schedule, and let it propose one new
   case or rule each week. You approve it.
7. **Add a small queue last.** One label in Linear and one scheduled job would be enough. Do
   this after 1 and 2, because nobody is there to stop a bad run.

What I would leave alone:

- **Many agents on one ticket.** Cursor's equal agents slowed each other down. Factory found
  that mostly serial work did better.
- **More review rounds.** The Claude Code team had to cut them.
- **Automatic merges.** The teams that do this put a lot of work into an answer key, checks
  or staged releases first.

## Agreements and arguments

Most of them agree on these points:

1. The agent needs a way to check its own work.
2. The author should not be the only judge.
3. A repeated mistake should become a tool, a test or a lint rule.
4. Each run needs its own space.
5. People's attention is the limit now, more than writing code.

They disagree on these:

| Question                        | One side                                  | The other side                                                                        |
| ------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------- |
| Who decides the next step?      | Code: AWS Emulator, Stripe, Astro, Osmani | The agent: Strands, Cursor. OpenAI's Symphony moved this way                          |
| Must a person read the code?    | Yes: HumanLayer, Stripe, Vercel, Shopify  | No: AWS Emulator, StrongDM. By risk: Anthropic, Kiro Crew                             |
| One agent or many?              | One: Strands, Ralph                       | Many: Cursor, Gas Town, Devin                                                         |
| Is agent review worth it?       | Yes: Cloudflare, Anthropic                | Lauren Tan calls adversarial review mostly a waste of tokens. She prefers real checks |
| Must the code please people?    | Yes: HumanLayer, and you                  | OpenAI's product team accepts code that people would write differently                |
| Where does the human effort go? | Before the code: HumanLayer, Every        | After it, on evidence: Cursor, Ramp                                                   |

One question explains many of these choices: **what tells the factory that it is right?**

```
strong answer key                                  no answer key
(real AWS, GCC, old Ruby app)                      (new product work)
     |                                                    |
     v                                                    v
agents can merge alone                     a person decides what "right" is
```

I assume that your work is mostly on the right side. If so, your human review makes sense.

## The sources

Each part has the core idea and one line that compares it with `x-reify`.

## AWS

You said "AWS trends". I read that as AWS **Strands**, plus the other AWS teams.

### AWS Emulator

A local copy of AWS services. Agents wrote about 20 million lines of Rust in about four
weeks. The team also wrote about 1 million lines around it over five months.

```
team 1: write tests, check them on real AWS
            |
team 2: run them on the emulator --> file an issue for each gap
            |
team 3: one agent fixes one issue --> merge gate --> mainline
                      ^                    |
                      +------ rejected ----+
```

- Each team is a state machine in AWS Step Functions.
- The gate runs style, security, build, test and file-size checks. No person reads the code.
- Issues that name the failing tests took about half the time to reach the same quality.
- Agents wrote just enough SQL to pass the database tests. The team told them to use real
  libraries.
- One file grew to 48,000 lines. A limit of 5,000 lines fixed that, and merge conflicts fell
  by about half.
- On launch day the build was broken. No release went out for about 39 hours.

**Core idea:** with a real answer key and a strict gate, people can improve the factory and
skip the code.

**Next to yours:** you have no answer key like real AWS. Your plan's Proof is the closest
thing.

Read:
[how it was built](https://www.aboutamazon.com/news/aws/how-autonomous-ai-agents-built-aws-emulator),
[teach an agent to fish](https://builder.aws.com/content/3MLGDWXY8MA3cdDNL2o1P9yjyP4/teach-an-agent-to-fish-and-it-will-maintain-your-code-for-a-lifetime),
[the night before launch](https://builder.aws.com/content/3MawPzTog5FnZnWPMchvKJpDnaj/twas-the-night-before-launch-and-our-agents-werent-building),
[on Werner Vogels' blog](https://www.allthingsdistributed.com/2026/11/aws-emulator-and-the-engineers-job-when-agents-write-the-code.html)

### Strands Factory

The open source factory of the Strands Agents team, from 30 November 2026. It has no
workflow graph. One agent picks a skill and does the job.

1. Read the issue and look for existing helpers.
2. Plan in a few lines.
3. Write code and tests.
4. Pass the local checks.
5. Get one review from a fresh agent.
6. Fix, open the pull request, and follow CI and comments.
7. A critic checks the result against written goals. It can send the work back up to three
   times.

- The agent has the rights of an outside contributor. A maintainer approves every change.
- The shell runs on a separate machine from the GitHub token.
- For the Rust build, people wrote a spec of nearly 20,000 words. The agents logged 291 more
  decisions. People changed 24.
- Their lesson: "Low ambiguity matters more than low complexity".

**Core idea:** let one agent choose how to work, limit what it can touch, and let another
agent decide if it is done.

**Next to yours:** the closest match. They add the sandbox and the critic. You add the
readability rules and a full plan.

Read: [the post](https://strandsagents.com/blog/introducing-strands-factory/),
[the code](https://github.com/strands-agents/devtools/tree/main/strands-factory),
[InfoQ's summary](https://www.infoq.com/news/2026/12/aws-strands-rust-preview/)

### Kiro Crew

Three full-time engineers merged 1,000 pull requests in a week, with help from outside
contributors. They describe five stages:

```
1 one session
2 many sessions
3 memory and schedules        (10 to 20 sessions each)
4 a pipeline with queues      (past 20 sessions)
5 agents that manage sessions (about 50)
```

- Reviewers differ by role and by model family.
- One verdict covers more than 80 checks. It also confirms that every expected check ran.
- Simple changes merge by themselves.
- Their repair loop could turn a ten-line fix into a small subsystem over five rounds.

**Core idea:** remove one human bottleneck at a time. "Build a pipeline before you build an
orchestrator."

**Next to yours:** you are around stages 2 and 3. Your next step would be a queue.

Read: [1,000 PRs in a week](https://kiro.dev/blog/software-factory-1000-prs/),
[InfoQ on keeping it stable](https://www.infoq.com/news/2026/12/kiro-crew-software-factory/),
[the code](https://github.com/kirodotdev/KiroCrew)

### Kiro agent team: human attention

A different Kiro team, with a different factory. One scheduled worker handles each step, and
all of them share a task board.

```
discover -> triage -> design -> implement -> release -> monitor
                 \________ learn improves every step ________/
```

- A worker settles a choice alone if a normal change can undo it.
- It asks a person about stored data, public interfaces and security.
- Each pull request has a page that shows what was checked and what was not.
- About 85% of open items already have a pull request. 14% wait for a human decision.
- They are honest: "Some days it feels like a homework generator for humans."

**Core idea:** human attention is the scarce thing, so spend it only on choices that need
it.

**Next to yours:** the best idea here for you. You have the first half of the rule already.

Read: [the post](https://kiro.dev/blog/software-factory-human-attention/)

### Kiro sample factory

A sample app where you draw loops on a floor and connect them. Each wire is a folder. One
loop drops a file, and the next one picks it up.

- Each turn is a fresh session. Its memory is what it leaves on disk.
- It warns that keeping an agent in a folder is only "a request in a prompt rather than a
  sandbox".

**Core idea:** a queue can be a folder, and a file move can be the lock.

**Next to yours:** the cheapest way to see what a queue in front of `x-reify` would feel
like.

Read: [the code](https://github.com/aws-samples/sample-kiro-factory)

### AWS frontier engineering

Four pages about how AWS teams work. They describe habits, not a pipeline.

- Six engineers rebuilt the Bedrock inference engine in 76 days. The first estimate was 30
  people for 12 to 18 months.
- Teams should expect the first two weeks to feel slower.
- Trust the limits around the agent more than the agent.
- When a new model comes out, check which old workarounds you can delete.

**Core idea:** the gain comes from a new way of working, not from adding a tool to the old
one.

**Next to yours:** you already do most of this. The habit to copy is a skill cleanup after
each new model.

Read:
[frontier teams](https://aws.amazon.com/blogs/machine-learning/how-frontier-teams-are-reinventing-ai-native-development/),
[the 10 principles](https://builder.aws.com/content/3JHZYGy4UXCAxKkRib0vPJ5PhoO/the-10-principles-of-frontier-engineering),
[re:Invent notes](https://builder.aws.com/content/3MsJY0OPny7Iw0MUmzhs7K8uAJ7/frontier-engineering-principles-software-factories-and-agentic-habits-at-aws-reinvent-2026),
[Kiro's guide](https://kiro.dev/topics/frontier-engineering/)

## OpenAI

### Harness engineering

An OpenAI team built an internal product with no code written by hand. In five months it
reached about a million lines and about 1,500 pull requests.

1. An engineer writes a prompt.
2. Codex makes the change and drives the app to check it.
3. Codex asks other agents for review, and repeats until they agree.
4. Often, the agent merges its own change.

- `AGENTS.md` is about 100 lines. It works as a map to the other docs.
- Lint messages tell the agent how to fix the problem.
- The team spent every Friday on cleaning up "AI slop". Then scheduled agents took over.
- They warn that this depends on their repo, and may not work elsewhere without the same
  effort.

**Core idea:** people build the environment, and the agents work inside it. "Humans steer.
Agents execute."

**Next to yours:** they let the review run until all agents agree. You stop at two. Their
lint messages are worth copying.

Read: [the post](https://openai.com/index/harness-engineering/)

### Symphony

An open spec that makes Linear the control panel. Every open ticket gets an agent.

```
Todo --> In Progress --> Human Review --> Merging --> Done
              ^               |
              +--- Rework <---+     (Rework starts again from zero)
```

- A small service polls Linear and starts agents, ten at a time by default.
- The agent keeps one comment on the ticket with its plan and progress.
- The team's process lives in one file, `WORKFLOW.md`.
- Rigid steps did not work well, so they moved to goals.
- Some teams landed 500% more pull requests in the first three weeks.

**Core idea:** manage tickets, not agent sessions.

**Next to yours:** this is the outer layer that you don't have. `WORKFLOW.md` could, in
theory, be your `x-reify`.

Read: [the post](https://openai.com/index/open-source-codex-orchestration-symphony/),
[the code](https://github.com/openai/symphony)

### Inside OpenAI, by The Pragmatic Engineer

Gergely Orosz visited OpenAI and described nine steps, from the idea to incidents. I could
read only the free part.

- Several specialist agents review each change.
- Risk decides the path. Some areas let an agent approve low-risk changes.
- One agent follows each change into production and builds its own dashboard.
- The incident agent suggests fixes but never applies them by itself.

**Core idea:** agents cover every stage, and people keep the outcome and the risky calls.

**Next to yours:** the rollout agent starts where you stop. `x-olly` could be the base for
one.

Read: [the article](https://newsletter.pragmaticengineer.com/p/openai-software-factory)

## Anthropic

### How the Claude Code team reviews

The best public account of review at high volume. Three posts and a product page describe
one system.

```
author's checks + fresh reviewer
        |
agents look for bugs --> other agents vote on each one
        |
risk tier: low = 0 people, medium = 1, high = 2
        |
merge queue --> employees first --> everyone
        |
incidents and reverts --> daily test of the reviewer
```

- "The change sets the tier, not the author."
- One pull request had more than fifty rounds in a night. About 59% of the late findings
  were about code from the first round. Now they stop after three rounds and rethink.
- Reverts fell from 4.9 to 1.6 for each 1,000 changes, from June to October 2026.
- By early November, about a third of changes in those repos had no human review.
- "If a change can modify the check that judges it, the check is broken."

**Core idea:** spend human review where the risk is, and use real incidents to prove that
the machine review works.

**Next to yours:** you treat every change the same. A risk tier is the piece to copy.

Read: [code review](https://claude.dev/blog/solving-code-review-at-anthropic/),
[PRs doubled](https://claude.dev/blog/our-prs-doubled-every-45-days/),
[verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/),
[the product](https://claude.com/resources/articles/code-review)

### A C compiler from 16 parallel Claudes

A research test. Sixteen agents wrote a C compiler of 100,000 lines that builds Linux 6.9.
It took two weeks and just under $20,000.

- There is no manager agent. A shell loop restarts each agent.
- An agent takes a task by writing a small lock file in git.
- All 16 agents got stuck on the same bug. Using GCC as the answer key split it into many
  small ones.
- New features often broke old ones.

**Core idea:** with nearly perfect tests, a very simple loop goes a long way.

**Next to yours:** the author spent most of his effort on tests and feedback. This supports
your Proof step.

Read: [the post](https://www.anthropic.com/research/building-c-compiler)

### Harnesses for long tasks

Two posts about work that is too long for one session.

The first, from November 2025: one session writes a list of features, all marked as failing.
Each later session does one feature, tests it and leaves notes.

The second, from March 2026, uses three agents:

```
planner --> builder <--> tester that uses the real app
```

- Builder and tester agree on what "done" means before any code.
- Agents praise their own work, even when it is poor.
- One game took 20 minutes and $9 alone. With the full harness it took 6 hours and $200, and
  the result was clearly better.

**Core idea:** separate the builder from the judge, and remove each part when the model no
longer needs it.

**Next to yours:** you have the same split. They agree on the test first. You write it in
the plan.

Read:
[long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents),
[harness design](https://www.anthropic.com/research/harness-design-long-running-apps)

### Unhobbling agent harnesses

A guide to rules that helped old models and now slow down new ones. The numbers come from a
small test benchmark.

- A reviewer on every tool call raised the cost by about 89%, with no gain.
- Forced delegation raised it by about 55%.
- One agent with skills often beat a fixed team of specialists.
- Check the finished work once, against clear goals.

**Core idea:** delete the rules that the model no longer needs.

**Next to yours:** it supports your one owner and small number of reviews. It is also a
reason to retest your many MUST rules.

Read: [the post](https://claude.dev/blog/unhobbling-agent-harnesses/)

## Cursor and Grok

Cursor became Grok Build on 30 November 2026, so these belong together.

### Cursor's browser experiment

Hundreds of agents built a web browser in about a week.

```
root planner --> smaller planners --> workers (own copy each)
      ^                                  |
      +----------- one handoff note -----+
```

- Equal agents with shared locks failed. Twenty of them were as fast as two or three.
- One agent with too many roles also failed. It stopped early and said that it was done.
- They removed the quality gate, because hundreds of workers waited for it.
- They accept a small, steady error rate.

**Core idea:** planners don't code, workers don't talk to each other, and speed beats a
perfect main branch.

**Next to yours:** a different goal. It was research, and you ship to a team. The handoff
note with concerns is a good idea.

Read: [scaling agents](https://cursor.com/blog/scaling-agents),
[self-driving codebases](https://cursor.com/blog/self-driving-codebases)

### Cursor's cloud agents

Each agent gets its own computer. It runs the app and sends back a video.

- In February 2026, 35% of Cursor's merged pull requests came from these agents.
- For a bug, the agent records it, fixes it and records it again.
- A video does not replace review. It is an easier place to start.
- So many agents pushed code that they overloaded their own CI.

**Core idea:** give the agent a full computer, and ask for evidence that a person can check
fast.

**Next to yours:** your report describes the proof in words. For UI work, a picture would be
faster to check.

Read: [the third era](https://cursor.com/blog/third-era),
[automations](https://cursor.com/workflows/autonomous-agents),
[the podcast](https://latent.space/p/cursor-third-era/)

### Grok Build

These are product posts from x.ai and grok.com. They do not describe an internal factory.

- In the first version you can approve, comment on or rewrite the plan before any code.
- The new version can run a large task across hundreds of agents and report once.
- Sub-agents can talk to each other, and you can steer any of them.

**Core idea:** one agent engine under the desktop, web and terminal apps, built for many
agents at once.

**Next to yours:** comments on single plan steps would be a nice way to correct an `x-plan`.

Read: [the first CLI](https://x.ai/news/grok-build-cli),
[Cursor is now Grok Build](https://grok.com/news/cursor-is-now-grok-build)

### Lauren Tan, Grok Bot and pstack

The best Grok story is a person. Lauren Tan works on Grok Bot and lets agents merge most of
their own changes.

1. Reports come in from Slack, Linear, X and email.
2. A coordinator groups them and starts agents.
3. An agent reproduces the bug, fixes it and opens a pull request.
4. Verifier agents use the app like a person.
5. The agent merges. She checks samples afterwards.

- She says that her team shipped 11,000 pull requests in the month before her November talk.
- She read every line of the first 600 or so.
- Every repeated mistake becomes a type, a lint rule or a better design.
- It took her six months to get there.
- Not all pull requests are features. Much of it is upkeep.

Her skills are public as **pstack**. A command picks a playbook and copies its steps into
the to-do list, so a skipped step is easy to see.

**Core idea:** earn trust in one loop first. "A factory does not rescue a bad process by
running it faster."

**Next to yours:** you are at the stage that she says comes first. Her next move is to turn
rules into code.

Read: [her talk](https://ai.engineer/code/2026/talks/lauren-tan),
[how she ships](https://intelligentartifact.com/posts/how-lauren-tan-ships-thousands-of-prs-a-month/),
[on trust](https://www.exepert.com/blog/lauren-tan-trusting-coding-agents-verification),
[a pstack copy](https://github.com/JoshueOsuna/pstack),
[a user's trial](https://aliirz.com/the-factory-comes-after-the-loop)

## Other companies

### Stripe Minions

A Slack message goes in. A tested branch comes out, with no person in between.

```
Slack -> [code: load links] -> (agent: build) -> [code: lint, push]
      -> [CI] -> (agent: one fix) -> [CI] -> engineer
```

- Square brackets are fixed code. Round brackets are the agent. Stripe calls this a
  blueprint.
- Over 1,300 of these merged each week in February 2026. A person reviewed each one.
- CI runs twice at most. Then a person takes over.
- Each run gets a dev machine in about 10 seconds, with no production access.

**Core idea:** put the agent inside a workflow written in code, on the same platform that
people use.

**Next to yours:** in your factory the agent is asked to lint and push. At Stripe it can't
forget.

Read: [part 1](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents),
[part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)

### Uber

Uber writes about cost, and about choosing models. It does not describe the full flow.

- More than 70% of pull requests come from agents.
- The cost of a session fell 52% from its June peak, with the model held fixed.
- They built a benchmark of 1,075 tasks from their own merged work.
- A task counts only if its tests fail without the fix. One test turned out to check
  nothing.
- Eleven models shared first place on Go code. The cost of a task varied by more than five
  times.

**Core idea:** measure models on your own merged work, and look at cost together with
quality.

**Next to yours:** your bench is a small version of this. You could add cases from your own
merged changes.

Read: [running it efficiently](https://www.uber.com/us/en/blog/efficient-software-factory/),
[the benchmark](https://www.uber.com/us/en/blog/uber-swe-benchmark/)

### Shopify River

An agent that works only in public Slack channels. Direct messages are not allowed, so
everybody can learn from each session.

- In May 2026, it co-wrote one in eight merged pull requests.
- The conversation is saved. The sandbox can die at any time.
- Port's profile says that a person must approve every change.

Their security post is even better. River takes a vulnerability from fix to proof:

1. Check that the problem still exists.
2. Repair the fix on the newest code.
3. Trust only CI results for that exact commit.
4. Ask the owner one small question, with evidence.
5. After the merge, check that the default branch is really fixed.

**Core idea:** the patch is only the start. The work ends when the main branch proves it.

**Next to yours:** `x-merge` checks that CI is green after a merge. It does not check that
the problem is gone.

Read: [Under the River](https://shopify.engineering/under-the-river),
[the security flow](https://shopify.engineering/river-vulnerability-remediation),
[Port's profile](https://software-factories.port.io/companies/shopify)

### Spotify Honk

One prompt changes many repositories. The agent is kept small on purpose.

- The agent can edit code and run checks. Other systems push and open the pull request.
- No pull request opens if a check fails.
- A judge compares the change with the prompt. It rejects about a quarter, and half of those
  then recover.
- The worst failure is a change that passes CI and is wrong.

**Core idea:** a narrow agent with strong checks is easier to predict.

**Next to yours:** your review checks for extra code. Their judge does the same job, before
the pull request exists.

Read:
[part 1](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1),
[part 3](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3),
[part 4](https://engineering.atspotify.com/2026/4/background-coding-agents-dataset-migrations-honk-part-4)

### Ramp Inspect

A cloud agent with everything that an engineer has: database, logs, feature flags and a
browser.

- A fresh image every 30 minutes makes new sessions start in seconds.
- Several people can work in one session.
- It opens the pull request with the user's own GitHub token. So nobody can approve their
  own change through the bot.
- Its share of merged pull requests went from about 30% in January to 74% in October 2026.

**Core idea:** give the agent the full environment and make it fast. People will then choose
to use it.

**Next to yours:** you also give the agent logs and metrics, through `x-olly`. But `x-reify`
does not call it.

Read: [why we built it](https://builders.ramp.com/post/why-we-built-our-background-agent),
[the launch](https://ramp.com/blog/introducing-inspect),
[on Modal](https://modal.com/blog/how-ramp-built-a-full-context-background-coding-agent-on-modal)

### WorkOS Horizon

A Linear project goes in. A planning agent splits it into issues with an order.

1. A person reviews each issue and adds context.
2. Moving an issue to `In Progress` starts the agent.
3. A person reviews and merges.
4. The merge starts the next issue that was waiting.

- If an agent gets stuck on something, another agent reads the log and proposes a fix to the
  platform.
- They say openly that people are often the bottleneck.

**Core idea:** each run ships work and also improves the factory.

**Next to yours:** very close to your ticket flow, with webhooks. Their log reader is what
`bench mine` could become.

Read: [the post](https://workos.com/blog/project-horizon)

### Databricks

A lead agent runs a team with roles. A ticket board holds the truth. This comes from a news
report about a talk.

- A written mandate says what agents may decide alone.
- Small bug fixes may merge without a person.
- The lead agent did not delegate well until the roles were clear.
- Cloud sessions went from near 0% to over 70% in five months.

**Core idea:** write down which decisions belong to a person.

**Next to yours:** your version is spread over several MUST NOT rules. One short mandate
would be easier to read.

Read: [InfoQ's report](https://www.infoq.com/news/2026/12/databricks-software-factory/)

### Cloudflare's code review

This one only reviews. Up to seven specialists read each change, and one coordinator judges
what they found.

- The size and risk of the change decide how many reviewers run.
- The average review costs $1.19. The median takes 3 minutes and 39 seconds.
- The most useful part of each prompt is the list of things not to report.
- A person can override it. That happened in 0.6% of merge requests.

**Core idea:** many narrow reviewers and one judge give useful reviews with little noise.

**Next to yours:** you limit notes to three and drop guesses. That is the same fight against
noise.

Read: [the post](https://blog.cloudflare.com/ai-code-review/)

### Astro and Cloudflare

An issue pipeline for an open source project. Labels on the issue are the only state.

```
reproduce --> diagnose --> is it a bug? --> fix --> preview build
                                                       |
                           reporter says "works" --> pull request
```

- Each phase has its own agent, so that none of them forces a fix for a bug that is not
  there.
- Open issues fell from over 200 to about 30.
- When the agent fails, they look for unclear code, missing docs or missing tests.

**Core idea:** the person who reported the bug is the best tester.

**Next to yours:** `x-plan` also stops if the bug no longer occurs. A fresh agent for that
question would be harder to fool.

Read: [the post](https://blog.cloudflare.com/astro-issue-triage/)

### Vercel AI SDK

Seven small agents, one for each job: reproduce, fix, review, backport, write docs, analyze
and build.

- After four weeks it wrote 25% to 35% of merged pull requests.
- Open issues fell from 1,022 to 844.
- A person still merges every change.
- Each run ends as success, flawed, blocked or manual. Each failure type has its own kind of
  fix.

**Core idea:** build one step at a time, on your own machine first, and treat failures as
work on the factory.

**Next to yours:** those four labels would fit well in your final report.

Read: [the post](https://vercel.com/blog/building-a-software-factory-for-ai-sdk)

## Tools and kits

### Vercel's factory template

A free template with an unusually clear security design.

- Four agents: triage, plan, build and review. The reviewer uses another vendor's model.
- Two review rounds and two CI repairs at most.
- No merge command exists in its tools.
- "Trust is decided at dispatch, not in the prompt."

**Core idea:** agents do the work, and code and credentials set the limits.

**Next to yours:** almost the same steps and limits. Theirs are enforced.

Read:
[the design](https://github.com/vercel-labs/eve-software-factory-template/blob/main/.github/ARCHITECTURE.md),
[the guide](https://vercel.com/kb/software-factory)

### Factory

A company that sells this. **Factory 2.0** is a vision: signals come in, changes go out, and
monitoring creates new signals. **Missions** is the product for long jobs.

- You approve the plan. Fresh workers then build one feature each.
- Each milestone ends with checks that use the app like a person.
- The median mission takes about 2 hours. The longest ran for 16 days.
- Mostly serial work did better than broad parallel work.

**Core idea:** plan well, use fresh workers, and check at each milestone.

**Next to yours:** good support for one owner for each item. Their milestone check could
help your multi-ticket runs.

Read: [Factory 2.0](https://factory.com/news/software-factory),
[Missions](https://factory.com/news/missions)

### Devin manages Devins

One Devin splits a large task and gives the parts to other Devins. Each one has its own
machine and tests its own work.

**Core idea:** give each narrow task to a fresh agent.

**Next to yours:** your Step 2 does this for separate items. It keeps linked items with one
owner.

Read: [the post](https://cognition.com/blog/devin-can-now-manage-devins)

### LangChain Open SWE

An open kit for company agents. It copies patterns from Stripe, Ramp and Coinbase.

- First isolate the agent. Then give it full rights inside the box.
- If the agent forgets to open the pull request, code does it.

**Core idea:** most company agents share the same parts, so start from a kit.

**Next to yours:** the safety net for a forgotten last step is a cheap idea to copy.

Read:
[the post](https://www.langchain.com/blog/open-swe-an-open-source-framework-for-internal-coding-agents)

### GitHub Agentic Workflows

Agents that run inside GitHub Actions. You write the rule in Markdown. It has been generally
available since 28 October 2026.

- Agents can only read by default. A list says what they may create.
- Agents don't merge.
- Many small agents, with one chore each.

**Core idea:** use CI for fixed rules and agents for judgment, side by side.

**Next to yours:** the easiest place to run a scheduled chore without your laptop.

Read:
[the idea](https://github.blog/ai-and-ml/generative-ai/continuous-ai-in-practice-what-developers-can-automate-today-with-agentic-ci/),
[the release](https://github.blog/changelog/2026-10-28-github-agentic-workflows-generally-available/)

### Gas Town

Steve Yegge's tool for 20 to 30 agents at once. I read only its README, because his post was
blocked.

- A "Mayor" agent hands out work. Workers are called polecats.
- Work state lives in git, so a crash loses little.
- A merge queue tests changes in groups and finds the bad one.
- Three kinds of watchdog look for stuck agents.

**Core idea:** at this scale you need state on disk, watchdogs and a merge queue.

**Next to yours:** too much for you now. Read it when you run more than ten at once.

Read: [the README](https://github.com/gastownhall/gastown)

### Every: compound engineering

A plugin with four steps: plan, work, review, compound. The last step writes down what was
learned.

- It pauses for your approval after the plan.
- 14 agents review in parallel.
- They suggest 80% of your time for plan and review, and 20% for the rest.

**Core idea:** each piece of work should make the next one easier.

**Next to yours:** your Step 5 only suggests a rule after a repeated mistake. They write one
down every time.

Read: [the guide](https://every.to/guides/compound-engineering)

### Google's tutorial

A hands-on lab that builds a small factory with a lead, a builder and a tester.

- The tester gets only the spec, in a fresh session each time.
- This stops "assertion softening", where an agent weakens a test to make it pass.
- Two retries at most.

**Core idea:** builder and tester share the files, but not the conversation.

**Next to yours:** the same reason as your fresh reviewer. Hiding the builder's view from
the tester goes one step further.

Read:
[the codelab](https://codelabs.developers.google.com/codelabs/software-factory-end-to-end)

## Essays

### StrongDM

The most extreme one. People must not write the code, and people must not review it.

- Test scenarios live outside the code, so agents can't cheat.
- They built copies of Okta, Jira, Slack and Google apps to test against.
- They ask how many runs would satisfy a user. The answer is a share, not pass or fail.
- Their target is at least $1,000 of tokens a day for each engineer.

**Core idea:** if nobody reads the code, trust must come from tests that the agent can't
touch.

**Next to yours:** the opposite end. The hidden scenario is the part to copy.

Read: [their site](https://factory.strongdm.ai/),
[Attractor](https://github.com/strongdm/attractor),
[Simon Willison's visit](https://simonwillison.net/2026/Feb/7/software-factory/)

### Dan Shapiro: the five levels

The scale from the start of this report. He says that 90% of "AI-native" developers were at
level 2 in January 2026.

**Core idea:** each level feels like the end, and it isn't.

**Next to yours:** useful for a talk or a post. It gives no method.

Read:
[the post](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/)

### Two pieces on Martin Fowler's site

**Birgitta Böckeler** sorts controls into two kinds. Guides act before the agent writes.
Sensors act after. Each kind is either exact, like a linter, or a judgment, like an AI
review.

**Kief Morris** asks where people stand. In the loop, you fix the output. On the loop, you
fix the thing that made the output.

**Core idea:** when you don't like a result, change the harness.

**Next to yours:** your code rules are guides, and your review is a sensor. Both are
judgment. The exact ones come from each repo's own CI.

Read: [harness engineering](https://martinfowler.com/articles/harness-engineering.html),
[humans and agents](https://martinfowler.com/articles/exploring-gen-ai/humans-and-agents.html)

### Addy Osmani: factories and loops

The best plain overview. He now works on Claude Code.

- Give a loop only as much freedom as you can check cheaply.
- Each loop has its own light switch. Some can go dark, and some can't.
- He prefers fixed steps, with a free agent inside each step.
- A small loop: each morning, find failures, fix each in a worktree, and let a second agent
  check.

**Core idea:** checking is the limit, not writing.

**Next to yours:** his morning loop is `x-jobs` plus `x-reify`. You already own both parts.

Read: [software factories](https://addyosmani.com/blog/software-factories/),
[loop engineering](https://addyosmani.com/blog/loop-engineering/),
[The New Stack's report](https://thenewstack.io/loop-engineering/)

### Geoffrey Huntley: Ralph

One agent, one repo, one task for each loop. Start again with a clean context every time.

- Watch the loop. When it fails in some way, fix the cause for good.
- He compares many talking agents to microservices, "a red hot mess".

**Core idea:** program the loop, and keep it simple.

**Next to yours:** `x-goal` is your Ralph. It keeps the same session, though, where Ralph
starts fresh.

Read: [the post](https://ghuntley.com/loop/)

## Critics and studies

### HumanLayer: why software factories fail

The most important warning. The team stopped reading code in July 2025. Agents then hit
problems that they could not solve. By November, the team decided to rewrite from scratch.

His process now:

1. Agree on the product.
2. Agree on the architecture.
3. Agree on types, method signatures and the call flow.
4. Split the work into thin slices that you can try.
5. Build one to three slices, and read the code each time.

- About 40% of tasks skip all this and go in one shot. That is his guess.
- He claims 2 to 3 times faster, safely. He did not measure it.
- He admits that he can't prove the long-term claim. He also sells tools for this.

**Core idea:** tests answer in seconds, but bad design shows after months. So spend people
on design.

**Next to yours:** your `x-plan` writes his step 3. But you see it after the code, and he
wants you to see it before.

Read:
[the essay](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md)

### The Pragmatic Engineer: what is it anyway?

A history from 1968 until today. Again, I read only the free part.

- Hitachi and others tried software factories decades ago. Training and standards helped
  more than tools.
- He sees better tools today, but no fully automatic factory.
- He likes "dark loops" inside a normal process.

**Core idea:** good engineering beat the factory idea last time.

**Next to yours:** you have a dark loop inside a normal process. That is what he recommends.

Read: [the article](https://newsletter.pragmaticengineer.com/p/what-is-a-software-factory)

### Igor Ostrovsky: factories in September 2026

A survey of public factories, drawn as graphs. He is a founder of Augment, which sells one.

- The big change is who starts the work. The system starts it and then asks you.
- He warns that factories may never get past alerts and simple tickets.

**Core idea:** a factory starts from events, and people approve the key steps.

**Next to yours:** by his definition you don't have a factory yet, because you start each
run.

Read: [the survey](https://igoro.com/archive/software-factories/)

### Sonar: dim factories

A sponsored article, so read it with care. It argues for a middle way between light and
dark.

- Any check can stop the line, like the cord in a Toyota plant.
- A person then gets a record of what was tried and what failed.
- The agent must not be able to change the checks.

**Core idea:** put people where the risk is decided, not on every line.

**Next to yours:** your report after a failed item already works like this.

Read:
[the article](https://www.technologyreview.com/2026/12/11/1152208/why-dim-software-factories-are-the-way-forward/)

### Three studies

**Microsoft Research** tested review agents on known bugs. The best one found 71.9% within
its first five comments. Results dropped sharply on private company code. I read only the
summary.

**METR** asked four maintainers to judge AI changes that passed the tests. They would not
merge about half. The agents had one try and no feedback, so this is a hard test. The models
were from 2024 and 2025.

**More Code, Less Reuse** compared human and agent changes. Agents repeated existing logic
more, at 1.87 times the human score in one repository.

**Core idea:** passing tests and good code are different things, and agent review still
misses bugs.

**Next to yours:** these three are the best evidence for your review rules. They are also a
reason to keep reading the code.

Read:
[Microsoft](https://www.microsoft.com/en-us/research/publication/when-should-a-software-factory-be-lights-off-benchmarking-code-review-agents-on-bug-detection/),
[METR](https://metr.org/notes/2026-03-10-many-swe-bench-passing-prs-would-not-be-merged-into-main/),
[More Code, Less Reuse](https://arxiv.org/html/2601.21276)

## If you only read five

1. [Strands Factory](https://strandsagents.com/blog/introducing-strands-factory/): your
   closest relative.
2. [How the Claude Code team reviews](https://claude.dev/blog/solving-code-review-at-anthropic/):
   review that ends, and risk tiers.
3. [Kiro on human attention](https://kiro.dev/blog/software-factory-human-attention/): when
   to ask a person.
4. [Shopify's security flow](https://shopify.engineering/river-vulnerability-remediation):
   what "done" means, and prompts against code.
5. [Why software factories fail](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md):
   the case against all of this.

## Limits of this report

- Almost every number comes from the team that built the thing. Many of them sell it.
- Many teams count pull requests. Shopify warns that this measures "motion, not
  remediation".
- "Not said" in the tables is common. Blog posts leave out the boring parts.
- Agents read most of the pages in full and took notes with exact quotes. A script matched
  all 371 quotes in those notes to the saved pages. I read all the notes. I read WorkOS,
  Astro, the Vercel AI SDK post and GitHub's release note myself.
- I read only the first part of Google's tutorial, Gas Town's README and Ramp's own post.
- The comparison with your skills is my judgment. I read the skill files and did not run
  `x-reify` for this report.

What I could not read:

- Both Pragmatic Engineer articles after the paywall.
- Steve Yegge's Gas Town post, and posts on X by him, Lauren Tan and Josh Rosen.
- StrongDM's own company blog post. Their factory site worked.
- The full Microsoft paper.
- Part 2 of Spotify's series, which I did not fetch.

What I left out:

- "The Meta Software Factory" is a video about factories that build factories. I saw no sign
  that it is from Meta, the company.
- Coinbase, LaunchDarkly, Ona, Block and Google Jules. I did not research these.
