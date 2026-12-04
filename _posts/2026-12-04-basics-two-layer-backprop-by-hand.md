---
title: "기초 노트 · 2층 신경망 역전파 손계산"
date: 2026-12-04 09:00:00 +0900
categories: [AI 기초, 역전파]
tags: [backprop, chain-rule, gradient, jacobian, relu, numpy]

---

## gradient는 "살짝 흔들었을 때 얼마나 움직이는가?" 이다.

편미분은 다른 변수를 고정하고 하나만 움직였을 때의 변화율이고, gradient는 그걸 모은 벡터다. `f(x, y) = x²y + 3y`면 `∇f = [2xy, x² + 3]`이고, 점 `(1, 2)`에서는 `[4, 4]`가 된다. 이 벡터는 f가 가장 빨리 커지는 방향을 가리키니까 경사하강법은 그 반대로 간다. 학습률 0.1로 한 번 내려가면 `(1, 2)`가 `(0.6, 1.6)`이 되고, `f`는 8에서 5.376으로 줄어든다.\\
A partial derivative is the rate of change when only one variable moves and the rest stay fixed, and the gradient is the vector of all of them. For `f(x, y) = x²y + 3y`, `∇f = [2xy, x² + 3]`, which is `[4, 4]` at `(1, 2)`. This vector points in the direction where f grows fastest, so gradient descent walks the opposite way. One step with learning rate 0.1 moves `(1, 2)` to `(0.6, 1.6)` and drops `f` from 8 to 5.376.

![미분 기초 필기 (편미분, gradient, 체인룰, 야코비안)](/images/calculus-notes.jpg)

---

## 0.01을 흔들어 보니 배율이 눈에 보였다

3Blue1Brown 영상에서는 층마다 뉴런이 하나인 네트워크로 설명한다. 마지막 가중치의 gradient는 `a⁽ᴸ⁻¹⁾ · σ'(z⁽ᴸ⁾) · 2(a⁽ᴸ⁾ − y)`, 즉 배율 세 개의 곱이다. 앞 뉴런이 강하게 켜져 있을수록, 활성화 함수가 민감한 구간일수록, 정답에서 멀수록 가중치를 많이 고친다는 뜻이다.\\
The 3Blue1Brown video explains it with a network that has one neuron per layer. The gradient of the last weight is `a⁽ᴸ⁻¹⁾ · σ'(z⁽ᴸ⁾) · 2(a⁽ᴸ⁾ − y)`, a product of three rates. The weight gets a bigger update when the previous neuron fires strongly, when the activation is in a sensitive region, and when the output is far from the target.

![3Blue1Brown 역전파 필기](/images/3b1b-notes.jpg)

식만 봐서는 손에 안 잡혀서 `f = (ab + c)²`에 `a = 2, b = −3, c = 1`을 넣고 직접 흔들어 봤다. `a`를 2에서 2.01로 바꾸면 `ab`는 −6에서 −6.03으로, `ab + c`는 −5에서 −5.03으로, `f`는 25에서 약 25.30으로 변한다. 0.01을 넣었더니 `f`가 약 0.3 움직였으니 30배다. 노드마다의 배율을 다 곱한 `(−3) × 1 × (−10) = 30`과 같고, 이것이 `∂f/∂a`다.\\
The formula alone didn't click, so I plugged `a = 2, b = −3, c = 1` into `f = (ab + c)²` and nudged it by hand. Changing `a` from 2 to 2.01 moves `ab` from −6 to −6.03, `ab + c` from −5 to −5.03, and `f` from 25 to about 25.30. A nudge of 0.01 moved `f` by about 0.3, so that's ×30. It matches the product of the rates at each node, `(−3) × 1 × (−10) = 30`, and that is `∂f/∂a`.

여기서 노드별 규칙이 나온다. 덧셈은 위에서 내려온 gradient를 그대로 통과시키고, 곱셈은 상대편 입력값을 곱해서 내려보내고, ReLU는 켜져 있으면 1, 꺼져 있으면 0을 곱한다. 뒤에서부터 계산하는 이유는 효율이다. `ab + c`까지의 gradient −10을 한 번만 구해 두면 `a`, `b`, `c`가 모두 그 값을 같이 쓴다.\\
The rules for each node come out of this. Addition passes the upstream gradient through unchanged, multiplication multiplies it by the other input, and ReLU multiplies it by 1 if on and 0 if off. Going backward is about efficiency. Once the gradient −10 at `ab + c` is computed, `a`, `b` and `c` all reuse it.

---

## 2층 신경망을 끝까지 손으로 풀었다

입력 1개, ReLU 은닉 뉴런 2개, 출력 1개짜리 네트워크다. 순전파로 값을 먼저 채우고, 뒤에서부터 한 칸씩 곱해 내려왔다.\\
The network has one input, two hidden ReLU neurons, and one output. I filled in the values with a forward pass first, then multiplied my way down from the back, one step at a time.

```
x = 1, y = 3,  w1 = [1, −2], b1 = [0, 1], v = [2, 3]

순전파 / Forward
z = w1·x + b1   = [1, −1]
h = ReLU(z)     = [1, 0]
ŷ = v₁h₁ + v₂h₂ = 2
L = ½(ŷ − y)²   = 0.5

역전파 / Backward
∂L/∂ŷ  = ŷ − y            = −1
∂L/∂v  = ∂L/∂ŷ × h        = [−1, 0]
∂L/∂h  = ∂L/∂ŷ × v        = [−2, −3]
∂L/∂z  = ∂L/∂h × ReLU'(z) = [−2, 0]
∂L/∂w1 = ∂L/∂z × x        = [−2, 0]
∂L/∂b1 = ∂L/∂z × 1        = [−2, 0]
```

![2층 신경망 역전파 손계산 (빨간 글씨가 고친 부분)](/images/two-layer-hand-calc.jpg)

---

## ReLU 하나가 꺼지니 gradient 세 개가 0이 됨.

결과를 보면 `w1`, `b1`, `v`의 두 번째 칸이 전부 0이다. 셋 다 두 번째 은닉 뉴런에 붙은 가중치고, 원인은 `z₂ = −1`이라 ReLU가 꺼진 것 하나다. 그런데 막히는 경로는 달랐다. `w1₂`와 `b1₂`는 위에서 −3이라는 가장 큰 gradient가 내려왔는데도 `ReLU'(z₂) = 0`을 곱하는 순간 0이 됐다. 반면 `v₂`는 ReLU의 미분과 상관없이, 순전파에서 나온 `h₂ = 0`이 곱해져서 0이 됐다.\\
In the result, the second entries of `w1`, `b1` and `v` are all zero. All three belong to the second hidden neuron, and there is a single cause: `z₂ = −1`, so its ReLU is off. But the gradient gets blocked along different routes. For `w1₂` and `b1₂`, the largest gradient, −3, came down from above, but multiplying by `ReLU'(z₂) = 0` wiped it out. `v₂` has nothing to do with the ReLU derivative; it became zero because it's multiplied by `h₂ = 0` from the forward pass.

샘플 하나에서 잠깐 꺼진 건 문제가 아니다. 하지만 모든 입력에서 `z₂`가 음수면 이 뉴런의 가중치는 더 이상 업데이트되지 않는다. 이게 **Dying ReLU**이다.\\
Being off for one sample is fine. But if `z₂` is negative for every input, this neuron's weights stop updating. That is **Dying ReLU**.
