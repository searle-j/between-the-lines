---
title: PettingZoo
date: 2026-12-11
type: paper
publish: true
description: "PettingZoo gives multi-agent reinforcement learning environments a Gym-like standard API, built on the AEC model where agents act one at a time."
---
## Bibliographic Information

- title: PettingZoo: A Standard API for Multi-Agent Reinforcement Learning
- authors: J. K. Terry, Benjamin Black, Nathaniel Grammel, Mario Jayakumar, Ananth Hari, Ryan Sullivan, Luis Santos, Rodrigo Perez, Caroline Horsch, Clemens Dieffendahl, Niall L. Williams, Yashas Lokesh, Praveen Ravi
- institution: Swarm Labs; Department of Computer Science, University of Maryland, College Park; Department of Electrical and Computer Engineering, University of Maryland, College Park; Department of Mechanical Engineering, University of Maryland, College Park; Maryland Robotics Center, University of Maryland, College Park; Faculty of Electrical Engineering and Computer Science, Technical University of Berlin
- venue / publisher: NeurIPS
- publication year: 2021
- link / code & data:
  - paper: https://proceedings.neurips.cc/paper_files/paper/2021/file/803f7c4c3ff61b71be53a0c803bfb57f-Paper.pdf
  - code: https://github.com/Farama-Foundation/PettingZoo

---

## TL;DR

![Figure 1](../../assets/petting-zoo/figure-1.png)

- Single-agent reinforcement learning (RL) has Gym, a standard API modeled on the POMDP, while multi-agent RL had no standard at all.
- That's because multi-agent RL has no state-transition model that's treated as the standard the way the POMDP is.
- This paper proposes AEC, a mathematical model of multi-agent settings, as that standard, and introduces PettingZoo, a library you can actually use.

---

## Summary

### 1. Introduction
#### What it proposes
- Interest in MARL (Multi-Agent Reinforcement Learning) keeps growing.
- But with no standard API, there aren't many MARL learning libraries.
- So the authors propose PettingZoo, an environment library built for MARL. It's written in Python and offers a standard API that works across many different kinds of environments.
#### Why PettingZoo is needed
- Before PettingZoo, MARL APIs were built on two mathematical models.
  - POSGs: Partially Observable Stochastic Games
  - EFGs: Extensive Form Games
- While building PettingZoo, though, the authors found that neither model is enough to handle every RL task cleanly.
- So they define a new mathematical model, AEC (Agent Environment Cycle), and design the PettingZoo API on top of it.

### 2. Background and Related Works

- Before getting into multi-agent settings, let's look at what a standard single-agent learning environment looks like. A great example is OpenAI's Gym. Gym designed its RL interface around the POMDP. The POMDP can express many RL problems and is a form RL researchers already know well, which is how Gym became the standard library.

```python
import gym

# make and init env
env = gym.make("CartPole-v0")
observation = env.reset()

# run training
for _ in range(1_000):
    action = policy(observation)
    observation, reward, done, info = env.step(action)
```
- MARL, however, has no standard library like this.

#### 2-1. Partially Observable Stochastic Games (POSG)
- That doesn't mean MARL has no models at all. The best known is the POSG, which is similar to the Gym setup above.
- The algorithm in brief
  - There's just one difference from Gym. There are multiple agents, and they all observe together, step together, and get rewarded together. Nobody gets ahead or falls behind. Everyone moves in step.
- The pros and cons of this approach...
  - **Pro.** You can reuse single-agent learning methods as they are.
  - **Con.** In turn-based games, you have to feed dummy actions to every agent whose turn it isn't. It's also hard to express cases where the number of agents changes midway. *(Author's note. To be fair, you could solve this by tidying up the list of agents once at the end of each loop. If the point was that managing agents dynamically is hard, it would have been better to say that parallel or asynchronous processing is hard.)*

#### 2-2. Extensive Form Games (EFG)
- For turn-based MARL, a good mathematical model is the EFG, which comes from game theory. In an EFG, the environment plays a bigger role.
- The algorithm in brief
  - **Environment's turn.** It looks at the history so far and decides by the rules whose turn it is, what information to give that agent, and which actions are allowed, then hands all of that to the loop.
  - **Loop's turn.** It calls the agent, passing along that information.
  - **Agent's turn.** Based on what it received, it picks one of the allowed actions and submits it to the loop.
  - **Loop's turn again.** It passes the action on to the environment.
  - **Environment's turn again.** It appends the action to the history.
  - Then go back to the start and repeat.
- The pros and cons of this approach...
  - **Pro.** This fixes the POSG's drawbacks. Only one agent acts per turn, so there's no need for dummy actions, and agents can join or leave midway without trouble.
  - **Con.** That's all well and good, but the algorithm's own state management is complicated, so the implementation naturally gets complicated too. On top of that, the game-theoretic approach doesn't match the mental model of RL researchers. *(Author's note. The paper lists other problems as well, but they seemed like a bit of a stretch, so I left them out.)*


> Bottom line: we need a mathematical model that's as easy to understand as the POMDP, runs as cleanly as the POSG, and can express as wide a range of games as the EFG.

### 3. PettingZoo Design Goals

- PettingZoo tries to fix all the shortcomings found above. More precisely...
  - A simple API
    - One that follows the mental model of RL researchers
    - A Pythonic interface
    - Many different kinds of games behind a single interface
  - A universal API
    - Varying numbers of agents
    - Agents can join and leave freely
    - No problem if different agents take part in each episode
    - Any information can be pulled out and used when needed, e.g., `env.observe(agent)`

### 4. Case Studies of Problems With The POSG Model in MARL

- Beyond what's mentioned above, the POSG has two more drawbacks. These are the problems that AEC, the paper's algorithm, aims to solve directly.
  1. **Blurred reward signals.** A simultaneous step combines several reward signals (e.g., by summing them), so the signal can get blurred. Take one bug as an example. In a game where pursuers catch evaders, if an evader escapes before rewards are decided, the reward signal is lost even though a pursuer had already caught it.
  2. **Races between agents.** Even when there's an order among agents, everyone moves "all at once", so a later agent can cut in before an earlier one has finished. And for all the talk of moving at the same time, the code is written line by line, so the actions end up being processed one after another anyway.

### 5. The Agent Environment Cycle Games Model (AEC)

- AEC is a new model the authors built to fix the problems with the POSG and the EFG. In a nutshell, it's a "POSG that steps sequentially". Its expressive power is actually the same as the POSG's, and only the way things are expressed is different... or at least that's one way to think about it.
- Here's the algorithm, simplified.
  - Only one agent acts at a time.
  - After an agent acts, the environment is updated. That said, it can be set up to collect actions from several agents and apply them in a single update.
  - After the environment is updated, an agent acts. The environment decides whose turn it is.
- Just like the name AEC says, you can picture it running in a cycle of "agent action - environment update - agent action - environment update - ...".
- Now let's check, one by one, whether this algorithm solves the problems raised above.
  1. **Blurred reward signals.** The environment always updates whenever an agent acts, so a separate reward can be emitted each time.
  2. **Races between agents.** Agents take turns one after another, so there's no race.
  3. **Dummy actions.** Only one agent acts at a time, so there's no need to feed in dummy actions.
  4. **Changing numbers of agents.** This is easy to implement: just stop giving turns to agents that have left and start giving turns to agents that have joined.
  5. **The complexity of the EFG.** The game is described not in game-theory terms but, like the POSG, as state transitions of "observation - action - reward", which matches the mental model of RL researchers.

### 6. API Design

- Here's the PettingZoo API. It looks almost exactly like Gym, with just two differences: `agent_iter` and `last`.

```python
from pettingzoo.butterfly import pistonball_v0

# make and init env
env = pistonball_v0.env()
env.reset()

# run training
for agent in env.agent_iter(1_000):
    env.render()
    observation, reward, done, info = env.last()
    action = policy(observation, agent)
    env.step(action)
env.close()
```
- `agent_iter`: A generator through which the environment hands out the next agent to act, one at a time. Because the environment decides whose turn it is, things stay manageable even when the order of actions changes or agents join and leave.
- `last`: Returns the observation, reward, done flag, and so on for the agent whose turn it is. In the single-agent case, `step` can return the observation and reward right away. In the multi-agent case, an agent's observation and reward aren't settled until all the other agents have acted. So `step` only takes an action, and the agent picks up the results through `last` when its turn comes around again.
- The API also leaves ways open to reach low-level information (e.g., the list of agents `agents`, per-agent rewards `rewards`, one agent's observation `observe(agent)`, and the global state `state()`). The authors wanted researchers to be able to pull out any information they might want!
- By the way, a POSG-style "parallel API" is provided as well, since it's faster in environments with a very large number of agents.

### 7. Default Environments

- The library ships with six families of environments *(Author's note. Of course, it offers more environments now than it did back then...)*: Atari (multiplayer games), Butterfly (cooperative games the authors built themselves), Classic (board games such as chess, Go, poker, and Uno), MAgent, MPE, and SISL.
- Of these, MAgent, MPE, and SISL were widely used but had been left as unmaintained research code, so the authors cleaned them up and brought them in.

### 8. Adoption

- Many learning libraries, including RLlib, Stable Baselines, and CleanRL, support PettingZoo, and it's used in RL classes around the world!

### 9. Conclusion

- **Limitation.** Agents have to be stepped one at a time, so performance suffers once there are more than roughly 10,000 agents. At that scale, though, you'd need true parallelism in a language other than Python anyway, so in that case it's better to use a library other than PettingZoo.
- For future work, the authors point to adding more environments, a service where researchers' agents can play against each other, and procedurally generated multi-agent environments.

---

## Reflections

- The right learning environment is different in every era. It seems worth thinking hard about what problems we need to solve right now and which learning environment fits them best...
- Especially now that agents' autonomy has reached a level we can't control, what is the role of the learning environment?

---

## Takeaways

- Building learning environments matters.

---

## Next reading

- None

---

#AI #agent #reinforcement_learning #multi_agent #software
