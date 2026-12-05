# Deep Research

A skill for your own AI agent. Give it a topic and one line of scope. It plans the study in four passes, shows you the plan to revise, then searches and writes one step at a time. The last page is a list of what public sources could not settle, turned into an interview plan.

It is for desk research where the answer is a structured report: an industry, a technology, a market, a policy, a company's sector. It is not for quick facts.

## How it decides

**What makes a piece of research good?** A frame that fits the topic, steps in the right order, a test for each step, sources ranked by credibility, and a list of what is still open.

Five questions and one count, in order.

| | Question | When |
|---|---|---|
| | Pre-search: what can be found? | before planning, 2 queries |
| Q1 | What kind of topic is this? | planning, pass 1 |
| | Type and instruction for each step | planning, pass 2 |
| Q2 | What must be known before what? | planning, pass 3 |
| Q3 | What would a good answer look like, and where is it found? | planning, pass 4 |
| Q4 | Is there search budget left? | before each step |
| Q5 | What could public sources not settle? | after the last step |

Four rules it keeps:

1. Sources are ranked: regulator, industry association, company filings, deal news, consultancy press releases, in that order.
2. Facts are kept apart from judgements. A claim with a single source is marked "to verify".
3. When the search budget runs out, it writes from what it has and says so.
4. What public sources cannot settle is part of the output: ranked by materiality, it becomes the interview plan.

## Use it

You need an agent that can read files and search the web.

**From GitHub.** Give your agent this repository's link and ask it to read `SKILL.md` first, then follow it.

**From a local copy.** Download and unzip the repository. Put the folder where your agent keeps its skills, or simply point the agent at the folder.

Then ask as you normally would:

> Use the deep-research skill. Topic: sodium-ion batteries for stationary storage. Scope: who is building capacity, and how far the cost is from LFP.

It will come back with a plan first. Change what you want, then tell it to go.

The default budget is 9 searches for the whole run. Say so if you want more or fewer.

## See it plan

[`examples/sodium-ion-storage-plan.md`](examples/sodium-ion-storage-plan.md) shows the planning phase on a real topic: the two pre-search queries, what they returned, and the plan after four passes. It stops at the plan; no report was written for the example.

## What is in here

```
SKILL.md                                 the procedure your agent follows
examples/sodium-ion-storage-plan.md      the planning phase, worked through
```

There is no code. The skill is instructions only, and uses whatever search tool your agent already has.

## Status

Version 0.3. The method comes from a working tool described at [time-return.bid/research](https://time-return.bid/research/). Versions 0.1 and 0.2 were each run from start to finish by an independent agent on the same topic ([issue #1](https://github.com/Mashedoat/deep-research/issues/1)). In the second run, new evidence reached the later sections and the last page without the agent being told which to change. The first draft still missed the primary record, so 0.3 adds a check: before a gap that would change a conclusion goes to an interview, look for whoever publishes the original. Version 0.3 has not been rerun, and no run has yet been on a second topic. If you run it and something is unclear, an issue is welcome.

MIT licence.
