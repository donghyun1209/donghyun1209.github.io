# 5주차 노트 (11/20~11/24) · Qualcomm AI Hub로 실기기 프로파일링

## AI Hub가 하는 일
```
[내 노트북]  python aihub_compile.py  ──업로드──▶  [Qualcomm 클라우드]
              (qai_hub 라이브러리)                  compile: ONNX → 그 기기용 형식
                                                    profile: 실제 Galaxy에 올려서 측정
[웹 Workbench]  ◀── job 결과 (지연·메모리·층별 NPU/CPU)
```
- 코드는 로컬, 무거운 일은 클라우드, 웹은 결과 대시보드. 폰·GPU 없어도 됨
- 모든 job에는 ID가 있음 → `client.get_job("ID")`로 다시 불러오기

## 세팅
```
uv pip install qai-hub                  
qai-hub configure --api_token <토큰>    
qai-hub list-devices                    # 토큰 확인 겸 기기 목록
```
- 설치 버전 `0.58.0`: 문서 예제의 `hub.Client()` 방식과 `hub.submit_compile_job()` 방식 둘 다 됨. 모듈 함수는 안에서 기본 Client를 만들어 쓰는 것

## 기기 고르기 (`aihub_devices.py`)
```python
for d in hub.get_devices():
    if "Galaxy" in str(d):
        if "framework:qnn" in d.attributes:
            print(d.name, d.os)
```
| 속성 | 뜻 |
|---|---|
| `hexagon:v79` | Qualcomm NPU 세대 (클수록 최신) |
| `htp-supports-fp16` | HTP(Hexagon Tensor Processor, = NPU)가 FP16 지원 |
| `framework:qnn` | QNN(Qualcomm NPU 런타임)으로 실행 가능 |
| `framework:tflite` / `onnx` | 일반 런타임으로도 실행 가능 |

- `framework:qnn`이 없는 Galaxy = Exynos 3종(Note 20, A53, A14) + Tab S7(`v66`, 구형) → NPU 못 씀
- `(Family)` = S25 / S25+ / Ultra 중 비어 있는 기기. 칩이 같아서 결과 거의 같고 대기가 짧음

## target_runtime: 무엇이 결정되나 (`aihub_compile.py`)
- **양자화 여부는 모델 파일이 정함.** QDQ INT8 ONNX를 넣으면 어떤 runtime이든 INT8로 나감 ("양자화 값을 그대로 쓴다")
- `target_runtime`은 **어떤 형식으로 굽고 기기에서 어떤 실행기로 돌리나**

| target_runtime | 결과 | RasEyes로 치면 |
|---|---|---|
| (기본) `tflite` | `.tflite`, 실행 시 NPU로 갈 부분을 나눔 | ONNX를 올려서 런타임이 알아서 나누게 |
| `onnx` | `.onnx` + ORT의 QNN 실행기(QNNExecutionProvider) | 위와 비슷 |
| `qnn_dlc` 등 | QNN 전용 형식, NPU 직접 겨냥 | `.rknn` |

- 셋 다 NPU를 쓸 수 있음. 차이는 NPU에 못 올라가는 연산을 CPU로 얼마나 넘기냐(fallback)

## compile → profile
```python
client = hub.Client()
device = hub.Device("Samsung Galaxy S25 (Family)")

# compile (한 번만)
# compile_job = client.submit_compile_job(
#     model="models/yolov8n-int8_fixed.onnx",   # 이미 ONNX라 파일 경로만. torch.export는 PyTorch 예제용
#     device=device,
#     options="--target_runtime onnx")
# print(compile_job.url); compile_job.wait()

compiled_job = client.get_job("jgj6eze1p")      # 끝난 compile job 다시 쓰기
profile_job = client.submit_profile_job(model=compiled_job.get_target_model(), device=device)
print(profile_job.url)
profile_job.wait()
```
- profile의 `model=`에는 **원본 파일이 아니라 compile 결과**(`get_target_model()`). 원본을 넣으면 compile에서 최적화한 게 반영 안 된 숫자가 나옴
- `print(job.url)`은 `wait()`/다운로드 **앞에** → 진행 중에 웹에서 확인
- `input_specs`는 ONNX면 생략 (파일이 shape을 가짐).

## 오늘 밟은 함정: 로컬에선 되는데 AI Hub가 거부
```
❌ FAILED  Tensors {'output0'} occur in value_info but also in model IO.
```
- `value_info` = 중간 텐서 shape 메모(없어도 돌아감). ONNX 규칙상 **입출력 텐서는 여기 들어가면 안 됨**
- 1주차 export(PyTorch 2.14 exporter)가 `output0`을 둘 다에 넣었고, 3주차 INT8도 그대로 복사
- 로컬 ORT는 너그럽게 넘어감, AI Hub는 compile 전에 엄격하게 검사

**해결 (`fix_onnx.py`)**: `output0`만 빼고 새 이름으로 저장. 원본은 그대로
```python
m = onnx.load("models/yolov8n-int8.onnx")
target = None
for v in m.graph.value_info:
    if v.name == "output0":
        target = v
m.graph.value_info.remove(target)      # 반복문 밖에서 지우기 (안에서 지우면 항목을 건너뜀)
onnx.save(m, "models/yolov8n-int8_fixed.onnx")
```

## 결과: Galaxy S25 (Family), `--target_runtime onnx`

| | 로컬 노트북 CPU (4주차) | S25 FP32 | S25 INT8 | S25 배율 |
|---|---|---|---|---|
| 추론 지연 (min / median) | FP32 52.4 / INT8 22.8 ms (mean) | 2.92 / 2.96 ms | **1.10 / 1.12 ms** | **≈ 2.65배** (로컬 2.3배) |
| 실행 위치 | CPU | NPU 244층 (전부) | NPU 250층 / CPU 1층 | |
| 추론 메모리 | — | 0~166 MB | 0~55 MB | ≈ 1/3 |
| First / Subsequent app load | — | 1.25 s / 197 ms | 798 ms / 210 ms | |

- 로컬 22.8 → S25 1.1 ms(약 20배)는 **INT8 효과가 아니라 기기 + NPU 효과**. 양자화 효과는 같은 S25끼리 비교: 2.65배
- 4배가 아닌 이유는 4주차와 같음: 4배는 크기 얘기, 속도는 연산마다 이득이 다름
- Qualcomm NPU(HTP)는 FP32 연산을 하지 않아서 float 모델은 보통 **FP16으로 낮춰** 돌림 (`htp-supports-fp16`) → 엄밀히는 "FP16 vs INT8" 비교
  - 확인: FP32 profile job의 Runtime Configurations → QNN Execution Provider Options `enable_htp_fp16_precision = "1"`
  - 같은 표의 `htp_performance_mode = "burst"`: NPU를 최대 클럭으로 돌린 숫자. 실제 앱은 발열·배터리 때문에 이보다 느릴 수 있음
  
### 층별 표에서 읽은 것
1. **CPU로 간 1층 = `images_QuantizeLinear`** (130 µs): INT8만 있음. 입력 float32 → int8 변환을 CPU가 함. 전체의 10% 넘음 → 암달의 법칙: NPU가 빨라질수록 남은 CPU 조각이 커 보임. FP32는 이 변환이 필요 없어서 CPU 0층
2. **`Transpose` FP32 970 µs vs INT8 456 µs (약 2배)**: NCHW → NHWC 레이아웃 변환. 계산 없이 이미지를 다시 쓰는 memory-bound 연산 → 시간이 **옮기는 바이트 수에 비례**(FP16 2바이트 vs INT8 1바이트). 4주차 이론이 숫자로 맞음
3. **"0 µs" = 합쳐짐(fusion), 시간은 덩어리의 마지막 층에 몰아서 표시**
   - FP32: `Conv` 0 / `Sigmoid` 0 / `Mul` 1.33 ms → Conv+SiLU가 연산 하나
   - INT8: `Conv` 404 µs / `Sigmoid` 0 / `Mul` 241 µs → Sigmoid만 합쳐짐
   - 그래서 "Mul이 느리다"가 아니라 "합쳐진 덩어리가 이만큼"으로 읽기. `model.0` 블록: FP32 1.33 ms vs INT8 0.65 ms
4. **층 수 244 vs 251**: INT8에 양자화 변환 층이 더 붙음

- 층별 µs는 따로 잰 값이라 합이 전체 지연과 딱 맞지 않을 수 있음 → 상대적 크기로 볼 것


## job 기록
| job | ID | 비고 |
|---|---|---|
| FP32 compile | `jp08l3l05` | `yolov8n_fixed.onnx` |
| INT8 compile | `jgj6eze1p` | `yolov8n-int8_fixed.onnx` |
| INT8 profile | `j571x06q5` | 위 결과 |
| FP32 profile | `jg97wjdv5` | 위 결과 |

## 📖 논문 훑기 · PerCom 2026 On-Modem DNN
"Beyond Communication: On-Modem DNN Inference and Training for Home Appliances" (Insung Jung · LG전자, Seulki Lee · KAIST)
- **무엇을**: 가전의 와이파이 모뎀 칩에서 DNN 추론 + 학습까지. LG 세탁기에 실제로 올려서 남은 세탁 시간 예측, 불균형(UE) 예측
- **왜**: 가전의 80~90%는 네트워크에 연결되지 않아서 모뎀이 놀고 있음
- **어떤 칩**: ARM Cortex-M4, RAM 2MB, Flash 4MB. Orange Pi 5(8GB)와 RAM만 약 4,000배 차이. 학습 메모리를 바이트 단위로 줄임(Table III)
