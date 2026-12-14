---
title: GUARD
date: 2026-11-27
type: paper
publish: true
description: "GUARD has two candidate revisions compete on the same tasks each round and learns from the difference between the winner and the loser, improving the harness without reference answers and without regressing."
---
## Bibliographic Information

- title: GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance
- authors: Minghe Zhang, Xuetao Kang, Yifei Ming, Yanfei Chen, Han Yu, Yufan Zhuang, Chen-Yu Lee
- institution: Google Cloud
- venue / publisher: arXiv
- publication year: 2026
- link / code & data:
  - paper: https://arxiv.org/abs/2611.23476

---

## TL;DR

- When an agent keeps revising its harness from its own experience alone, it often ends up worse than where it started.
- With nothing to compare the current revision against, it's hard to tell why the score went up or down.
- Take a cue from contrastive learning *(Author's note. The concept of contrastive learning doesn't appear in the paper. To me, though, the heart of the method is telling apart similar things that work from those that don't, so I went ahead and brought it up...!)*: produce two revisions each round, score them, and carry the lessons from the difference between the winner and the loser into the next round.

---

## Summary

### Motivation

- Agents these days are made of a frozen model plus an editable harness. When the agent improves that harness on its own from experience, it's called Recursive Self-Improvement (RSI).
- But an agent that keeps revising its harness from its own experience alone tends to slide backward. It forgets things it used to do well, or unverified rules pile up...
- The cause is that each new revision gets adopted as soon as the score goes up, without a proper look at why the score rose or fell.

### Method

- GUARD revises the harness (i.e., rules, skills, and MEMORY.md) as follows. The basic setup is two independent lineages, each evolving with its own memory.
  1. **Solve.** Run the tasks with the current harness.
  2. **Score and plan.** A scoring agent grades the runs against fixed criteria, then works out what to improve.
  3. **Write two revisions.** A revision agent writes two revisions accordingly. Both get the same list of things to improve, but each lineage keeps its own memory.
  4. **Compare the revisions.** Score both revisions on the same tasks and compare them.
  5. **Update the memories.** The winning side works out why it won and the losing side why it lost, and each updates its own memory.
  6. **Repeat.** Go back to step 1.
- In the end, the goal is to use the best harness left standing.

### Experiments

- All agents use Gemini 4. In some experiments, gemini-3.8-flash solves the tasks while claude-opus-5-5 handles scoring and revision.
- The benchmarks include EvoHarnessBench, where tool specifications change from stage to stage, Drift Gauntlet, where the type of task shifts without warning, and PAST-Bench, which tests whether a personal assistant retains its memories and skills, among others.
- The baselines are existing self-improvement methods such as RRSI, GEPA, and Meta-Harness.

### Results

- GUARD had the highest accuracy on EvoHarnessBench at 80.8%, with the runner-up at 74.5%. It also used less than half as many tokens per task as the base agent.
- On Drift Gauntlet, its average performance never dropped across the 12 transitions where the type of task changes. The existing methods dropped at 3 to 8 of the 12. In other words, it improved without degrading!
- Pitting two revisions against each other beat writing one revision at a time on the same budget, 81.1% to 78.9% in accuracy. It also led to far fewer rejections at the acceptance check.
- **Ablation.** Removing failure categorization or the acceptance check hurt performance. Without the acceptance check, some domains ended up worse than where they started.
- On PAST-Bench, its task scores were on par with existing methods.

---

## Reflections

- Drawing inspiration from established machine learning techniques seems like a good move. I think the techniques that have survived this long capture, to some degree, how the universe actually works. So applying them to a fairly new topic like RSI can still pay off.
- I also liked that the experiments were designed to isolate the effect of a single technique as cleanly as possible. Some papers pile on all sorts of messy workflows to squeeze out performance, which can get tiring to read. GUARD comes across as refreshingly tidy in that respect.

---

## Takeaways

- The classics are always worth revisiting.

---

## Next reading

- None

---

#AI #LLM #agent #harness #optimization #continual_learning #evolutionary_search #contrastive_learning #self_improvement
