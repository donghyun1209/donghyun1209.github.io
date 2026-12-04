---
title: "7주차 노트 (12/3~) · LPCVC 샘플 기준점 잡기"
date: 2026-12-04 09:00:00 +0900
categories: [Edge AI, LPCVC]
tags: [lpcvc, qualcomm ai hub, qai-hub, clip, onnx, qnn, galaxy s22, recall, mobileclip]
---

## 1. 35ms 중 14ms가 남았다

| | Galaxy S22 (Family), `qnn_dlc` |
|---|---|
| 이미지 인코더 | 16.53 ms |
| 텍스트 인코더 | 4.39 ms |
| **합계** | **20.92 ms** (35 ms 미만, 통과) |
| **Recall@10** (샘플 56장) | **0.869** |

통과 기준인 35ms까지 약 14ms가 남는다. 순위는 정확도로만 매기니 이 시간을 남겨 봐야 점수가 되지 않는다. 더 큰 모델에 쓸 수 있는 예산으로 보는 게 맞다.\\
That leaves about 14ms under the 35ms limit. Ranking is by accuracy alone, so unused time earns nothing. It's better seen as a budget for a bigger model.

Recall 0.869는 조심해서 읽어야 한다. 2026 Track 1의 1위가 0.627(16.3ms)이라 숫자만 보면 샘플이 우승 모델을 이긴 것 같지만, 저쪽은 숨겨진 테스트셋 점수다.\\
The 0.869 Recall needs careful reading. The 2026 Track 1 winner got 0.627 (16.3ms), so by the numbers alone the sample seems to beat the winning model, but theirs is a score on the hidden test set.

나중에 같은 조건으로 다시 재려고 버전도 적어 뒀다. AI Hub는 `aihub-2026.11.20.0`, QNN SDK는 2.51.0이다.\\
I also wrote down the versions so I can measure again under the same conditions: AI Hub `aihub-2026.11.20.0` and QNN SDK 2.51.0.

---

## 2. 제출은 파일이 아니라 job ID를

모델 파일을 올리는 게 아니라, 이미지와 텍스트 인코더의 compile job 두 개를 주최 측 이메일에 공유하고 폼에 그 job ID를 적는다. 그러면 주최 측 서버가 모델을 가져가 숨겨진 데이터로 채점한다. 공유와 폼 중 하나라도 빠지면 채점되지 않고, 모델을 바꿀 때마다 폼도 새로 내야 한다. job을 공유하면 딸린 모델과 데이터셋까지 같이 공유된다는 점도 알아 둘 만하다.\\
Instead of uploading model files, you share the two compile jobs (image and text encoder) with the organizers' email and enter the job IDs in a form. Their server then fetches the models and scores them on hidden data. If either the sharing or the form is missing, nothing gets scored, and every model change needs a new form. Sharing a job also shares the model and datasets attached to it.

2027년 Track 1(Object Retrieval)도 제출 방식은 같다. 대신 기기가 Arduino VENTUNO Q로 바뀌고, 이미지 입력은 224×224에서 512×512로 커진다. 인코더도 이미지/텍스트가 아니라 쿼리(이미지 + 클래스 이름)와 갤러리 이미지로 나뉜다. 지연시간 기준은 샘플 솔루션을 바탕으로 정한다는데 아직 숫자가 나오지 않았다. 그러니 지금의 14ms 여유는 2027년으로 그대로 이어지지 않는다.\\
The 2027 Track 1 (Object Retrieval) uses the same submission method. But the device changes to the Arduino VENTUNO Q, and the image input grows from 224×224 to 512×512. The encoders are split into query (image + class name) and gallery image rather than image and text. The latency limit will be based on the sample solution, but no number has been published yet. So today's 14ms of headroom won't carry over to 2027.

---

## 3. 훑은 논문: 2025년 우승팀

["Evaluation of Winning Solutions of 2025 Low Power Computer Vision Challenge"](https://arxiv.org/abs/2604.19054)에서 우승 솔루션 부분을 훑었다. 세 트랙의 1등 모두 새 모델을 만들지 않고 이미 있는 모델을 고쳐 썼다.\\
I skimmed the winning solutions in ["Evaluation of Winning Solutions of 2025 Low Power Computer Vision Challenge"](https://arxiv.org/abs/2604.19054). The winners of all three tracks modified existing models instead of building new ones.

눈에 띈 건 Track 1과 3의 1등이 기준 모델보다 **느리다**는 점이다. 이미지 분류는 0.419ms에서 1.612ms로 느려진 대신 정확도가 0.692에서 0.974로 올랐다. 깊이 추정도 24.1ms에서 30.4ms로 늘고 F-score가 62.37에서 83.14가 됐다. 해상도도 제한 시간 34ms 안에서 F-score가 가장 높은 434×322로 골랐다. 시간은 무조건 줄이는 게 아니라 제한 안에서 쓰는 것이었다.\\
What stood out is that the Track 1 and 3 winners are **slower** than the baselines. Image classification went from 0.419ms to 1.612ms, but accuracy rose from 0.692 to 0.974. Depth estimation went from 24.1ms to 30.4ms, and its F-score from 62.37 to 83.14. They also picked the resolution, 434×322, because it gave the best F-score within the 34ms limit. Time isn't something to always cut, but something to spend within the limit.

그 시간을 버는 방법 중 하나가 연산 합치기다. 정규화와 conv는 둘 다 선형이라 conv 하나로 누를 수 있다.\\
One way to free up that time is fusing operations. Normalization and conv are both linear, so they collapse into a single conv.

```
w·((x - m)·s) + b  =  (w·s)·x + (b - w·s·m)
```

가중치와 bias만 미리 바꿔 두면 기기에서는 정규화를 따로 계산하지 않아도 된다.\\
Once the weights and bias are changed ahead of time, the device no longer has to compute normalization separately.
