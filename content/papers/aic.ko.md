---
title: "AIC: Akaike Information Criterion"
date: 2026-12-05
type: paper
publish: false
description: ""
---
## 서지 정보

- 제목: Information Theory and an Extension of the Maximum Likelihood Principle
- 저자: Hirotugu Akaike
- 기관: Institute of Statistical Mathematics, Japan
- 발표 / 출판: Proceedings of the Second International Symposium on Information Theory
- 출판 연도: 1973
- 링크 / 코드·데이터:
    - 원문(1998년 재발행본): https://gwern.net/doc/statistics/decision/1998-akaike.pdf

---

## 세 줄 요약

- ...

---

## 요약

이해를 돕기 위해 저자의 다른 논문들도 일부 참고하고 증명도 (나름) 더 친절하게 풀어 정리했습니다.

### 1. Introduction

- 모형 선택에서의 영가설 기법에 대한 비판
	- 통계 모형의 적용 대상은 관측치이다. 그런데 모든 관측에는 잡음이 섞이기 마련이라 관측치를 그대로 복제해내는 '완벽한' 통계 모형을 만드는 것은 의미가 없다. (노이즈까지 복제해 버리는 모델은 소용이 없으니까...) 그래서 우리는 언제나 '적절한 근사' 모형을 발견하려고 한다.
	- 그렇다면 여러 모형 중에 '가장 적절한 근사' 모형은 무엇인가? 이러한 '모형 선택'의 문제에서는 영가설 기각 방식이 논리적으로 맞지 않는다. 왜냐하면 영가설 검정은 모형이 (더 정확히는 모형의 영가설이) 참이라고 가정하고 시작하는데, 세상에 참인 모형이 존재하는지를 알 수 없기 때문이다.
- 대안으로서 가능도법 제안
	- 그래서 가설 검정이 아닌 최대 가능도의 관점에서 이 문제를 풀어보자.
	- 파라미터 추정에서 최대 가능도는 널리 사용되고 있다. 간단하게 생각하면 이 가능도의 합이 가장 높은 모형을 좋은 모형으로 선택하면 될 것이다.
	- 그러나, 안타깝게도 이걸 직접 계산하는 것은 불가능하다. 우리는 데이터의 참 분포를 모르기 때문이다. 이 말이 무엇인가 조금 더 정식화해서 살펴보면...

#### 가정
- 크기가 $N$인 데이터 $x_1, ..., x_N$이 주어져 있다.
- 그리고 이 데이터를 생성하는 참 파라미터 $\theta_0$가 존재한다고 가정하자. (존재한다고만 가정하고 참값은 모르는 상태)
- 그러면 데이터의 참 분포는 $f(x \mid \theta_0)$라고 적을 수 있다.
- 다시 말해, $x_1, ..., x_N$은 이 참 분포에서 $i.i.d$로 샘플링된 것이다.
#### 모형화
- 이제 데이터에 모형을 적합시켰다고 해 보자. 그렇게 해서 얻은 파라미터 추정치를 $\hat{\theta}$라고 하자.
- 이제 우리는 데이터의 추정 분포를 $f(x \mid \hat{\theta})$라고 적을 수 있다.
#### 평가 지표 정의
- 이제 우리가 추정한 분포가 얼마나 좋은지, 즉 참 분포와 얼마나 유사한지 평가하는 단계이다.
- 먼저 참 분포에서 기존 데이터와 독립적인 관측치 $X$를 얻는다고 생각하자.
- 다음으로 추정 분포가 이 새로운 관측을 만들어낼 확률을 계산한다 -> $f(X \mid \hat{\theta})$
	- 이 값이 높으면 파라미터 추정이 잘 되었다고 보고 싶은 것이다. 왜냐하면 추정 분포가 새로운 데이터를 잘 설명하고 있으니까!
- 이제 (모두가 맨날 하는 것처럼) 로그를 씌워서 로그 확률을 만들어 보자. -> $\log f(X \mid \hat{\theta})$
- 이 로그 확률은 두 가지 변수에 영향을 받는다.
	- 새 관측 $X$가 어떻게 뽑히는지
	- 기존 관측 $x_1, ..., x_N$이 어떻게 뽑혀서 결과적으로 $\hat{\theta}$이 어떻게 나왔는지
- 따라서 로그 확률에 이 두 변수에 대한 기댓값을 취해야 한다. $$E_{X,\,\hat{\theta}}\big[\log f(X \mid \hat{\theta})\big]$$
- 이것이 바로 우리가 알고자 하는 것이다. 뭔가 마개조가 일어난 것 같지만, 기존 데이터로 적합시킨 모형이 새로운 관측에 얼마나 잘 먹히는가...를 표현하고 있다는 걸 기억하면 된다.
#### 평가 지표 풀이
- 이제 위에서 구한 기댓값을 살짝 풀어서 써 보자.
- 기댓값이 $X, \hat{\theta}$ 두 개에 관한 것이니 이 두 개에 관해 풀면 된다.
- 먼저 $X$에 대해 평균을 낸다.$$  
\begin{aligned}  
& E_{X}\big[\log f(X \mid \hat{\theta})\big] \\[4pt]  
&= \int f(x)\, \log f(x \mid \hat{\theta})\, dx && \text{(기댓값 공식. } f(x)\text{는 } X\text{의 밀도)} \\[4pt]  
&= \int f(x \mid \theta_0)\, \log f(x \mid \hat{\theta})\, dx && \text{(} X\text{는 참 분포에서 나오므로 } f(x) = f(x \mid \theta_0)\text{)}  
\end{aligned}  
$$
- 다음으로 위 결과에다가 $\hat{\theta}$에 대해 기댓값을 씌우면 $$E_{\hat{\theta}}\left[\int f(x \mid \theta_0)\, \log f(x \mid \hat{\theta})\, dx\right]$$
- 결론적으로, 아래 값을 모형의 적합도 점수라고 보고 이 점수가 큰 모형이 좋은 모형이라고 생각하자는 것이다. 물론 직접 계산은 안 되지만...
$$E_{X,\,\hat{\theta}}\big[\log f(X \mid \hat{\theta})\big] = E_{\hat{\theta}}\Big[\,E_{X}\big[\log f(X \mid \hat{\theta})\big]\Big] = E_{\hat{\theta}}\left[\int f(x \mid \theta_0)\, \log f(x \mid \hat{\theta})\, dx\right]$$

#### 참 분포와의 비교
- 이때 위 점수를 기준으로 참 분포와 추정 분포의 적합도를 비교해 볼 수 있다. 다음 식을 보면... $$E_{X,\,\hat{\theta}}\left[\log \frac{f(X \mid \hat{\theta})}{f(X \mid \theta_0)}\right] = E_{\hat{\theta}}\left[\int f(x \mid \theta_0)\, \log \frac{f(x \mid \hat{\theta})}{f(x \mid \theta_0)}\, dx\right]$$
- 이렇게 풀어놓고 보면 우변은 $f(x \mid \hat{\theta})$와 $f(x \mid \theta_0)$ 사이의 쿨백-라이블러 정보량의 평균이 된다. 다시 말해, 추정 분포가 참 분포와 동떨어져 있는 정도를 수량화한 것이 된다.
- 통계적 추정 기법은 좋은 통계적 결정 기준을 잡는 것에서 출발해야 한다. 이 논문의 남은 장에서는 KL 정보량이 좋은 결정 기준임을 보인다. 더 자세하게는, 위 식이 수학적으로 매우 자연스러울 뿐 아니라 여러 상황에서 (e.g., 요인 분석, 분반 분석, 시계열 분석) 실용적으로 사용될 수 있음을 보인다.

### 2. Information and Discrimination

> 2장의 목표는 이러한 문제를 풀 때 로그를 취해 KL 정보량을 구하는 방식이 자연스럽다는 점을 보이는 것이다.

- Blackwell(1953)에 따르면 두 확률 밀도 분포의 판별을 하고자 할 때 두 분포의 가능도비는 충분 통계량이다. 수식으로 쓰면, $f_0(x), f_1(x)$을 비교하기 위해서는 둘의 가능도비인 $T(x) = f_1(x)/f_0(x)$만을 따져보면 충분하다는 것이다.*(작성자 주. 이 논증의 증명은 여기에서 다루지 않는다. 궁금하신 분들은 Blackwell(1953)을 읽어 보시라...!)*
- 이 연구에서도 여러 모형 중 제일 좋은 것을 고르는 판별이 관심사이기 때문에 가능도비를 사용하면 좋을 것이다.
- 단, 가능도비를 그대로 사용하는 것은 아니고, 가능도비에 어떤 조작을 가해서 정보량으로 변환하는 과정이 필요하다. 이때 어떤 조작을 가할 것인지 안 정해져 있기 때문에 임의의 함수 $\Phi$를 이용하여 정보량을 다음의 꼴로 적어보자. -> $\Phi(T(x))$
- 2장에서 최종적으로 이야기하고 싶은 것은 $\Phi$에는 $\log$가 제일 잘 어울린다는 것이다.
- 조금 더 정식화하면...

#### 가정
- 아래와 같은 식이 있다고 하자. 이 식은 관측이 $x$로 정해졌을 때 두 확률 밀도 분포의 비의 평균을 의미하는 것이다. 다시 말해, 두 분포 사이의 정보량을 나타내고 있다. $$I(f_1, f_0; \Phi) = \int \Phi\!\left(\frac{f_1(x)}{f_0(x)}\right) f_0(x)\, dx$$
- 조금 더 풀어서 이야기하면 이렇다. 관측 하나인 $x$가 주는 정보량이 $\Phi(f_1(x)/f_0(x))$이고, 이것을 $x$가 실제로 나오는 빈도 $f_0(x)$로 가중 평균한 것이 $I$이다. *(작성자 주. 이러한 형태를 f-발산이라고 부르기도 한다. KL 정보량을 포함하여 여러 개념들이 이 기본 꼴에서 $\Phi$만 재정의하는 방식으로 표현될 수 있다.)*
- 낯설어 보이지만 의미는 introduction에서 보았던 것과 같다. 이 식의 $\Phi$에 $\log$를 넣으면 introduction의 식이 된다. 그런데 지금은 '왜 하필 로그인가'...라는 질문에 답하는 중이니까 로그 대신에 임의의 함수라고 설정해 놓은 것 뿐.
#### 우리가 궁금한 상황을 명확히 정리하기
- 그런데 우리는 저 식을 그대로 사용하지 않고 우리의 관심사에 맞게 약간 수정할 것이다.
- 일단 우리는 아무 두 분포가 아니라 형태는 같은데 파라미터값만 다른 (i.e., 같은 모형족에 속하는) 두 모형을 비교하고 싶은 것이므로 다음과 같이 파라미터화한다. $$f(x) = f(x \mid \theta)$$
- 또, 우리는 아무 두 모형이 아니라 추정 모형과 참 모형을 비교하고 싶은 것이므로 다음과 같이 놓는다.
	- $f_{\theta_0} = f_{\theta_0}(x) = f(x \mid \theta_0)$: 참 모형. $\theta_0$는 참 파라미터이므로 정해진 값.
	- $f_\theta = f_\theta(x) = f(x \mid \theta)$: 추정 모형. $\theta$은 데이터에 따라 달라지는 변수로 취급.
- 그럼 처음 정의한 위의 일반적인 식을 아래와 같이 우리의 상황에 맞게 다시 적을 수 있다. $$I(\theta) = \int \Phi\left(\frac{f_\theta}{f_{\theta_0}}\right) f_{\theta_0} \, dx$$
	- 이렇게 정의하면 이 식에서 변수는 $\theta$ 하나밖에 없다. $x$는 적분하면 사라지므로 $\theta$만 신경 쓰면 되는 상황을 만든 것. 따라서 아래에서 별말 없이 미분하면 $\theta$에 대한 미분이라고 생각하면 됨.
- 이때 우리가 관심 있는 지점은 $\theta = \theta_0$인 지점이다. 왜냐하면 데이터가 충분히 많으면 추정 파라미터가 참 파라미터에 근접하기 때문이다. 다시 말해, 데이터가 충분해서 추정이 어느 정도 잘된 상황을 가정하자는 얘기. 데이터 부족으로 추정이 망해버린 (🥲) 상황이 아니다!
#### 식 전개하기
- 이제 관심 있는 $\theta = \theta_0$ 상황에서 $I$의 모양을 확인해 보자. 이를 위해 $I$를 $\theta_0$ 근처에서 2차 테일러 전개한다. $$I(\theta) \approx I(\theta_0) + I'(\theta_0)(\theta - \theta_0) + \frac{1}{2} I''(\theta_0)(\theta - \theta_0)^2$$
- 이제 위의 식의 0, 1, 2차항을 각각 풀어보자!
	- 먼저 $I$를 한 번, 두 번 미분해 놓는다.
	$$  
	\begin{aligned}  
	I' &= \int \left[\Phi\!\left(\tfrac{f_\theta}{f_{\theta_0}}\right)\right]' f_{\theta_0}\, dx && \text{(미분을 적분 안으로)} \\[4pt]  
	&= \int \Phi'\!\left(\tfrac{f_\theta}{f_{\theta_0}}\right) \frac{f_\theta'}{f_{\theta_0}}\, f_{\theta_0}\, dx && \text{(연쇄법칙)} \\[4pt]  
	&= \int \Phi'\!\left(\tfrac{f_\theta}{f_{\theta_0}}\right) f_\theta'\, dx && \text{(약분)} \\[8pt]  
	I'' &= \int \left[\Phi'\!\left(\tfrac{f_\theta}{f_{\theta_0}}\right) f_\theta'\right]' dx && \text{(미분을 적분 안으로)} \\[4pt]  
	&= \int \left(\left[\Phi'\!\left(\tfrac{f_\theta}{f_{\theta_0}}\right)\right]' f_\theta' + \Phi'\!\left(\tfrac{f_\theta}{f_{\theta_0}}\right) f_\theta''\right) dx && \text{(곱의 미분)} \\[4pt]  
	&= \int \left(\Phi''\!\left(\tfrac{f_\theta}{f_{\theta_0}}\right) \frac{f_\theta'}{f_{\theta_0}}\, f_\theta' + \Phi'\!\left(\tfrac{f_\theta}{f_{\theta_0}}\right) f_\theta''\right) dx && \text{(연쇄법칙)}  
	\end{aligned}  
	$$
	- 이제 $\theta$에 $\theta_0$를 대입해서 0, 1, 2차항을 풀기
		- 0차항: $$  
			\begin{aligned}  
			I(\theta_0) &= \int \Phi(1)\, f_{\theta_0}\, dx && \text{(} \theta = \theta_0 \text{ 대입)} \\[4pt]  
			&= \Phi(1) \int f_{\theta_0}\, dx \\[4pt]  
			&= \Phi(1) && \text{(확률 밀도의 적분은 1)}  
			\end{aligned}  
			$$
		- 1차항: $$  
			\begin{aligned}  
			I'(\theta_0) &= \int \Phi'(1)\, f_{\theta_0}'\, dx && \text{(} \theta = \theta_0 \text{ 대입)} \\[4pt]  
			&= \Phi'(1) \int f_{\theta_0}'\, dx \\[4pt]  
			&= \Phi'(1) \times 0 && \text{(확률 밀도의 적분은 1이라는 상수이므로 미분하면 0)} \\[4pt]  
			&= 0 &&  
			\end{aligned}  
			$$
		- 2차항: $$  
			\begin{aligned}  
			I''(\theta_0) &= \int \left(\Phi''(1)\, \frac{f_{\theta_0}'^{\,2}}{f_{\theta_0}} + \Phi'(1)\, f_{\theta_0}''\right) dx && \text{(} \theta = \theta_0 \text{ 대입)} \\[4pt]  
			&= \Phi''(1) \int \frac{f_{\theta_0}'^{\,2}}{f_{\theta_0}}\, dx + \Phi'(1) \int f_{\theta_0}''\, dx \\[4pt]  
			&= \Phi''(1) \int \frac{f_{\theta_0}'^{\,2}}{f_{\theta_0}}\, dx && \\[4pt]  
			&= \Phi''(1) \int \left(\frac{f_{\theta_0}'}{f_{\theta_0}}\right)^{\!2} f_{\theta_0}\, dx \\[4pt]  
			&= \Phi''(1) \times (\text{Fisher 정보}) && \text{(Fisher 정보의 정의)}  
			\end{aligned}  
			$$

#### 식의 의미와 $\Phi = \log$임을 제안
- 결론적으로 $I(\theta)$라는, 추정 분포가 참 분포에서 얼마나 먼가 수량화한 식은 아래처럼 정리되는데, 갑자기 Fisher 정보 *(작성자 주. 파라미터를 조금 바꿨을 때 분포가 얼마나 민감하게 달라지는지를 나타낸다. 즉, 파라미터가 얼만큼의 정보를 갖고 있는가...로도 해석할 수 있다.)* 가 튀어나왔다!
$$I(\theta) \approx \Phi(1) + \tfrac{1}{2}\, \Phi''(1) \times (\text{Fisher 정보}) \times (\theta - \theta_0)^2$$
- 위 식을 뜯어보면 $\Phi(1), \Phi''(1)$, 이런 것들은 상수이다. 그러니까 $\Phi$를 단조 연산으로만 잡으면 값만 달라질 뿐 전체 $I$의 대소 관계가 바뀌지는 않는다. 그래서 요상한 연산만 택하지 않으면 좋은 모델과 안 좋은 모델의 순위가 바뀌지는 않을 것 같지만...
- 그러나 이때 Fisher 정보는 $\Phi$와 무관하게 계산되는 상수이다. 그러니까 Fisher 정보가 이 전체 식의 scaler 혹은 조절 상수 역할을 하게 되는 셈이다. 그래서 Fisher 정보가 지나치게 크면 $\Phi$가 정한 대소 관계를 모호하게 만들어버릴 수 있다.
- 따라서 $\Phi$는, 물론 아무렇게나 정할 수 있음에도, 웬만하면 Fisher 정보와 스케일이 잘 맞는 연산으로 고르면 더 좋을 것이다.
- Fisher 정보가 로그 가능도의 이차 미분임에 비추어 봤을 때, 스케일을 맞추기 위해서는 $\Phi = \log$로 설정해서 $I$의 모든 항이 로그 가능도를 다루게 하면 좋을 것이다. 이것이 AIC에서 로그를 사용하는 동기이다.

### 3. Information and the Maximum Likelihood Principle

> 3장에서는 최대 가능도 기반 파라미터 추정을 정보 이론의 관점에서 풀어본다. 더 정확히는, 최대 가능도법이 참 분포와의 KL 정보량을 줄이는 것을 목적 함수로 가짐을 보여서, 모델 적합도를 KL 정보량 기반으로 제안하는 것이 적절함을 보인다.

- 일단, 새로운 notaion을 하나 정의 -> $f_{\hat{\theta}} = f(x \mid \hat{\theta})$
- 이제 최대 가능도법의 손실을 이렇게 정의해 보자. 2절에서 $\Phi = \log$를 택했으므로, 추정치 $\hat{\theta}$에 대한 손실 $W$는...
$$W(\theta_0, \hat{\theta}) = -2 \int f_{\theta_0} \log \frac{f_{\hat{\theta}}}{f_{\theta_0}}\, dx$$
- 사실 $W$는 KL 정보량의 2배인데, *(작성자 주. 2를 곱한 것은 계산의 편의를 위해서이다. 2를 곱함으로써 2차 테일러 전개의 1/2이 많은 곳에서 사라진다.)* 이렇게 간단하게만 정의해도 최대 가능도가 무엇인지, 그리고 어떻게 모델을 적합시키는지 살펴볼 수 있다.
- 예를 들어, $N$개의 관측치 $x_1, ..., x_N$에 대하여 $W$의 추정치는 아래와 같다.
$$-2 \times \frac{1}{N} \sum_{i=1}^{N} \log \frac{f(x_i \mid \hat{\theta})}{f(x_i \mid \theta_0)}$$

- 그리고 이 추정치를 최소화하는 것이 최대 가능도법이다. 위 식의 분모 $f(x_i \mid \theta_0)$는 추정된 파라미터와 무관하기 때문에 분모의 가능도 $f(x_i \mid \hat{\theta})$를 열심히 올리는 것이 모델 적합의 목적이 된다.
- 그런데 그러면 $f(x_i \mid \hat{\theta})$만을 다 더한 것을 목적 함수라고 잡지, 왜 $W$와 같이 복잡한 형태로 쓰는 것일까?
- 왜냐하면 이것이 더 자연스러운 형태이기 때문이다.
- 일례로, $W$를 아래와 같이 풀면 2장에서 보았던 $I$가 나온다. $\Phi = \log$라고 가정하면 $\Phi(1) = 0$, $\Phi''(1) = -1$이므로 다음의 식이 성립한다.
$$W(\theta_0, \hat{\theta}) = -2\, I(\hat{\theta}) \approx (\text{Fisher 정보}) \times (\hat{\theta} - \theta_0)^2$$

### 4. Extension of Maximum Likelihood Principle

> 4장에서는 지금까지의 논의를 종합하여 $AIC = -2\log L + 2k$가 모델 선택에 유용한 수치임을 제안한다.

- 






---

## 읽고 든 생각

- 여기를 적기 전에 왜 다른 모형족의 모형들을 AIC로 비교할 수 있는가에 대해서가 이 논문에 없으니 다른 논문을 찾아서라도 정리하시오.

---

## 배운 점

- ...

---

## 다음 읽을 것

- ...

---

#template

<!-- 발행 전 체크리스트
  - 파일 이름: content/papers/<slug>.ko.md — 영문 소문자·하이픈
  - type: paper (폴더와 일치), title·description 채우기
  - 마지막 줄에 인라인 #태그 (스네이크케이스, 예: #world_model #LLM)
  - .en.md 번역 쌍 작성
  - publish: true로 바꾸면 발행 (기본 false — dev에서만 보임)
-->
