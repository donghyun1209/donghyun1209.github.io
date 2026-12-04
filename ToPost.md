---
title: "기초 노트 · 2층 신경망 역전파 손계산"
date: 2026-12-04 18:00:00 +0100
categories: [AI 기초, 역전파]
tags: [backprop, chain-rule, gradient, jacobian, relu]
---

역전파를 영상으로 볼 때는 다 이해한 것 같았는데, 막상 손으로 2층 신경망 gradient를 구하려니 어디서부터 곱해야 할지 감이 안 왔다. 그래서 이번 기초 노트는 미분 기초부터 다시 짚고, 2층 신경망을 끝까지 손으로 풀어 본 기록이다.

Backprop felt clear while watching the videos, but when I tried to compute the gradients of a 2-layer network by hand, I had no idea where to start multiplying. So this note goes back to the calculus basics and then works through a 2-layer network by hand, all the way to the end.

> 자료: 3Blue1Brown *Backpropagation*, *Backpropagation calculus*, *Visualizing the chain rule* / CS231n 노트 Backprop
{: .prompt-info }

## gradient는 "살짝 흔들었을 때 몇 배로 움직이나"

편미분은 다른 변수를 고정하고 한 변수만 움직였을 때의 변화율이고, gradient는 그걸 모은 벡터다. `f(x, y) = x²y + 3y`면 `∇f = [2xy, x² + 3]`, 점 `(1, 2)`에서는 `[4, 4]`가 된다.

A partial derivative is the rate of change when only one variable moves and the rest stay fixed, and the gradient is the vector of all of them. For `f(x, y) = x²y + 3y`, `∇f = [2xy, x² + 3]`, which is `[4, 4]` at `(1, 2)`.

gradient가 중요한 이유는 방향 때문이다. 단위벡터 `v` 방향으로 움직일 때의 변화량은 `∇f · v`이고, 이 값은 `v`가 `∇f`와 같은 방향일 때 최대(`‖∇f‖`)가 된다. 그러니까 gradient는 **f가 가장 빨리 커지는 방향**이고, 경사하강법은 그 반대로 간다. 학습률 0.1로 한 번 내려가면 `(1, 2) → (0.6, 1.6)`, `f`는 8에서 5.376으로 줄었다.

What makes the gradient useful is its direction. The change along a unit vector `v` is `∇f · v`, which is largest (`‖∇f‖`) when `v` points the same way as `∇f`. So the gradient is **the direction in which f grows fastest**, and gradient descent walks the opposite way. One step with learning rate 0.1 moves `(1, 2) → (0.6, 1.6)` and drops `f` from 8 to 5.376.

## 체인룰은 환율을 곱하는 것

함수가 여러 겹이면 변화는 층을 하나 지날 때마다 그 층의 배율만큼 바뀐다. 유로→달러가 1.1배, 달러→원이 1400배면 유로→원은 `1.1 × 1400`배인 것과 같다. 경로가 여러 갈래면 갈래마다 곱한 걸 **더한다**.

When functions are stacked, a change gets scaled by each layer's rate as it passes through. It works like currency exchange: if EUR→USD is ×1.1 and USD→KRW is ×1400, then EUR→KRW is `1.1 × 1400`. When there are several paths, you multiply along each path and then **add** them up.

```
df/dt = ∂f/∂x · dx/dt + ∂f/∂y · dy/dt
```

입력도 출력도 여러 개면 이 편미분들을 표로 모은 게 야코비안이다. `f(x, y) = (xy, x + y²)`면 `J = [[y, x], [1, 2y]]`, `(1, 2)`에서 `[[2, 1], [1, 4]]`다. 입력을 `(0.01, 0)`만큼 움직이면 출력은 `J × [0.01, 0] = [0.02, 0.01]`만큼 움직인다고 근사할 수 있다. 선형층 `z = Wx`의 야코비안 `∂z/∂x`는 그냥 `W` 자체다.

With multiple inputs and outputs, the Jacobian is the table of all those partial derivatives. For `f(x, y) = (xy, x + y²)`, `J = [[y, x], [1, 2y]]`, which is `[[2, 1], [1, 4]]` at `(1, 2)`. Nudging the input by `(0.01, 0)` moves the output by about `J × [0.01, 0] = [0.02, 0.01]`. For a linear layer `z = Wx`, the Jacobian `∂z/∂x` is just `W` itself.

![미분 기초 필기 (편미분, gradient, 체인룰, 야코비안)](/assets/img/posts/basics-backprop/calculus-notes.jpg)

## 역전파는 뒤에서부터 배율을 곱해 내려오는 것

3Blue1Brown 영상의 예시는 층마다 뉴런이 하나인 네트워크다. 비용 `C₀ = (a⁽ᴸ⁾ − y)²`, 출력 `a⁽ᴸ⁾ = σ(z⁽ᴸ⁾)`, `z⁽ᴸ⁾ = w⁽ᴸ⁾a⁽ᴸ⁻¹⁾ + b⁽ᴸ⁾`일 때 마지막 가중치의 gradient는 세 배율의 곱이다.

The 3Blue1Brown example is a network with one neuron per layer. With cost `C₀ = (a⁽ᴸ⁾ − y)²`, output `a⁽ᴸ⁾ = σ(z⁽ᴸ⁾)` and `z⁽ᴸ⁾ = w⁽ᴸ⁾a⁽ᴸ⁻¹⁾ + b⁽ᴸ⁾`, the gradient of the last weight is a product of three rates.

```
∂C₀/∂w⁽ᴸ⁾ = ∂z/∂w · ∂a/∂z · ∂C₀/∂a
          = a⁽ᴸ⁻¹⁾ · σ'(z⁽ᴸ⁾) · 2(a⁽ᴸ⁾ − y)
```

각 항이 의미가 있다. 앞 뉴런이 강하게 켜져 있을수록(`a⁽ᴸ⁻¹⁾`), 활성화 함수가 민감한 구간일수록(`σ'`), 정답에서 멀수록(`a − y`) 가중치를 많이 고친다. bias는 `∂z/∂b = 1`이라 첫 항만 빠진다. 전체 비용의 gradient는 샘플마다 구한 걸 평균 낸 것이다.

Each factor means something. The weight gets a bigger update when the previous neuron fires strongly (`a⁽ᴸ⁻¹⁾`), when the activation is in a sensitive region (`σ'`), and when the output is far from the target (`a − y`). For the bias, `∂z/∂b = 1`, so the first factor just drops out. The gradient of the full cost is the average over all samples.

![3Blue1Brown 역전파 필기](/assets/img/posts/basics-backprop/3b1b-notes.jpg)

이게 손에 안 잡혀서 `f = (ab + c)²`, `a = 2, b = −3, c = 1`로 직접 흔들어 봤다. `a`를 2에서 2.01로 바꾸면 노드를 지날 때마다 이렇게 변한다.

Since this still didn't click, I nudged a small example by hand: `f = (ab + c)²` with `a = 2, b = −3, c = 1`. Changing `a` from 2 to 2.01 shows how the change grows at each node.

| 노드 | 값 변화 | 배율 (국소 미분) |
|---|---|---|
| `ab` (곱셈) | −6 → −6.03 | `b` = −3 |
| `q = ab + c` (덧셈) | −5 → −5.03 | 1 |
| `f = q²` (제곱) | 25 → 25.30 | `2q` = −10 |

0.01을 넣었더니 `f`가 약 0.3 움직였다. `0.3 / 0.01 = 30`이고, 이건 배율을 다 곱한 `(−3) × 1 × (−10) = 30`과 같다. 이게 `∂f/∂a`다.

A nudge of 0.01 moved `f` by about 0.3. `0.3 / 0.01 = 30`, which is exactly the product of the rates, `(−3) × 1 × (−10) = 30`. That is `∂f/∂a`.

노드별 규칙으로 정리하면 이렇다.

The rules per node type:

- **덧셈**: 국소 미분이 1이라 위에서 내려온 gradient를 그대로 통과시킨다. 그래서 `∂f/∂c = −10`. / Passes the upstream gradient through unchanged.
- **곱셈**: `q = ab`면 `∂q/∂a = b`. **상대편 입력값**을 곱해서 내려보낸다. / Multiplies by the *other* input.
- **ReLU**: 켜져 있으면 1, 꺼져 있으면 0. / 1 if on, 0 if off.

뒤에서부터 가는 이유는 효율이다. `∂f/∂q = −10`을 한 번만 구해 두면 `a`, `b`, `c`가 모두 그 값을 같이 쓴다. 앞에서부터 가면 입력마다 처음부터 다시 계산해야 한다. 가중치가 수백만 개인 네트워크에서 이 차이가 역전파의 존재 이유다.

Going backward is about efficiency. Once `∂f/∂q = −10` is computed, `a`, `b` and `c` all reuse it. Going forward would mean recomputing everything from scratch for each input. With millions of weights, that difference is the whole reason backprop exists.

## 2층 신경망을 손으로 풀어 봤다

설정은 입력 `x = 1`, 은닉 뉴런 2개(ReLU), 출력 1개다.

The setup: input `x = 1`, two hidden ReLU neurons, one output.

```
z = w1·x + b1,  h = ReLU(z)     w1 = [1, −2], b1 = [0, 1]
ŷ = v₁h₁ + v₂h₂                 v  = [2, 3]
L = ½(ŷ − y)²                   y  = 3
```

**순전파 / Forward**

```
z = [1, −1]  →  h = [1, 0]  →  ŷ = 2×1 + 3×0 = 2  →  L = ½(2 − 3)² = 0.5
```

**역전파 / Backward**

```
∂L/∂ŷ  = ŷ − y                 = −1
∂L/∂v  = ∂L/∂ŷ × h             = [−1, 0]
∂L/∂h  = ∂L/∂ŷ × v             = [−2, −3]
∂L/∂z  = ∂L/∂h × ReLU'(z)      = [−2·1, −3·0] = [−2, 0]
∂L/∂w1 = ∂L/∂z × x             = [−2, 0]
∂L/∂b1 = ∂L/∂z × 1             = [−2, 0]
```

`ŷ = v₁h₁ + v₂h₂`는 곱셈 노드 2개와 덧셈 노드 1개다. 그래서 `v` 쪽 gradient에는 `h`가, `h` 쪽 gradient에는 `v`가 곱해진다. 곱셈 노드 규칙이 그대로 적용된 것이다.

`ŷ = v₁h₁ + v₂h₂` is two multiply nodes and one add node. So the gradient toward `v` gets multiplied by `h`, and the gradient toward `h` gets multiplied by `v`, exactly the multiply-node rule.

![2층 신경망 역전파 손계산 (빨간 글씨가 고친 부분)](/assets/img/posts/basics-backprop/two-layer-hand-calc.jpg)

## gradient가 0인 칸 세 개

결과를 보면 `w1₂`, `b1₂`, `v₂`의 gradient가 0이다. 셋 다 두 번째 은닉 뉴런에 붙은 가중치고, 원인은 `z₂ = −1 < 0`이라 ReLU가 꺼진 것 하나다. 그런데 막히는 경로는 두 가지다.

The gradients of `w1₂`, `b1₂` and `v₂` are all zero. All three belong to the second hidden neuron, and there is a single cause: `z₂ = −1 < 0`, so its ReLU is off. But the gradient gets blocked along two different routes.

- **`w1₂`, `b1₂` (역전파 쪽)**: 위에서 내려온 `∂L/∂h₂ = −3`은 오히려 가장 큰 gradient였다. 그런데 `ReLU'(z₂) = 0`을 곱하는 순간 0이 된다. / The upstream gradient `−3` was actually the largest, but multiplying by `ReLU'(z₂) = 0` wipes it out.
- **`v₂` (순전파 쪽)**: `h₂ = 0`이라 곱셈 노드에서 상대편 값 0이 곱해진다. ReLU의 미분과는 상관없이 출력 자체가 0이라 막힌 것이다. / `h₂ = 0`, so the multiply node scales by zero. It's the output itself being zero, not the ReLU derivative.

샘플 하나에서 잠깐 꺼진 건 문제가 아니다. 하지만 모든 입력에서 `z₂`가 음수로 나오면 이 뉴런의 가중치는 영원히 업데이트되지 않는다. 1주차에 봤던 **Dying ReLU**가 바로 이 상황이고, 그래서 음수 쪽 기울기를 0.01 정도 남겨 두는 Leaky ReLU가 나왔다.

Being off for one sample is fine. But if `z₂` is negative for every input, this neuron's weights never update again. That is the **Dying ReLU** problem from week 1, and it's why Leaky ReLU keeps a small slope (around 0.01) on the negative side.

## 내가 틀린 곳

손으로 풀면서 같은 종류의 실수를 세 번 했다. 영상만 봤으면 몰랐을 것들이라 남겨 둔다.

I made the same kinds of mistakes three times while solving by hand. I wouldn't have noticed them from the videos alone, so I'm writing them down.

1. **식만 쓰고 숫자로 안 내려갔다.** `∂f/∂a = 2b(ab + c)`처럼 펼쳐서 미분하면 답은 맞지만, "upstream × 국소 미분"을 한 칸씩 곱해 내려가는 역전파의 구조가 안 보인다. / I wrote symbolic derivatives instead of multiplying numbers node by node, which hides what backprop actually does.
2. **벡터 gradient를 하나로 합쳤다.** `∂L/∂v`를 `(ŷ − y)(h₁ + h₂)`로 썼는데, `v₁`과 `v₂`는 따로 업데이트되는 가중치라 gradient도 `[−1, 0]`으로 따로 나와야 한다. 값이 −1로 맞은 건 우연이었다. / I summed a vector gradient into one number. Each weight needs its own gradient.
3. **경로가 아닌 노드를 체인룰에 끼웠다.** `∂L/∂h = ∂L/∂v × ∂v/∂h`라고 썼는데, `v`와 `h`는 같은 곱셈 노드에 나란히 들어가는 형제다. `h`에서 `L`까지 가는 길은 `h → ŷ → L`이고 `v`는 지나지 않는다. **체인룰은 L에서 그 변수까지 화살표를 거꾸로 따라간 경로에 있는 노드만 곱한다.** / I put a sibling node into the chain. The chain rule only multiplies nodes on the path from L back to the variable.

2번과 체인룰의 "갈래는 더한다"가 헷갈릴 수 있는데, 구분은 이렇다. **서로 다른 가중치**는 gradient를 따로 갖는다. **한 변수가 여러 곳에 쓰이면** 그 변수의 gradient는 갈래마다 구한 걸 더한다. 예를 들어 `x`는 두 은닉 뉴런에 모두 들어가니까 `∂L/∂x = (−2)(1) + (0)(−2) = −2`다.

Mistake 2 can look like it contradicts "add the branches" in the chain rule, but they're different cases. **Different weights** each get their own gradient. **One variable used in several places** gets the sum over its branches. For example, `x` feeds both hidden neurons, so `∂L/∂x = (−2)(1) + (0)(−2) = −2`.

## numpy로 확인

손계산 결과가 맞는지 numpy로 확인했다. 수치 미분(살짝 흔들어 보기)으로 구한 값도 같았다.

I checked the hand calculation with numpy. The numerical gradient (the nudge method) matches too.

```python
import numpy as np

x, y = 1.0, 3.0
w1, b1 = np.array([1., -2.]), np.array([0., 1.])
v = np.array([2., 3.])

def forward(w1, b1, v):
    z = w1 * x + b1
    h = np.maximum(z, 0)
    y_hat = v @ h
    return z, h, y_hat, 0.5 * (y_hat - y) ** 2

z, h, y_hat, L = forward(w1, b1, v)   # z=[1,-1], h=[1,0], ŷ=2, L=0.5

d_yhat = y_hat - y                    # -1
dv  = d_yhat * h                      # [-1, 0]
dh  = d_yhat * v                      # [-2, -3]
dz  = dh * (z > 0)                    # [-2, 0]
dw1 = dz * x                          # [-2, 0]
db1 = dz                              # [-2, 0]

# 수치 미분으로 검증 / numerical check
eps = 1e-6
num = [(forward(w1 + eps * np.eye(2)[i], b1, v)[3] - L) / eps for i in range(2)]
print(np.round(num, 4))               # [-2.  0.]
```

## 다음 진행할 내용

- 3주차 · 학습은 어떻게 굴러가나: SGD → 미니배치 → 모멘텀 → RMSProp → Adam
- 초기화와 vanishing·exploding gradient: 이번에 본 `σ'` 항이 층마다 곱해지면 어떻게 되는지
- 시간 나면 Karpathy micrograd로 autograd를 직접 짜 보기