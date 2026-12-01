---
title: ScholarEvolve
date: 2026-12-01
type: paper
publish: true
description: "ScholarEvolve searches for research papers, implements their techniques as harness modules, and tests combinations to improve agent reliability."
---
## Bibliographic Information

- title: Learning from Research: Toward Lifelong Agent Harness Evolution
- authors: Jingbo Yang, Kwei-Herng Lai, Xiaowen Wang, Yaar Harari, Evgeniy Gabrilovich, Shiyu Chang
- institution: UC Santa Barbara, Microsoft
- venue / publisher: arXiv
- publication year: 2026
- link / code & data:
  - paper: https://arxiv.org/abs/2609.40169
  - code: https://github.com/UCSB-NLP-Chang/ScholarEvolve

---

## TL;DR

- Harness optimization usually has a coding agent read failure logs and patch the harness.
- That ties the search to past experience and can lead to the same kinds of changes over and over.
- What if the agent searched for research papers, read them, and implemented what it learned in the harness?

---

## Summary

### Motivation

- Many harness optimizers, including Meta-Harness, show a coding agent execution logs and ask it to improve the harness.
- The authors identify three limitations.
  - **Narrow search.** Even with freedom to edit the code, the agent can get stuck making changes that go nowhere.
  - **Limited knowledge.** Failure logs show what needs fixing, but offer little guidance on how to fix it. The agent ends up drawing on its own knowledge and trying similar ideas.
  - **Slow adaptation.** Harnesses often support applications. Waiting for something to break before fixing it makes for an unreliable service.
- ScholarEvolve has an agent find and read papers, then use their techniques to improve the harness.
  - The idea is to broaden the search with recent research and improve the harness before the application breaks.
  - Its main focus is making tasks the agent can already solve more reliable.

### Method

- Start by splitting the harness into five modules for tools, context, skills, memory, and workflow. Explore improvements to each module independently, then run this loop.
  1. **Search the literature.** A research agent reads failure logs, identifies missing capabilities, and turns them into search queries to collect papers from arXiv.
  2. **Group papers by module.** The research agent sorts papers by the harness module they could improve. It filters out papers too similar to techniques already tried.
  3. **Write implementation plans.** The research agent reads the papers, appendices, and public code, then writes implementation plans covering all five modules.
  4. **Implement candidates.** An implementation agent follows the plans to build candidate harnesses, each replacing one module.
  5. **Combine modules.** Evaluate the candidates on validation tasks, then build and evaluate harnesses that combine promising modules.
  6. **Select a harness.** Replace the current harness only when a candidate delivers a statistically significant improvement.
  7. **Repeat.** Go back to the literature search. If progress stalls, pause and resume when new papers become available.
- The authors compare this to a genetic algorithm. Techniques drawn from papers provide mutations, combining modules provides crossover, and validation provides selection.

### Experiments

- The task agents use Qwen3.5-27B or GPT-5.4-mini.
- Both the research and implementation agents use GPT-5.4.
- The benchmarks are AppWorld for working with APIs across apps, and tau2-bench Telecom for telecom customer support.
- The baselines are the initial harness and Meta-Harness.

### Results

- As intended, the main gain was more reliable success on tasks the agent could already solve. Progress on harder tasks was limited.
- With both task models, ScholarEvolve outperformed the initial harness and Meta-Harness on every metric. On the AppWorld test set featuring apps unseen during training, Qwen's task completion rate rose from **49.6% to 63.6%** over the initial harness.
- Combining modules worked better than the best single-module patch. But taking the highest-scoring modules from their individual evaluations didn't always produce the best combination.
- When papers were introduced in three batches by publication date, performance improved with each batch. Meta-Harness plateaued over the same number of iterations.
- Some techniques hurt performance. Three of the twenty patches substantially reduced it.

### Additional Details

- Examples of the generated code, using Qwen on AppWorld.
  - **Tools.** Add a macro for looking up API documentation, and check and repair code syntax before execution.
  - **Context.** Score chunks of history by relevance to the task and recency, then allocate space accordingly.
  - **Skills.** Extract recurring API call sequences from successful runs and organize them into pseudocode procedures.
  - **Workflow.** Planning, solving, and critique roles each propose actions, and a verification role chooses among them.
- Much of the gain came from consistency. About 73% of the tasks that improved with Qwen had already succeeded in one or two of three attempts. Some tasks also got worse, with 221 improving and 57 regressing.
- Some failures responded much better to the changes than others. Response-format failures fell by more than half, from 492 to 206. Constraint violations and failures to retrieve enough information barely changed.
- The same paper could lead to different outcomes across models. A candidate based on CoEvo-Mem substantially hurt Qwen's performance, while GPT-5.4-mini adopted it as the final memory module. What gets evaluated is the implementation for a particular model and harness.
- The selection rules are simple. Sort topic clusters by size, then pick one paper from each in turn. Rank module combinations by the sum of their individual improvements and test only a shortlist.
- Skills and memory are built solely from successful runs on the optimization tasks, and their contents stay fixed during evaluation.
- Improving the harness before something breaks remains a design goal. The three-batch experiment reconstructed the arrival of research by publication date. Whether this prevents failures in live applications still needs to be tested.

---

## Reflections

- With AI capabilities climbing and AI-written papers arriving every day, do I really need to read and implement all this research myself? That question led me to this paper.
- My takeaway is to hand as much of that work to AI as possible.
- If reading and trying every paper seems inefficient, or we simply can't afford the compute, it could help to filter research against our goals before implementing it. That probably means looking into AI scientist research beyond harness optimization.

---

## Takeaways

- If we keep giving AI more autonomy, do we end up with an AI scientist or an AI-run research lab?

---

## Next reading

- None

---

#AI #LLM #agent #harness #optimization #evolutionary_search #AI_scientist
