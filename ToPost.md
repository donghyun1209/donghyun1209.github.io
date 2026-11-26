# 6주차 노트 (11/25~) · LPCVC 2026 트랙 뜯어보기

## 준비
- 새 폴더 `~/WorkSpace/lpcvc` + 새 venv(`uv venv`), qai-hub `0.59.0`. 1~5주차와 분리
- 샘플 3개를 `lpcvc/samples/track{1,2,3}`에 clone (세 저장소 모두 마지막 커밋 2026-07-29)
- 대회 본선(3/1~4/30)은 끝났고, 지금은 **Open Submission**만 열려 있음 (Track 1·2 "Ongoing until further notice", Track 3은 11/2 마감)

## 세 트랙 한눈에

| | Track 1 · 이미지→텍스트 검색 | Track 2 · 영상 행동 인식 | Track 3 · AI 생성 이미지 탐지 |
|---|---|---|---|
| 하는 일 | 이미지 1장에 맞는 설명문 찾기 | 16프레임 클립 → 운동 동작 분류 (92클래스) | 진짜/AI 판정 + 8개 기준별 근거를 JSON으로 |
| 샘플 모델 | OpenAI CLIP (이미지·텍스트 인코더 2개) | ResNet-(2+1)D | Qwen2-VL-2B (VLM) |
| 1단계 (통과 조건) | 두 인코더 합쳐 **35 ms** 미만 | **34 ms** 미만 | **15 TPS** 이상 |
| 2단계 (순위) | Recall@Top10 | 정확도 (top-1) | 탐지 + 설명 점수 |
| 대상 기기 | 본선 XR2 Gen 2 (6월 폐기) → Open은 `Samsung Galaxy S22 (Family)` | `Dragonwing IQ-9075 EVK` (IoT 보드) | Snapdragon 8 Elite Gen5 |
| 데이터 | 샘플 ~50장 / 테스트 ~300장 | QEVD (Open 리더보드는 **다른 데이터셋**) | 샘플 Drive |
| 제출 | compile job 공유 + 폼 | compile job 공유 + 폼 | 파일 묶음(.bin, tokenizer, inputs.json) |

- 1단계는 "빠르면 통과", 순위는 **정확도만**. 지연시간을 더 줄여도 점수는 안 오름 → 한계선 아래에서 정확도를 최대한 끌어올리는 게임
- Track 3는 QPM 튜토리얼·AIMET·1.8 GB 샘플이 필요하고 Open도 닫힘 → 연습용으로는 제외

## 문서 vs 샘플 코드: 입력 형식

### Track 1
| | 문서 | 샘플 코드 |
|---|---|---|
| 이미지 | `1x3x224x224` float32, /255만 (정규화 X) | `img_processing.py` 동일 |
| 텍스트 | `1x77` **int32** | `text_processing.py`는 int32, `compile_and_profile.py`는 `((1, 77), "int64")` |
| 기기 | Open: S22 (Family) | `compile_and_profile.py`는 폐기된 `XR2 Gen 2 (Proxy)` 그대로 |

### Track 2: 샘플 안에서도 엇갈림
| 위치 | 입력 shape | 정규화 |
|---|---|---|
| 문서 | `(1, 3, 16, 112, 112)` NCTHW | mean/std 적용 |
| `video_processing.py` (전처리) | `(1, 3, 16, 112, 112)` NCTHW | **안 함** |
| `run_inference.py` ONNX 경로 | `(B, C, T, H, W)` NCTHW | — |
| `compile_and_profile.py` | `(B, T, H, W, C)` **NTHWC** | — |
| `run_inference.py` 기본값 | `IS_DLC_CHANNEL_LAST = True` ("공식 .bin은 channel-last") | — |
| README 5d | "example_export.py의 .bin은 channel-first라 **False로 두라**" | — |

- 전처리: 짧은 쪽 128×171로 resize → 가운데 112×112 crop → float32 [0,1]. 정규화는 모델 안에서
- README 권장 경로는 `example_export.py` (qai_hub_models의 공식 compile 경로). 수동 `torch.onnx.export` → `compile_and_profile.py`보다 기기 정확도가 "훨씬 좋았다"고 함
- 11/25 메모에 적어둔 "샘플은 (1,16,112,112,3) + normalize 없음"은 `compile_and_profile.py`와 `IS_DLC_CHANNEL_LAST=True` 쪽 얘기. **channel-last인지 아닌지는 실제로 compile한 모델의 입력 shape을 보고 정해야 함** → 7주차에 compile job의 입력 spec 확인

## 연습할 트랙: Track 1 (이미지→텍스트 검색)
- 고른 이유: 학습 없이 모델 교체·양자화로 개선 가능 / 대상 기기가 Galaxy S22라 5주차 경험이 이어짐 / Track 2는 layout·프레임 수·SDK 버전 함정이 이미 여럿