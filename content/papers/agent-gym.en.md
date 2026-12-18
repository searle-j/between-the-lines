---
title: AgentGym
date: 2026-12-14
type: paper
publish: true
description: "AgentGym is a framework that puts 14 environments and 89 tasks behind one interface to evaluate LLM agents and train them to improve themselves through repeated exploration and learning."
---
## Bibliographic Information

- title: AGENTGYM: Evaluating and Training Large Language Model-based Agents across Diverse Environments
- authors: Zhiheng Xi, Yiwen Ding, Wenxiang Chen, Boyang Hong, Honglin Guo, Junzhe Wang, Xin Guo, Dingwen Yang, Chenyang Liao, Wei He, Songyang Gao, Lu Chen, Rui Zheng, Yicheng Zou, Tao Gui, Qi Zhang, Xipeng Qiu, Xuanjing Huang, Zuxuan Wu, Yu-Gang Jiang
- institution: School of Computer Science, Fudan University; Institute of Trustworthy Embodied Artificial Intelligence, Fudan University; Institute of Modern Languages and Linguistics, Fudan University; Pengcheng Laboratory
- venue / publisher: ACL
- publication year: 2025
- link / code & data:
  - paper: https://aclanthology.org/2025.acl-long.1355
  - website: https://agentgym.github.io/

---

## TL;DR

- There was no unified environment for training and evaluating LLM agents across many tasks of different kinds.
- AgentGym runs each of its 14 environments as its own server and ties them together behind a single interface, so you get one unified environment.
- On top of that, the paper proposes AgentSTaR, a training method that takes the trajectories where the agent succeeded at a task on AgentGym and trains the agent on them again.

---

## Summary

### Motivation
- LLM-based agents are showing a lot of promise.
- But there was no unified simulation environment that offers diverse tasks through a single interface, so these agents were hard to train and evaluate.
- This paper introduces AgentGym. AgentGym offers 7 domains, 14 environments, and 89 tasks.
  - The 7 domains are web navigation, text games, household tasks, digital games, embodied tasks, tool use, and programming.
  - Note that the experiments in this paper use only 11 of the 14 environments.
- The goal is to see whether performance improves when the agent explores the AgentGym environments on its own and the resulting trajectories are fed back into the model to update its parameters.

### What AgentGym proposes
- AgentGym basically gives agents interactive environments in the ReAct format, that is, in the form 'thought - action - observation - thought - action - ...'.
- In these environments, input, output, and the decision-making in between work as follows.
  - Input: all kinds of input, such as text, HTML, and code
  - Decision-making in between: set up so that multi-turn planning and reasoning are possible
  - Output: all kinds of output, such as text, code, API calls, and embodied actions
- And it brings the different environments together behind a single interface, like this.
  - `/createEnv`: create a new environment
  - `/observation`: get what can currently be observed from the environment
  - `/available_actions`: look up the actions that can be taken right now
  - `/step`: take an action
  - `/reset`: reset the environment
- Each environment stays up as its own server, and what they share is the interface for sending requests to each server.

### Running AgentGym
- Now it's time to see how effective AgentGym is.

#### Building the data
- First, build the data. Training an agent takes two kinds of data.
  - Instructions: text that spells out each task the agent has to solve. e.g., in the web shopping environment, "Find me black men's pants in size L for under 50 dollars"
  - Trajectories: the record of an agent taking one instruction and working through it to the end, repeating the ReAct loop (thought - action - observation).
- To start, collect some 20,000 instructions from various benchmarks. If that doesn't seem like enough, generate more with rules or an LLM.
- Next, split the collected instructions into training and evaluation sets.
- For the training instructions, build expert trajectories that serve as model answers.
  - For instructions that come with the correct actions, GPT-4-Turbo adds the reason behind each action.
  - For instructions without a known answer, GPT-4-Turbo or a person tries the task directly, and only the successful attempts are kept.
- The 6,130 expert trajectories collected this way make up AgentTraj, and AgentTraj-L is the same thing scaled up to 14,485 with the same method. The plan is to compare the two later and check whether more data means better performance.

#### Training the agent
- Now train the agent on this data. The goal is a single model that handles tasks across many environments well.
- There are two ways to train it.
  - SFT: train the model to reproduce the trajectories in AgentTraj as they are.
  - AgentSTaR: the authors' method, which feeds the trajectories the agent produces while exploring the environments back into model training. So it repeats 'explore the environments - update the model - explore the environments - ...'. Naturally, only the trajectories that the AgentGym environments judge successful are used for the update.

### Experiments
- With the setup done, it's time to actually run the experiments.
- Model to train: Llama-2-Chat-7B.
- Agent conditions to compare.
  - Control group: AgentTraj + SFT
  - Experimental group 1: AgentTraj-L + SFT
  - Experimental group 2: AgentTraj + SFT, followed by 4 rounds of exploration and learning with AgentSTaR
  - The main comparison is between the last two. In other words, which is better: handing over more data, or letting the agent explore on its own?

### Results
- In the end, exploring on its own mostly came out ahead. The AgentSTaR agent scored higher than the AgentTraj-L agent in 7 of the 11 environments.
- AgentSTaR even did better than a commercial model in some cases. It outperformed GPT-4-Turbo in 4 of the 11 environments. On the web shopping task in particular, the success rate was 15.5% for GPT-4-Turbo and 76.5% for the AgentSTaR agent.
- As the authors see it, AgentSTaR performed well because it got to learn from diverse data. There are 20K instructions in total, but AgentTraj covers only about 6K and AgentTraj-L about 14K. It could learn from that many instructions because the agent generated the trajectories itself instead of relying on a better model or human solutions. So the story is that it was efficient enough to cover more data, and performance went up as a result. *(Author's note. It's a pity that the exact costs aren't reported, though.)*
- There's a limitation too, though: the experiments only used small open-source models, so it's unclear whether this holds up on bigger ones.

---

## Reflections

- On the motivation
  - I deeply agree with the idea that many environments need to be managed in a unified way.
  - It's well known that training a model again on data it inferred itself (self-supervised learning) works, and there's even a paper that proves it mathematically. But I think that proof was limited to label classification, so it made me wonder whether a proof is possible for trajectory learning like this as well. Proof or not, I liked the attitude of taking a well-known technique and extending it to a new setting.
- What I found lacking
  - Did the failed trajectories really have to be thrown away instead of being used for training? It felt like a waste. In practice every bit of data often counts, so it'd be nice to keep them and put them to good use.
  - There doesn't seem to be any cost reporting. Even just the number of tokens generated in each condition would have been nice. (Researchers report costs so rarely these days that I think I even saw a paper proposing a protocol for reporting costs in tokens...!)
- Other thoughts
  - This isn't a criticism of the paper, but from an implementation standpoint, keeping every environment up and running looks hard once you scale out to bigger data. The system would have to be designed well.
  - The logic of comparing AgentTraj-L against AgentSTaR is clean, and I like it!

---

## Takeaways

- Simulation environments for training and evaluating agents are so important it goes without saying.

---

## Next reading

- None

---

#AI #LLM #agent #benchmark #evaluation #reinforcement_learning #self_improvement #self_supervised_learning
