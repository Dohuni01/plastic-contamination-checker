# plastic-contamination-checker

컨베이어 벨트 위의 플라스틱 그릇이 음식물로 오염됐는지 찾아내는 모델입니다.
학습 데이터는 NVIDIA Omniverse로 만든 합성 이미지이고, Isaac Sim에서 로봇팔이 오염된 그릇을 골라내는 과정까지 연결했습니다.

NIPA-NVIDIA AI 전문가 과정에서 2명이 진행한 팀 프로젝트입니다.

![탐지 결과](docs/images/detection.png)

[시연 영상](https://www.youtube.com/watch?v=GeqZw-C0jCM) · [발표 자료](Contamination-Chcker.pptx)

## 왜 만들었나

분리수거 시설의 자석, 풍력, 광학 선별기는 재질은 구분해도 음식물이 묻었는지는 알지 못합니다.
오염된 그릇을 카메라로 먼저 골라낼 수 있는지 확인해 보고 싶었습니다.

## 흐름

```mermaid
flowchart LR
  A[Omniverse Replicator<br/>합성 이미지 5,147장] --> B[YOLOv8s 학습]
  B --> C[TensorRT 변환]
  C --> D[Isaac Sim<br/>컨베이어 + Franka 로봇팔]
```

그릇의 위치를 찾으면서 `clean_plate`와 `dirty_plate`로 나누는 객체 탐지 모델입니다.
전체의 약 4분의 1은 병이 섞인 장면으로 만들어, 다른 물체가 그릇을 가리는 경우도 학습시켰습니다.

## 결과

검증 이미지 1,545장, 그릇 3,344개로 잰 값입니다. **검증 이미지도 합성 이미지입니다.**

| 구분 | Precision | Recall | mAP50 | mAP50-95 |
|---|---|---|---|---|
| 전체 | 99.7% | 99.4% | 99.5% | 99.3% |
| dirty_plate | 99.7% | 99.7% | 99.5% | 99.4% |
| clean_plate | 99.7% | 99.2% | 99.5% | 99.3% |

<img src="docs/images/confusion_matrix.png" width="480" alt="혼동 행렬">

추론 시간은 같은 이미지 한 장에서 PyTorch 33.0ms, TensorRT 4.3ms였습니다. 한 장만 잰 값이라 정확한 속도 비교는 아닙니다.

## 한계

- 실제 사진으로는 평가하지 않았습니다. 합성 이미지끼리는 조명과 재질이 비슷해서, 위 수치를 실제 현장의 성능으로 볼 수 없습니다.
- 학습용과 검증용을 같은 방식으로 만든 이미지에서 무작위로 나눴습니다. 새로운 배경이나 그릇 모양에서는 성능이 떨어질 수 있습니다.
- 오염 모양의 종류가 적습니다.

다음에 한다면 실제 그릇 사진을 모아 평가용으로만 따로 두고, 합성 데이터만으로 어디까지 되는지부터 재겠습니다.

## 역할

- **김도훈**: 라벨 변환, YOLOv8s 학습과 평가 (`dirty_clean.ipynb`)
- **팀원**: 합성 데이터 생성 (`Synthetic_Data_Generation.ipynb`), TensorRT 변환 (`tensorrt_run.ipynb`), 로봇 시뮬레이션 (`mysystem.ipynb`)

## 파일

| 파일 | 내용 | 다시 실행할 수 있나 |
|---|---|---|
| `best.pt` | 학습된 YOLOv8s 가중치 | 가능 |
| `dirty_clean.ipynb` | 라벨 변환, 학습, 평가 | 데이터셋이 없어 기록만 볼 수 있음 |
| `tensorrt_run.ipynb` | TensorRT 변환과 추론 | NVIDIA GPU 필요. 마지막 단계의 `omniverse_iteration` 모듈은 없음 |
| `Synthetic_Data_Generation.ipynb` | 합성 데이터 생성 | Isaac Sim과 USD 파일 필요 (USD 파일은 없음) |
| `mysystem.ipynb` | 시뮬레이션 전체 제어 | 위와 같음 |

## 모델 써 보기

```bash
git clone https://github.com/Dohuni01/plastic-contamination-checker.git
cd plastic-contamination-checker
pip install ultralytics
yolo predict model=best.pt source=사진.jpg
```

결과는 `runs/detect/predict`에 저장됩니다.
