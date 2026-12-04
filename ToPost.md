# 7주차 노트 (12/3~) · LPCVC 샘플 기준점 잡기

## 흐름
| 단계 | 파일 | 하는 일 |
|---|---|---|
| ① 설치 | `samples/track1/requirements.txt` | torch 2.11, qai-hub 0.56, qai-hub-models 0.52 |
| ② 데이터 | `samples/track1/dataset/` | 샘플 Drive에서 이미지 56장 + `img_list.csv` + `txt_list.csv` (문장 211개) |
| ③ export | `samples/track1/export_onnx.py` (샘플 그대로) | CLIP → 이미지·텍스트 인코더 ONNX 2개 |
| ④ compile·profile | `compile_profile.py` (새로 작성) | S22로 compile → profile, 지연시간 합 35 ms 판정, `jobs/`에 기록 |
| ⑤ 업로드 | `samples/track1/upload_dataset.py` (샘플 그대로) | 이미지 float32 `/255`, 문장 토큰 int32 → AI Hub 데이터셋 2개 |
| ⑥ inference | `inference_eval.py` (새로 작성) | S22에서 임베딩 받아 Recall@10 계산 |

## 결과: 샘플 기준점 (Galaxy S22 (Family), `qnn_dlc`)
| | 지연시간 | 기기 입력 |
|---|---|---|
| 이미지 인코더 | 16.53 ms | `(1,3,224,224)` float32 |
| 텍스트 인코더 | 4.39 ms | `(1,77)` int32 |
| **합계** | **20.92 ms** (35 ms 미만, 통과) | |
| **Recall@10** (샘플 56장) | **0.869** | |

- 버전: AI Hub `aihub-2026.11.20.0`, QNN SDK 2.51.0 (profile 결과에는 SDK 버전이 없어서 job 로그에서 찾음)
- 참고: 2026 Track 1 1위 Recall 0.627 / 16.3 ms. **숨겨진 테스트셋 점수라 샘플 Recall과 직접 비교는 안 됨**
- 순위는 정확도만 봄. 35 ms까지 14 ms 여유 → 더 큰 모델에 쓸 여지

## job 기록
| job | ID | 비고 |
|---|---|---|
| 이미지 compile | `jp46zo9q5` | S22, `qnn_dlc --truncate_64bit_io` |
| 텍스트 compile | `j5w0jvlzp` | 〃 |
| 이미지 profile | `jp1krlnkg` | 16.53 ms |
| 텍스트 profile | `jp8dl9jz5` | 4.39 ms |
| 이미지 데이터셋 | `d78zmqww7` | 56장 |
| 텍스트 데이터셋 | `d7mgrpzv7` | 211문장 |
| 이미지 inference | `jg97616l5` | |
| 텍스트 inference | `jp1krlr2g` | Recall@10 0.869 |

## 제출 흐름 (12/4, 실제 제출은 안 함)
| 순서 | 하는 일 | 확인 |
|---|---|---|
| ① 공유 | 이미지·텍스트 **compile job 둘 다** `job.modify_sharing(add_emails=["lowpowervision@gmail.com"])` | `job.get_sharing()`에 주소가 보이면 성공 |
| ② 폼 | 팀 이름 / 등록할 때 쓴 대표 이메일 / Image encoder Compile Job ID / Text encoder Compile Job ID (모두 필수) | 모델을 바꿀 때마다 폼도 새로 제출 |
| ③ 채점 | 주최 측 서버가 job ID로 모델을 가져가 숨겨진 데이터로 평가 | 리더보드 |

- ①과 ② 중 하나라도 빠지면 채점되지 않음
- 공유하면 job에 딸린 모델·데이터셋도 같이 공유됨
- 지금 기준점 job 2개(`jp46zo9q5`, `j5w0jvlzp`)는 공유 안 된 상태
- 채점 주기: 공식 문서는 "전날 낸 것 중 마지막 제출만 하루 1번", 11/25 메모는 하루 2번. 2027 시작할 때 다시 확인

### 2027 Track 1 (Object Retrieval)과 비교
| | 2026 | 2027 |
|---|---|---|
| 제출 방식 | 공유 + 폼 | 같음 (인코더 2개의 compile job ID) |
| 기기 | Galaxy S22 (Family) | Arduino VENTUNO Q |
| 인코더 | 이미지 / 텍스트 | 쿼리(이미지 + 클래스 이름) / 갤러리 이미지 |
| 이미지 입력 | `1x3x224x224` | `1x3x512x512` |
| 지연시간 기준 | 35 ms | 샘플 솔루션 기준으로 정함 (숫자 미공개) |

## 📖 논문 훑기 · LPCVC 2025 우승 솔루션
"Evaluation of Winning Solutions of 2025 Low Power Computer Vision Challenge" ([arXiv 2604.19054](https://arxiv.org/abs/2604.19054), 5~9쪽)

| 트랙 | 기준 모델 → 1등 | 1등이 바꾼 것 |
|---|---|---|
| 1 이미지 분류 | 정확도 0.692 → 0.974 / 0.419 → 1.612 ms | MobileCLIP으로 교체, 이미지 인코더의 층을 합쳐 2 ms 안에 맞춤 |
| 2 텍스트로 분할 | mIoU 0.461 → 0.532 / 863.4 → 515.8 ms | 가벼운 어텐션, 해상도 600, 데이터 추가 |
| 3 깊이 추정 | F-score 62.37 → 83.14 / 24.1 → 30.4 ms | 연산 합치기로 시간을 벌고 해상도를 조절 |

- **공통점**: 새 모델을 만들지 않고 이미 있는 모델을 고쳐 씀
- **연산 합치기**: 정규화와 conv는 둘 다 선형이라 conv 하나로 누를 수 있음. `(x - m) × s` 다음 `w·x + b` → `(w·s)·x + (b - w·s·m)`
- **해상도 고르기**: 제한 시간 34 ms 안에서 F-score가 제일 높은 434×322
- **이미지 인코더만 줄인 이유**: 시간 제한 때문. 텍스트는 한 번만 계산해 두면 되므로 그대로 둠
- **시간은 줄일수록 좋은 게 아니라 제한 안에서 쓰는 것**: Track 1·3의 1등은 기준 모델보다 느림

### 9주차에 시도할 것
1. **CLIP 정규화 넣기**: 샘플 `export_onnx.py`에 mean/std 정규화가 빠져 있음. 재학습 없음
2. **더 큰 CLIP 모델 쓰기**: 35 ms까지 남는 14 ms를 정확도에 씀
3. **연산·층 합치기**: 큰 모델이 35 ms를 넘을 때
