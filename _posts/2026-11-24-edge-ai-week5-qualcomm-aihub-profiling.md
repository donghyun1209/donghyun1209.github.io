---
title: "5주차 노트 (11/20~11/24) · Qualcomm AI Hub로 실기기 프로파일링"
date: 2026-11-24 09:00:00 +0900
categories: [Edge AI, YOLO 경량화]
tags: [qualcomm ai hub, qai-hub, qnn, npu, onnx, int8, fp16, profiling, galaxy s25, yolov8]

---

## 폰이 없어도 폰에서 돌려 볼 수 있다

AI Hub의 구조는 생각보다 단순하다. 코드는 내 노트북에서 `qai_hub` 라이브러리로 짜고, 모델을 올리면 Qualcomm 클라우드가 그 기기용 형식으로 compile한 뒤 실제 Galaxy에 올려서 profile까지 해 준다. 결과는 웹 Workbench에서 지연, 메모리, 층별로 NPU/CPU 어디서 돌았는지까지 대시보드로 보여준다. 무거운 일은 전부 클라우드가 하니 폰도 GPU도 필요 없었다.\\
AI Hub's structure was simpler than I expected. I write code on my laptop with the `qai_hub` library, upload the model, and Qualcomm's cloud compiles it into that device's format, then deploys it on a real Galaxy and profiles it. The web Workbench shows the results as a dashboard — latency, memory, and even whether each layer ran on NPU or CPU. The cloud does all the heavy lifting, so I needed neither a phone nor a GPU.

세팅은 `uv pip install qai-hub` 후 토큰을 `qai-hub configure`로 등록하고, `qai-hub list-devices`로 기기 목록이 뜨는지 보는 걸로 끝났다. 설치된 버전은 `0.58.0`이었다. 알고 보니 모듈 함수가 안에서 기본 Client를 만들어 쓰는 것이라 둘 다 똑같이 동작했다.\\
Setup was just `uv pip install qai-hub`, registering the token with `qai-hub configure`, and checking that `qai-hub list-devices` printed a device list. The installed version was `0.58.0`. It turned out the module functions just create a default Client internally, so both work the same way.

---

## target_runtime이 양자화를 정하는 줄 알았다

compile할 때 `--target_runtime` 옵션이 있어서 처음엔 이걸로 FP32냐 INT8이냐가 정해지는 줄 알았다. 그런데 문서를 다시 보니 양자화 여부는 **모델 파일이 정한다**. QDQ INT8 ONNX를 넣으면 어떤 runtime을 고르든 그 양자화 값을 그대로 쓴다. `target_runtime`은 어떤 형식으로 굽고, 기기에서 어떤 실행기로 돌릴지를 정할 뿐이다.\\
Since compile has a `--target_runtime` option, I first assumed it decided between FP32 and INT8. But rereading the docs, whether a model is quantized is **decided by the model file**. Feed it a QDQ INT8 ONNX and it keeps those quantization values no matter which runtime you choose. `target_runtime` only decides what format to build and which executor runs it on the device.

기본값인 `tflite`, ORT의 QNN 실행기를 쓰는 `onnx`, NPU를 직접 겨냥하는 `qnn_dlc` 모두 NPU를 쓸 수 있다. 차이는 NPU에 못 올라가는 연산을 CPU로 얼마나 넘기느냐(fallback)다.\\
The default `tflite`, `onnx` (which uses ORT's QNN executor), and `qnn_dlc` (which targets the NPU directly) can all use the NPU. The difference is how many unsupported ops fall back to the CPU. 

흐름은 compile 한 번, profile 한 번이다. 여기서 실수할 뻔한 게 profile의 `model=`에 원본 ONNX 경로를 넣으려 했던 것이다. 그러면 compile에서 최적화한 게 반영 안 된 숫자가 나오기 때문에, 반드시 `compile_job.get_target_model()`로 compile 결과를 넘겨야 했다. 그리고 모든 job에는 ID가 있어서 `client.get_job("ID")`로 끝난 compile을 다시 불러오면 매번 compile을 새로 돌릴 필요가 없었다. `print(job.url)`을 `wait()` 앞에 두면 진행 중에도 웹에서 상태를 볼 수 있어서 편했다.\\
The flow is one compile, then one profile. I almost made a mistake by passing the original ONNX path as profile's `model=`. That gives numbers that don't reflect compile's optimizations, so I had to pass the compiled result via `compile_job.get_target_model()`. Every job also has an ID, so reloading a finished compile with `client.get_job("ID")` meant I didn't have to recompile each time. Putting `print(job.url)` before `wait()` let me watch progress on the web while it ran.

---

## 로컬에선 잘 돌던 모델을 AI Hub가 거부했다

그렇게 INT8 모델을 올렸는데 compile 전에 바로 떨어졌다.\\
So I uploaded the INT8 model, and it failed right before compiling.

```
❌ FAILED  Tensors {'output0'} occur in value_info but also in model IO.
```

3주 동안 로컬 ORT에서 아무 문제 없이 돌던 모델이라 처음엔 뭐가 잘못됐는지 감도 안 옴... 찾아보니 `value_info`는 중간 텐서들의 shape을 적어 두는 메모 같은 것이고(없어도 돌아간다), ONNX 규칙상 입출력 텐서는 여기에 들어가면 안 된다. 그런데 1주차에 PyTorch 2.14 exporter로 뽑을 때 `output0`이 입출력과 `value_info` 양쪽에 들어갔고, 3주차 INT8 모델도 그걸 그대로 물려받았던 것이다.\\
This model had run without issue in local ORT for three weeks, so at first I had no idea what was wrong. It turns out `value_info` is like a memo of intermediate tensor shapes (things run fine without it), and by ONNX rules, input/output tensors must not be listed there. But when I exported with the PyTorch 2.14 exporter in week 1, `output0` ended up in both the model IO and `value_info`, and the week 3 INT8 model inherited it as-is.

해결은 `value_info`에서 `output0`만 빼고 새 이름으로 저장하는 것이었다. 원본은 건드리지 않았다.\\
The fix was to remove just `output0` from `value_info` and save under a new name, leaving the original untouched.

```python
m = onnx.load("models/yolov8n-int8.onnx")
target = None
for v in m.graph.value_info:
    if v.name == "output0":
        target = v
m.graph.value_info.remove(target)      # 반복문 밖에서 지우기 (안에서 지우면 항목을 건너뜀)
onnx.save(m, "models/yolov8n-int8_fixed.onnx")
```

반복문 안에서 바로 지우면 리스트가 당겨지면서 다음 항목을 건너뛰기 때문에, 찾기만 하고 지우는 건 밖에서 했다. FP32 모델도 같은 방식으로 `yolov8n_fixed.onnx`를 만들어서 둘 다 compile을 통과했다.\\
Deleting inside the loop shifts the list and skips the next item, so I only found it inside the loop and removed it outside. I made `yolov8n_fixed.onnx` the same way for the FP32 model, and both passed compile.

---

## S25에서는 1.1ms가 나왔다

![S25 FP32 profile 결과: 2.92ms, NPU 244층](/images/20261124_aihub_fp32_profile.png)
![S25 INT8 profile 결과: 1.10ms, NPU 250층 / CPU 1층](/images/20261124_aihub_int8_profile.png)

| | 로컬 노트북 CPU (4주차) | S25 FP32 | S25 INT8 |
|---|---|---|---|
| 추론 지연 (min / median) | FP32 52.4 / INT8 22.8 ms (mean) | 2.92 / 2.96 ms | **1.10 / 1.12 ms** |
| 실행 위치 | CPU | NPU 244층 (전부) | NPU 250층 / CPU 1층 |
| 추론 메모리 | — | 0~166 MB | 0~55 MB |
| First / Subsequent app load | — | 1.25 s / 197 ms | 798 ms / 210 ms |

로컬 INT8 22.8ms가 S25에서 1.1ms가 됐으니 약 20배다. 처음엔 "INT8 대단하다" 싶었는데, 이건 INT8 효과가 아니라 기기와 NPU 효과다. 양자화 효과만 보려면 같은 S25끼리 비교해야 하고, 그러면 약 2.65배다. 로컬의 2.3배와 비슷한 수준이고, 4배가 안 나오는 이유도 4주차와 같다. 4배는 크기 얘기고, 속도는 연산마다 이득이 다르다. 메모리는 약 1/3로 줄었다.\\
Local INT8 at 22.8ms became 1.1ms on the S25 — about 20×. At first I thought "INT8 is amazing," but that's the device and NPU, not INT8. To isolate the quantization effect you have to compare within the S25, and that's about 2.65×. That's close to the local 2.3×, and the reason it isn't 4× is the same as in week 4: 4× is about size, while speed gains differ per op. Memory dropped to about 1/3.

그런데 하나 걸리는 게 있었다. Qualcomm NPU(HTP)는 FP32 연산을 하지 않아서 float 모델은 보통 FP16으로 낮춰서 돌린다. FP32 profile job의 Runtime Configurations를 열어 보니 정말 `enable_htp_fp16_precision = "1"`이 켜져 있었다. 그러니까 엄밀히는 "FP32 vs INT8"이 아니라 "FP16 vs INT8" 비교다. 같은 표에 `htp_performance_mode = "burst"`도 있었는데, NPU를 최대 클럭으로 돌린 숫자라는 뜻이다. 실제 앱에서는 발열과 배터리 때문에 이보다 느릴 수 있다.\\
But one thing bugged me. Qualcomm's NPU (HTP) doesn't do FP32 math, so float models are usually lowered to FP16. Opening the Runtime Configurations of the FP32 profile job, `enable_htp_fp16_precision = "1"` was indeed on. So strictly speaking this is "FP16 vs INT8," not "FP32 vs INT8." The same table also had `htp_performance_mode = "burst"`, meaning these are numbers at max NPU clock. A real app may run slower because of heat and battery.

---

## 층별 표를 읽다 보니 4주차 이론이 숫자로 맞아떨어졌다

![INT8 층별 표: Transpose 456µs, model.0은 Conv 404µs / Sigmoid 0µs / Mul 241µs](/images/20261124_aihub_int8_layers.png)

INT8에서 CPU로 간 1층이 뭔지부터 봤다. `images_QuantizeLinear`, 즉 float32 입력을 int8로 바꾸는 변환이었다. 130µs인데 전체의 10%가 넘는다. NPU가 빨라질수록 남은 CPU 조각이 상대적으로 커 보이는, 전형적인 암달의 법칙 상황이다. FP32는 이 변환이 필요 없어서 CPU로 간 층이 0개였다. 층 수가 244 대 251로 차이 나는 것도 INT8에 이런 양자화 변환 층이 더 붙어서다.\\
First I checked which single layer went to the CPU in INT8. It was `images_QuantizeLinear` — the conversion of float32 input to int8. It's 130µs, over 10% of the total. A textbook Amdahl's law case: the faster the NPU gets, the bigger the leftover CPU slice looks. FP32 doesn't need this conversion, so zero layers went to the CPU. The 244 vs 251 layer count difference is also because INT8 gets these extra quantization layers.

처음에 헷갈렸던 건 "0µs"짜리 층들이었다. FP32에서 `Conv` 0, `Sigmoid` 0, `Mul` 1.33ms라서 Mul이 엄청 느린 줄 알았다. 알고 보니 합쳐진(fusion) 연산은 시간이 덩어리의 마지막 층에 몰아서 표시된다. FP32는 Conv+SiLU가 통째로 하나로 합쳐졌고, INT8은 `Conv` 404µs, `Sigmoid` 0, `Mul` 241µs로 Sigmoid만 합쳐졌다. 그래서 "Mul이 느리다"가 아니라 "합쳐진 덩어리가 이만큼"으로 읽어야 하고, `model.0` 블록으로 보면 FP32 1.33ms 대 INT8 0.65ms다.\\
What confused me at first were the "0µs" layers. In FP32, `Conv` was 0, `Sigmoid` 0, and `Mul` 1.33ms, so I thought Mul was very slow. It turns out fused ops have their time lumped onto the last layer of the group. In FP32, Conv+SiLU fused into one op entirely; in INT8, `Conv` 404µs, `Sigmoid` 0, `Mul` 241µs — only Sigmoid got fused. So it should be read not as "Mul is slow" but as "the fused chunk takes this much," and for the `model.0` block it's FP32 1.33ms vs INT8 0.65ms. 

---

## 훑은 논문: 세탁기 모뎀에서 DNN 학습

PerCom 2026의 "Beyond Communication: On-Modem DNN Inference and Training for Home Appliances"(LG전자 정인성, KAIST 이슬기)를 훑었다. 가전의 와이파이 모뎀 칩에서 DNN 추론뿐 아니라 학습까지 하는 논문인데, 실제 LG 세탁기에 올려서 남은 세탁 시간과 불균형(UE)을 예측했다. 출발점이 재미있었다. 가전의 80~90%는 네트워크에 연결되지 않아서 모뎀이 그냥 놀고 있다는 것이다.\\
I skimmed "Beyond Communication: On-Modem DNN Inference and Training for Home Appliances" (Insung Jung, LG Electronics; Seulki Lee, KAIST) from PerCom 2026. It does not just DNN inference but also training on an appliance's Wi-Fi modem chip, deployed on a real LG washing machine to predict remaining wash time and unbalance (UE). The starting point was interesting: 80–90% of appliances are never connected to a network, so the modem just sits idle.

칩은 ARM Cortex-M4에 RAM 2MB, Flash 4MB다. RasEyes의 Orange Pi 5(8GB)와 비교하면 RAM만 약 4,000배 차이가 난다.\\
The chip is an ARM Cortex-M4 with 2MB RAM and 4MB Flash. Compared to RasEyes' Orange Pi 5 (8GB), the RAM alone differs by about 4,000×.
