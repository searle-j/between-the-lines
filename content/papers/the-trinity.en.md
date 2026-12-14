---
title: The Trinity
date: 2026-12-01
type: paper
publish: true
description: "The Trinity organizes tasks into a tree by the capabilities they require, keeps a harness at each node, and improves each harness in simulated worlds built to practice just those capabilities."
---
## Bibliographic Information

- title: The Trinity: Capability-Driven Recursive Self-Improvement for Multimodal Agents
- authors: Weidong Tang, Ruiheng Wang, Jingxuan Zhang, Hexin Wang, Haoyuan Chen, Zhengfeiyang Zhang, Yixing Ma, Zichen Jiang, Ziyu Guo, Haodong Li, Zhengbo Jiao, Zhiqing Cui, Xinxiang Yin, Shuo Liang, Zhenglin Wan, Hongzhan Lin, Wangbo Zhao, Kaipeng Zhang, Pengfei Zhou, Odin Zhang, Yang You
- institution: InfRec, Xidian University, Tongji University, National University of Singapore, UC Berkeley, The Chinese University of Hong Kong, The Hong Kong University of Science and Technology, The University of Hong Kong, Shanghai Innovation Institute
- venue / publisher: arXiv
- publication year: 2026
- link / code & data:
  - paper: https://arxiv.org/abs/2610.36077
  - code: https://github.com/InfRec-Cardinal/The-Trinity
  - project page: https://trinity-rsi.github.io/

---

## TL;DR

- Harness optimization can aim for one of two things: a harness focused on a single problem, or a general-purpose harness that works across many tasks.
- The first tends to overfit. The second struggles because different tasks call for very different capabilities.
- The proposal: group tasks that need the same capabilities, even if they look nothing alike, and give each group its own harness. Then build simulated worlds for practicing just those capabilities and improve the harnesses there.

---

## Summary

### Motivation

- There's a lot of recent work on Recursive Self-Improvement (RSI), where an agent keeps improving its own harness.
- Most of it runs into a dilemma.
  - Tune a separate harness for each task, and it tends to overfit to that task.
  - Try to solve many problems with one harness, and their requirements often turn out to be too different.
- So what do we do?
- The core idea of The Trinity is to train one harness on several tasks, but only on tasks that call for similar capabilities.
  - Tasks that need similar capabilities share a harness, even if they look different on the surface. Tasks that need different capabilities get separate harnesses.
  - For example, ARC-AGI-3, a pixel-based game, and Micromouse, a maze exploration task, call for similar capabilities: reading the current situation from an image, then predicting how an action will change it.
- **Practice environments.** Once tasks are sorted by the capabilities they require, build practice tasks and environments that target just those capabilities, and improve the harness inside them.
- (The authors also point to the use of multimodal agents as one of their core contributions. Nice.)

### Method

- The Trinity's algorithm uses three types of agents.
  - **Creator** builds the practice worlds.
  - **Explorer** works out solutions inside those worlds.
  - **Evolver** reads the solution logs and improves the harness.
- Before the training loop starts, the capabilities needed to solve the tasks are sorted into six categories.
  - First, Explorer runs the 28 benchmarks with the base harness and records logs. *(Author's note. The 28 benchmarks contain 892 tasks in total, but the paper doesn't report how many of them were used.)*
  - Several independent agents read the logs and each propose a capability taxonomy.
  - Another agent merges the proposals into a taxonomy of six capabilities and 30 detailed failure types across them.
    - The six capabilities are perception and state tracking, hypothesis and counterpart inference, constraint checking and feedback repair, goal commitment and value trade-off, video evidence acquisition, and video comprehension.
- **Building the capability tree.** Next, each task is labeled with capabilities, and the labels take the form of a tree. *(Author's note. I wasn't convinced by this part. More on that below...)* It works roughly like this.

| Step | Example |
| --- | --- |
| First, identify the capabilities each task requires. | Task 1 needs capabilities a and c. |
| Next, count how many tasks each capability appears in to judge how general it is. | If 100 tasks require capability c, its generality score is 100. Say capability a is tied to 50 tasks, so its score is 50. |
| Now, for each task, put the more general capabilities first. | Task 1 needs capabilities c and a. |
| Finally, turn each sorted combination of capabilities into a tree node. The top node is the root. | root - c - ca - cad - cadb - ... |
| Then assign each task to its node. | Task 1 goes to node ca. |

- With everything in place, it's time to walk through every node from parent to child and build a harness that fits each one! Roughly, this is what happens at a node.
  1. **Create a practice task.** Evolver designs the task, and Creator builds the environment to match.
     - Say the goal is to build the capability of checking constraints. Evolver proposes a task where one robot stands on a plate to hold a gate open while another robot passes through. Creator then implements it as a working environment.
  2. **Check its difficulty.** Explorer attempts the task with a base harness reserved for difficulty checks. Creator reads the solution log and adjusts the difficulty as needed.
  3. **Solve and improve.** Explorer attempts the task with the node's latest harness. Evolver reads the solution log, finds what needs work, and updates the harness.
  - One more thing: functions built at a parent node are also passed down to its children. If the parent developed a constraint-checking function, for example, the child tries it out. If its score actually goes up, it adopts the parent's approach.
- The resulting harnesses are then evaluated on the original benchmarks too.
  - In actual use, a Router picks a suitable harness. It looks at the task description, the first observation, and past execution records, then selects one of the prepared harnesses. Explorer carries out the task with help from that harness's helper functions.

### Experiments

- Claude Opus 5 is used everywhere.
- There are 28 training benchmarks and 18 test benchmarks.
  - They cover a variety of areas, including rule discovery, constrained problem solving, perception and control, multi-agent games, and long-horizon tasks.
- Skills are used as well. Before evaluation, the agent gets five practice runs on each benchmark and is allowed to summarize the logs into skills. *(Author's note. Suddenly allowing skills might feel like cheating, but the authors report an honest ablation. Skills alone do improve performance, but the gain was largest when they were combined with The Trinity's approach.)*
- There are two main questions.
  - Does the capability tree work better than other ways of dividing up the tasks?
  - Do harnesses built in simulated worlds also work on real tasks?

### Results

- Overall, harnesses fitted in simulated worlds worked well on real tasks too.
  - In particular, the Real2Sim2Real strategy worked: extract capabilities from the training benchmarks, build simulated environments around those capabilities, fit the harnesses there, and then run them on the test benchmarks.
- Building simulated environments worked better than training on the benchmark tasks alone. *(Author's note. The simulated setup did use more tokens, though. And the paper doesn't seem to say whether the comparison was fair, with the simulated setup getting no extra chances to learn...)*
- The capability tree strategy worked well. Performance improved when functions suited to each capability were added.

---

## Reflections

- The premise of not chasing a one-size-fits-all harness for every task strikes me as effective and practical.
- The "capability tree" as a branching strategy doesn't feel clean to me, though. A capability being more general doesn't seem to make it a foundation for building more specific ones. I'm also not sure the interactions between capabilities have to be hierarchical the way a tree implies.
  - There is an experiment meant to justify the tree, but its budgets don't look evenly matched. So it doesn't really answer the question, "Isn't the tree just better because it allows a more complex harness?" For that reason, I'm still left wondering whether it really had to be a tree.
  - The capability tree is only an implementation choice. It seems somewhat unrelated to the idea of learning general capabilities first and specific ones after, which is a kind of curriculum learning. Could there be other ways to realize that good idea without insisting on a tree?
- On the other hand, grouping tasks by capability does seem practical. The routing-based recipe for real-world use suggests a positive answer to the question, "Can a capability taxonomy that took so much effort to extract be reused?"

---

## Takeaways

- There may be no one-size-fits-all harness that works for every task...

---

## Next reading

- None

---

#AI #LLM #agent #harness #optimization #multimodal #curriculum_learning #sim2real #self_improvement
