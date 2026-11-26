---
title: "6주차 노트 (11/25~) · LPCVC 2026 트랙 뜯어보기"
date: 2026-11-26 09:00:00 +0900
categories: [Edge AI, LPCVC]
tags: [lpcvc, qualcomm ai hub, qai-hub, clip, resnet-(2+1)d, qwen2-vl, onnx, galaxy s22, uv]

---

## 세 트랙은 같은 대회인데 각각 다르다

| | Track 1 · 이미지→텍스트 검색 | Track 2 · 영상 행동 인식 | Track 3 · AI 생성 이미지 탐지 |
|---|---|---|---|
| 하는 일 | 이미지 1장에 맞는 설명문 찾기 | 16프레임 클립 → 운동 동작 분류 (92클래스) | 진짜/AI 판정 + 8개 기준별 근거를 JSON으로 |
| 샘플 모델 | OpenAI CLIP (이미지·텍스트 인코더 2개) | ResNet-(2+1)D | Qwen2-VL-2B (VLM) |
| 1단계 (통과 조건) | 두 인코더 합쳐 **35 ms** 미만 | **34 ms** 미만 | **15 TPS** 이상 |
| 2단계 (순위) | Recall@Top10 | 정확도 (top-1) | 탐지 + 설명 점수 |
| 대상 기기 (Open) | `Samsung Galaxy S22 (Family)` | `Dragonwing IQ-9075 EVK` | Snapdragon 8 Elite Gen5 |

표로 정리하고 나서야 규칙의 성격이 보였다. 1단계는 "이 시간 안에 들어오면 통과"일 뿐이고, 순위는 **정확도로만** 매긴다. 그러니까 지연시간을 한계선보다 더 줄여 봐야 점수는 안 오른다.\\
Only after putting it in a table did I see the nature of the rules. Stage 1 is just "pass if you come in under this time," and ranking is by **accuracy alone**. So cutting latency further below the limit earns zero extra points. 

Track 1은 본선 때 XR2 Gen 2가 대상이었는데 6월에 폐기되고, Open에서는 Galaxy S22 계열로 바뀌었다. Track 2는 폰이 아니라 IoT 보드라 Open 리더보드가 아예 다른 데이터셋을 쓴다. Track 3는 제출물도 compile job 공유가 아니라 `.bin`, tokenizer, `inputs.json`을 묶어 내는 방식이고, QPM 튜토리얼과 AIMET, 1.8GB짜리 샘플까지 필요했다. 게다가 Open도 이미 닫혔으니 연습용 후보에서는 바로 뺐다.\\
Track 1 originally targeted the XR2 Gen 2 in the main round, but that was retired in June and Open switched to the Galaxy S22 family. Track 2 targets an IoT board rather than a phone, and its Open leaderboard uses an entirely different dataset. Track 3 submits a bundle of `.bin`, tokenizer, and `inputs.json` instead of sharing a compile job, and it needed the QPM tutorial, AIMET, and a 1.8GB sample. On top of that its Open round is closed, so I dropped it from the practice candidates right away.

---

## Track 1은 문서와 샘플 코드가 조금씩 어긋났다

문서대로라면 이미지 입력은 `1x3x224x224` float32에 /255만 하고 따로 정규화하지 않는다. 이건 샘플의 `img_processing.py`와도 맞았다. 문제는 텍스트 쪽이었다. 문서는 `1x77` **int32**라고 하고 `text_processing.py`도 int32로 만드는데, 정작 `compile_and_profile.py`는 `((1, 77), "int64")`로 compile하고 있었다. 같은 저장소 안에서 전처리와 compile이 서로 다른 타입을 가정하고 있는 셈이다.\\
Per the docs, the image input is `1x3x224x224` float32 divided by 255 with no further normalization. That matched the sample's `img_processing.py`. The problem was the text side. The docs say `1x77` **int32** and `text_processing.py` produces int32, yet `compile_and_profile.py` compiles with `((1, 77), "int64")`. Within the same repo, preprocessing and compile assume different types.

기기도 마찬가지였다. `compile_and_profile.py`에는 이미 폐기된 `XR2 Gen 2 (Proxy)`가 그대로 박혀 있었다. 마지막 커밋이 7월 말에 멈춰 있으니, 6월 이후 바뀐 규칙이 코드에 다 반영되지 않은 것 같다.\\
The device was the same story. `compile_and_profile.py` still had the retired `XR2 Gen 2 (Proxy)` hard-coded. With the last commit frozen at the end of July, it seems the rules changed after June never fully made it into the code. 

---

## Track 2는 샘플 안에서조차 말이 엇갈렸다

Track 2는 더 심했다. 문서는 입력을 `(1, 3, 16, 112, 112)` NCTHW로, mean/std 정규화까지 적용한다고 한다. 그런데 `video_processing.py`는 같은 NCTHW shape이지만 정규화를 **안 한다**. `run_inference.py`의 ONNX 경로는 NCTHW를 쓰는데, `compile_and_profile.py`는 `(B, T, H, W, C)`, 즉 **NTHWC**로 compile한다. 여기에 `run_inference.py`의 기본값은 `IS_DLC_CHANNEL_LAST = True`("공식 .bin은 channel-last")인데, README 5d는 "`example_export.py`의 .bin은 channel-first라 **False로 두라**"고 한다. 파일을 하나 열 때마다 답이 바뀌니 처음엔 뭘 믿어야 할지 감이 안 왔다.\\
Track 2 was worse. The docs say the input is `(1, 3, 16, 112, 112)` NCTHW with mean/std normalization applied. But `video_processing.py` uses the same NCTHW shape and does **not** normalize. The ONNX path in `run_inference.py` uses NCTHW, while `compile_and_profile.py` compiles with `(B, T, H, W, C)` — **NTHWC**. On top of that, `run_inference.py` defaults to `IS_DLC_CHANNEL_LAST = True` ("the official .bin is channel-last"), while README 5d says "the .bin from `example_export.py` is channel-first, so **leave it False**." Every file I opened gave a different answer, and at first I had no idea what to trust.

하나씩 맞춰 보니 정리는 됐다. 전처리는 짧은 쪽을 128×171로 resize한 뒤 가운데 112×112를 crop하고 float32 [0,1]로 만드는 것까지이고, 정규화는 모델 안에서 한다. 그래서 `video_processing.py`가 정규화를 안 하는 건 틀린 게 아니었다. README가 권하는 경로도 `qai_hub_models`의 공식 compile을 쓰는 `example_export.py`였는데, 수동으로 `torch.onnx.export`한 뒤 `compile_and_profile.py`를 쓰는 것보다 기기 정확도가 "훨씬 좋았다"고 적혀 있었다.\\
Matching them up one by one, it did sort itself out. Preprocessing is: resize the short side to 128×171, center-crop 112×112, and make it float32 [0,1]; normalization happens inside the model. So `video_processing.py` skipping normalization wasn't wrong. The path the README recommends is `example_export.py`, which uses the official compile from `qai_hub_models`, and it notes that on-device accuracy was "much better" than manually running `torch.onnx.export` and then `compile_and_profile.py`.

---

## 연습은 Track 1로

세 트랙을 다 훑고 나서 Track 1을 골랐다. 우선 학습 없이 모델 교체나 양자화만으로도 정확도를 올려 볼 여지가 있다. 대상 기기가 Galaxy S22라 5주차에 S25로 해 봤던 흐름이 그대로 이어진다는 것도 컸다. 반대로 Track 2는 layout, 프레임 수, SDK 버전 같은 함정이 이미 여럿 보여서, 첫 연습으로 붙잡기엔 바닥 다지는 데만 시간을 다 쓸 것 같았다.\\
After going through all three tracks, I picked Track 1. First, there's room to raise accuracy just by swapping models or quantizing, without any training. It also mattered that the target is a Galaxy S22, so the flow I tried on the S25 in week 5 carries straight over. Track 2, on the other hand, already showed several traps — layout, frame count, SDK version — and as a first exercise I felt I'd spend all my time just laying the groundwork.

