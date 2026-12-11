---
title: PettingZoo
date: 2026-12-11
type: paper
publish: true
description: 에이전트가 한 번에 하나씩 차례로 행동하는 AEC 모델을 바탕으로, 멀티에이전트 강화학습 환경에 Gym 같은 표준 API를 제공하는 PettingZoo.
---
## 서지 정보

- 제목: PettingZoo: A Standard API for Multi-Agent Reinforcement Learning
- 저자: J. K. Terry, Benjamin Black, Nathaniel Grammel, Mario Jayakumar, Ananth Hari, Ryan Sullivan, Luis Santos, Rodrigo Perez, Caroline Horsch, Clemens Dieffendahl, Niall L. Williams, Yashas Lokesh, Praveen Ravi
- 기관: Swarm Labs; Department of Computer Science, University of Maryland, College Park; Department of Electrical and Computer Engineering, University of Maryland, College Park; Department of Mechanical Engineering, University of Maryland, College Park; Maryland Robotics Center, University of Maryland, College Park; Faculty of Electrical Engineering and Computer Science, Technical University of Berlin
- 발표 / 출판: NeurIPS
- 출판 연도: 2021
- 링크 / 코드·데이터:
	- 원문: https://proceedings.neurips.cc/paper_files/paper/2021/file/803f7c4c3ff61b71be53a0c803bfb57f-Paper.pdf
	- 코드 저장소: https://github.com/Farama-Foundation/PettingZoo

---

## 세 줄 요약

![그림 1](../../assets/petting-zoo/figure-1.png)

- 싱글 에이전트 상황에서는 POMDP 방식을 본뜬 Gym이라는 표준 API가 있는 반면에 멀티에이전트 상황에서는 표준이 없었다.
- 왜냐하면 멀티에이전트 상황에서는 POMDP처럼 표준으로 여겨지는 상태 전이 모델이 없기 때문이다.
- 이 논문은 멀티에이전트의 수학적 표현인 AEC를 표준으로 제안하고, 실제 사용 가능한 라이브러리인 PettingZoo를 소개한다.

---

## 요약

### 1. Introduction
#### 제안하는 것
- MARL(Multi-Agent Reinforcement Learning)에 대한 관심이 높아지고 있다.
- 그러나 표준 API가 없다 보니 MARL 학습 라이브러리는 많지 않다.
- 이에 PettingZoo라는 MARL 전용 환경 라이브러리를 제안한다. 파이썬으로 되어 있고 다양한 이종의 환경에 사용 가능한 표준 API를 제공한다.
#### PettingZoo가 필요한 이유
- PettingZoo 이전의 MARL API들은 바탕이 되는 두 가지 수학 모델을 가지고 있었다.
	- POSGs: Partially Observable Stochastic Games
	- EFGs: Extensive Form Games
- 그런데 저자들은 PettingZoo를 개발하며 위 두 가지 모델이 모든 강화학습 과제를 깔끔하게 다루기에 불충분하다는 사실을 발견했다.
- 그래서 그들은 새로운 수학 모델인 AEC(Agent Environment Cycle)을 정립하고 이를 토대로 PettingZoo API를 설계한다.

### 2. Background and Related Works

- 본격적으로 멀티에이전트를 다루기에 앞서 싱글 에이전트 학습 환경의 표준적인 형태를 보자. 훌륭한 예시는 OpenAI의 Gym이다. Gym은 POMDP에 근거하여 강화학습 인터페이스를 설계했다. POMDP는 많은 강화학습 문제를 표현할 수 있고 동시에 강화학습 연구자들이 익숙한 형태이기에 표준 라이브러리로 사용될 수 있었다.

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
- 그러나 MARL에는 이런 표준 라이브러리가 없는 상황이다.

#### 2-1. Partially Observable Stochastic Games (POSG)
- 그렇다고 해서 MARL에 아무런 모델이 없는 것은 아니다. 가장 유명한 것은 POSG이다. POSG는 위에서 설명한 Gym과 유사하다.
- 간단한 알고리즘
	- Gym과 다른 점은 한 가지이다. 다수의 에이전트가 있고 그것들이 다 함께 동시에 관측하고, 동시에 스텝을 밟고, 동시에 보상을 받는다. 누가 앞서가거나 뒤쳐지지 않고 모두가 보조를 맞추는 것이다.
- 이 방식의 장단점은...
	- 장점: 싱글 에이전트의 학습 방식을 그대로 가져올 수 있다.
	- 단점: 턴제 게임에서는 자기 차례가 아닌 에이전트들에게 전부 더미 행동을 넣어주어야 한다. 또한, 에이전트의 수가 중간에 달라지는 경우를 표현하기 어렵다. *(작성자 주. 사실 매 루프의 끝에 에이전트들의 현황을 한 번 정리하고 넘어가면 해결되는 문제이긴 하다. 동적인 에이전트 관리가 어렵다는 것을 지적하고자 했다면 병렬/비동기 처리가 어렵다고 하는 게 나았을 듯.)*

#### 2-2. Extensive Form Games (EFG)
- 턴제 MARL에 사용하기 좋은 수학 모델은 게임 이론에서 온 EFG이다. EFG에서는 환경이 보다 중요한 역할을 맡는다.
- 간단한 알고리즘
	- 환경의 차례: 이전의 기록을 보고 이번에 어떤 에이전트의 턴이고, 어떤 정보를 주어야 하고, 어떤 행동이 가능한지 규칙에 따라 결정해서 루프에게 넘겨준다.
	- 루프의 차례: 받은 정보들을 에이전트에게 전달하는 식으로 에이전트를 호출한다.
	- 에이전트의 차례: 받은 정보를 토대로 가능한 행동 중에 하나를 정해 루프에 제출한다.
	- 다시 루프의 차례: 받은 행동을 환경에 전달한다.
	- 다시 환경의 차례: 받은 행동을 기록에 이어붙인다.
	- 이후에 다시 처음으로 돌아가 반복
- 이 방식의 장단점은...
	- 장점: 이렇게 하면 POSG의 단점을 해결할 수 있다. 매 턴 하나의 에이전트만 행동하기 때문에 더미 행동도 필요 없고 에이전트가 중간에 등장/퇴장해도 문제 없다.
	- 단점: 그래서 다 좋은데 알고리즘 자체의 상태 관리가 복잡하다 보니 자연스레 구현 코드가 복잡해진다. 그리고 게임이론 방식은 강화학습 연구자들의 멘탈 모델에도 부합하지 않는다. *(작성자 주. 나머지 문제들은 좀 무리한 지적인 것 같아서 옮기지 않았다.)*


> 결론적으로 POMDP처럼 이해하기 쉽고, POSG처럼 깔끔하게 동작하면서도, EFG처럼 다양한 표현이 가능한 수학적 모델이 필요하다.

### 3. PettingZoo Design Goals

- PettingZoo는 위에서 발견한 아쉬운 지점들은 전부 해결하려고 시도한다. 더 정확하게는...
	- 간단한 API
		- 강화학습 연구자들의 멘탈 모델대로
		- Pythonic한 인터페이스
		- 다양한 이종의 게임들을 단일 인터페이스로 제공
	- 범용성
		- 에이전트의 수가 다양
		- 에이전트의 등장/퇴장이 자유로움
		- 에피소드마다 참여하는 에이전트가 달라져도 문제 없도록
		- 필요할 때 아무 정보나 가져와서 사용할 수 있도록 e.g., `env.observe(agent)`

### 4. Case Studies of Problems With The POSG Model in MARL

- POSG는 위에 말한 것 말고도 두 가지 단점을 더 가지고 있다. 그리고 이것이 이 논문의 알고리즘인 AEC가 직접적으로 해결하고자 하는 문제들이다.
	1. 뭉개진 보상 신호 문제: 동시 스텝이 여러 가지 보상 신호를 종합하기 때문에 (e.g., 합산) 보상 신호가 뭉개져 버릴 수 있다. 하나의 버그를 예시로 들면, 추적자가 도망자를 잡는 게임에서 추적자가 이미 도망자를 잡았음에도 불구하고 보상 판정 시점 전에 도망자가 탈출해 버리면 보상 신호가 소실된다.
	2. 에이전트 간 경쟁 문제: 에이전트 사이의 순서가 있는 경우에도 '다 같이 동시에' 움직이다 보니 선행 에이전트가 끝나지도 않았는데 후행 에이전트가 치고 들어오는 경우 발생. 거기에다가 다 같이 동시에 움직인다고 해 놓고 막상 실제 처리는 코드를 line by line으로 적어서 순차적으로 처리하게 됨.

### 5. The Agent Environment Cycle Games Model (AEC)

- AEC는 POSG와 EFG의 문제들을 해결하려고 저자들이 새로 만든 모델이다. AEC는 한마디로 '순차적으로 스텝을 밟는 POSG'라고 보면 되는데, 사실 표현력은 POSG랑 똑같고 표현 방식이 다르다... 고 생각하면 된다.
- 알고리즘을 간소화하면 이렇다.
	- 한 번에 하나의 에이전트만 행동한다.
	- 에이전트의 행동 다음에는 환경을 업데이트한다. 단, 여러 에이전트의 행동을 모았다가 한꺼번에 업데이트하도록 설정 가능.
	- 환경 업데이트 다음에는 에이전트가 행동한다. 누구 차례인지는 환경이 결정.
- AEC라는 이름 그대로 '에이전트 행동 - 환경 갱신 - 에이전트 행동 - 환경 갱신 - ...' 식으로 사이클을 돈다고 보면 된다.
- 이제 이 알고리즘이 위에서 지적한 문제들을 해결하는지 하나씩 따져 보자.
	1. 뭉개진 보상 신호 문제: 에이전트가 행동할 때마다 무조건 환경이 갱신되므로 그때마다 보상이 따로 나오도록 할 수 있다.
	2. 에이전트 간 경쟁 문제: 에이전트가 순차적으로 도니까 경쟁이 없음.
	3. 더미 행동 문제: 한 번에 하나의 에이전트만 행동하므로 더미 행동 넣어줄 필요 없음.
	4. 에이전트 수가 달라지는 문제: 퇴장한 에이전트에게는 차례를 부여하지 않고 새로 등장한 에이전트는 차례를 부여하는 식으로 간단하게 구현 가능.
	5. EFG의 복잡함: 게임이론이 아니라 POSG처럼 '관측 - 행동 - 보상'의 상태 전이로 기술하므로 강화학습 연구자의 멘탈 모델과 합치.

### 6. API Design

- PettingZoo의 API는 아래와 같다. Gym과 거의 똑같이 생겼고, 다른 점은 `agent_iter`와 `last` 두 가지.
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
- `agent_iter`: 다음에 행동할 에이전트를 환경이 하나씩 내어 주는 제너레이터이다. 누구 차례인지를 환경이 정해 주기 때문에, 행동의 순서가 바뀌거나 에이전트가 등장/퇴장해도 관리 가능.
- `last`: 이번 차례인 에이전트의 관측, 보상, 종료 여부 등을 돌려준다. 싱글 에이전트에서는 `step`이 곧바로 관측과 보상을 돌려줄 수 있지만, 멀티에이전트에서는 다른 에이전트들이 모두 행동한 뒤에야 내 관측과 보상이 확정된다. 그래서 `step`은 행동만 받고, 결과는 자기 차례가 돌아왔을 때 `last`로 받는다.
- 그 밖에 저수준 정보에 접근하는 수단도 열어 두었다 (e.g., 에이전트 목록 `agents`, 에이전트별 보상 `rewards`, 특정 에이전트의 관측 `observe(agent)`, 전역 상태 `state()`). 연구자가 원할 법한 정보는 전부 꺼내 쓸 수 있도록 하고 싶어서!
- 참고로 POSG 방식의 'parallel API'도 함께 제공한다. 에이전트가 아주 많은 환경에서는 이쪽이 더 빠르기 때문.

### 7. Default Environments

- 제공되는 환경은 총 6종류이다 *(작성자 주. 물론 지금은 이때보다 많은 환경이 제공되는 중...)* : Atari(멀티플레이어 게임), Butterfly(저자들이 직접 만든 협력 게임), Classic(체스, 바둑, 포커, 우노 같은 보드 게임), MAgent, MPE, SISL.
- 이 중 MAgent, MPE, SISL은 널리 쓰이면서도 관리되지 않는 연구용 코드로 남아 있던 것을 저자들이 정리해서 넣었다.

### 8. Adoption

- RLlib, Stable Baselines, CleanRL 등 여러 학습 라이브러리가 PettingZoo를 지원하고, 세계 곳곳의 강화학습 수업에서도 쓰이고 있다!

### 9. Conclusion

- 한계점: 에이전트를 하나씩 스텝해야 하므로 에이전트가 대략 1만 개를 넘으면 성능 문제가 생긴다. 다만 그런 규모는 어차피 파이썬이 아닌 언어로 진짜 병렬 처리를 해야 하므로 그런 경우에는 PettingZoo가 아닌 다른 라이브러리를 사용하는 걸 추천.
- 앞으로의 과제로는 환경을 더 추가하는 것, 연구자들의 에이전트가 서로 겨뤄 볼 수 있는 서비스, 절차적으로 생성되는 멀티에이전트 환경을 꼽는다.

---

## 읽고 든 생각

- 시기마다 적절한 학습 환경은 다르다. 지금 현재 풀어야 할 문제는 무엇이고 가장 적합한 학습 환경은 무엇인가 고민이 필요해 보인다...
- 특히 에이전트의 자율성이 통제 불가능한 수준인 지금, 학습 환경의 역할은 무엇인가?

---

## 배운 점

- 학습 환경 구축은 중요하다.

---

## 다음 읽을 것

- None

---

#AI #agent #reinforcement_learning #multi_agent #software
