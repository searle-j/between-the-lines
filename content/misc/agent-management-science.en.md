---
title: Agent Management Science
date: 2026-12-08
type: misc
publish: true
description: "Agent Management Science proposes treating how we organize and manage agents as a science, showing through experiments that management science concepts like groupthink, contingency theory, and superstitious learning carry over to agent teams."
---
## Bibliographic Information

- title: Agent Management Science: The New Science of Managing Agents
- authors: Barrett Lattimer, Derek Chong, Ananjan Nandi, Xu Li, Dilara Soylu, Simon Yu, Jiuding Sun, Christopher D. Manning, Arvind Karunakaran, Weiyan Shi
- institution: Northeastern University, Stanford University
- venue / publisher: Agent Sciences Research Initiative (ASRI) blog
- publication date: 2026-12-01
- link / code & data:
  - post: https://agent-sciences.org/blog/ams/
  - experiment code and logs: https://github.com/agent-sciences/agent-management-science-results
  - builder: https://github.com/agent-sciences/builder
  - example systems: https://github.com/agent-sciences/systems

---

## TL;DR

![Figure 1](../../assets/agent-management-science/figure-1.png)

- How AI agents are deployed and managed largely determines how well the whole agent system performs, yet effective agent management remains more a matter of gut feeling than science.
- The authors propose Agent Management Science (AMS), the study of how to deploy and manage one or more agents to achieve a goal.
- Their experiments support the claim that successful theories from the tradition of human management research (e.g., groupthink, contingency theory, superstitious learning) hold up when applied to agent systems too.

---

## Summary

### Motivation
- Plenty of studies show that how agents are configured and managed matters in an agent system. Adding or changing an agent can make the whole system better, break it, or even push it into dangerous behavior.
- Yet agent management is still done by feel rather than by science. With 40% of large US companies looking to scale up their agent systems, that's a real cause for concern!
- Hence the need for AMS. Scientifically analyzing and managing the collective behavior of agents from a management perspective is no longer optional. It's a must.

### Lessons from human management
- Management science has studied the collective behavior of humans for decades.
- Of course, AI agents differ from humans in many ways, so not every aspect of management science will carry over to agent systems. For example, agents have no appetite for incentives, and their memories can be mechanically erased.
- But some of it surely will, as we'll see below!

### Building better systems with management science
- When we hand agents a problem too hard to solve in a single request, we reach for all sorts of tricks, but the basic recipe is to have multiple agents work on a long-running task in a loop. Put simply, several agents keep iterating indefinitely until the problem is solved.
- The trouble is that the agents often converge too quickly on a single half-baked answer.
- Management science already has plenty of ways to deal with exactly this problem!
  - Have everyone look for solutions independently.
  - Have solutions evaluated by a department with no stake in them.
  - Go back to an earlier stage when a solution is rejected.
  - And so on...
- And the authors applied these methods to an agent system and sharply raised its accuracy on math problems.

### Managing humans and agents alike
- So how much does management science actually help? Let's find out through three small experiments!

#### Experiment 1. Agent teams are prone to groupthink.
- Eight Qwen3.5-9B agents worked on hard math problems (MathArena), and the only thing varied was how often they could see each other's work.
- The more often they consulted one another, the more often they ended up with the same solution, right or wrong (for wrong answers, from 11% to 33%).

#### Experiment 2. There is no one-size-fits-all org structure.
- Ten coding agents were grouped either as a single team or as two teams of five, and the two setups were compared on program reconstruction tasks (ProgramLab).
- Of the 18 tasks, the single team did better on 14 and the two teams did better on the other 4. In other words, which structure works better depends on the task.

#### Experiment 3. Learning from experience is inherently hard.
- When agents revise their own harness, can they achieve real improvement from noisy evaluation scores?
- The authors applied harness optimization methods such as GEPA and Meta-Harness to a benchmark called tau2-bench. Of the 150 candidates that came out ahead of their parents, only 22% showed a difference of at least one standard error. In other words, optimizers often mistake a lucky score for an improvement and head off in the wrong direction.
- For reference, management science calls it superstitious learning when an organization draws the wrong lessons from its experience. The remedy is to experiment systematically or to ask what would have happened had things been done differently.

### Autoresearch won't solve agent management
- Then couldn't we just let agents find the principles of agent management on their own by trying out one change after another (i.e., autoresearch)? *(Author's note. This question is the highlight of the post.)*
- The authors think that's unlikely to work. Autoresearch finds one decent solution. It doesn't propose any principle of management.
  - Experiments cost too much for agents to build good management principles from the ground up every time. It's more efficient to use the principles management science has already discovered through countless studies.
  - In short, the point is to avoid a cold start.
- So it makes sense to sketch out a few structures for the agent system using management science and the knowledge of domain experts, and to use autoresearch to validate them!

---

## Reflections

- Bringing a management perspective into agent systems seems like an idea worth trying. But...
  - Does it really have to be a symbolic approach, so to speak, where we build common-sense structures on top of management principles? Wouldn't a computational view that allows for unexplainable structures have more room to grow?
  - If a cold start is really that unappealing, couldn't we just hand the vast management science literature to an agent that designs the organization?
- As for the bigger picture, can the banner of targeting agent systems with no humans in them at all really scale? Research areas like Human AI Task Allocation have been emerging lately. Rather than "transplanting" management science into agent systems, wouldn't it be better to "incorporate" agents into existing management science as a new kind of actor?
  - Of course, I know nothing about management science... but imagination is free...!
- Also, if this is management science, I'd expect cost-benefit analysis to show up as an important variable. I can't help wondering whether the authors approached it with too much of an engineer's mindset.

---

## Takeaways

- "Managing" agents <- we've reached an era where people say things like this.

---

## Next reading

- None

---

#AI #LLM #agent #organization #management_science
