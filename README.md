# 2026_AMET

PhysiCar 차량에서 카메라 영상과 LiDAR 거리 정보를 결합해 조향을 예측하고, 주황색 주행선의 굽힘과 전방 장애물 거리에 따라 속도를 제어하는 주행 시스템입니다. 저장소에는 Python 추론 코드, 실행 스크립트, 학습된 모델이 들어 있습니다.

## 동작 방식

| 단계 | 처리 내용 |
| --- | --- |
| 출발 신호 인식 | 카메라 오른쪽 영역에서 HSV 색상과 원형도를 검사합니다. 초록 원형 신호가 3프레임 연속 검출되면 출발합니다. 기본 설정에서는 신호가 없어도 20초 뒤 주행을 시작합니다. |
| 센서 융합 조향 | 카메라 CNN과 LiDAR MLP의 특징을 결합합니다. ONNX 모델이 속도·조향·전방 거리 추정치를 출력하며, 조향을 차량 제어에 사용하고 나머지 출력은 상태 로그에 표시합니다. |
| 커브·장애물 감속 | 영상의 주황색 주행선에 2차 곡선을 맞춰 굽힘을 추정합니다. LiDAR는 전방 통로의 점을 군집화해 가까운 장애물까지의 거리를 계산합니다. 각 조건의 제한 속도 중 낮은 값을 적용하고 가속은 점진적으로 반영합니다. |
| 센서 상태 반영 | 별도 스레드에서 LiDAR를 수집합니다. 첫 유효 스캔을 받기 전에는 정지 상태를 유지하고, 최신 스캔이 0.30초를 넘기면 주행 속도를 0.80 m/s 이하로 제한합니다. |

```mermaid
flowchart LR
    A["초록 신호 확인 또는 대기 시간 경과"] --> B["카메라·LiDAR 수집"]
    B --> C["ONNX 추론"]
    B --> D["커브·장애물에 따른 속도 계산"]
    C -->|조향| E["PhysiCar API"]
    D -->|속도| E
```

## 실행

Python 3과 카메라·LiDAR·속도·조향을 제공하는 PhysiCar HTTP API가 필요합니다. 기본 API 주소는 `http://localhost:8000`입니다. ONNX Runtime의 CPU 실행 공급자로 추론합니다.

```bash
python3 -m pip install numpy opencv-python onnxruntime requests
GREEN_TIMEOUT=0 bash run.sh
```

위 예제는 초록 신호가 확인될 때까지 기다립니다. `bash run.sh`의 기본 대기 시간은 20초이며, `Ctrl+C`로 종료하면 코드가 차량에 정지 명령을 보냅니다.

| 실행 옵션 | 설명 |
| --- | --- |
| `--base-url` | PhysiCar API 주소를 변경합니다. |
| `--model` | 사용할 ONNX 모델 경로를 지정합니다. 기본값은 `models_ver13/model.onnx`입니다. |
| `--green-timeout` | 자동 출발까지의 대기 시간(초)을 지정합니다. `0`이면 신호를 계속 기다립니다. `run.sh`에서는 `GREEN_TIMEOUT`으로도 지정할 수 있습니다. |

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| [`run.sh`](run.sh) | 주행 프로그램 실행과 출발 대기 시간 설정 |
| [`drive_ver13_1.py`](drive_ver13_1.py) | 센서 수집, 출발 신호 판정, ONNX 추론, 속도 계획 및 차량 명령 전송 |
| [`models_ver13/model.onnx`](models_ver13/model.onnx) | 주행용 모델. 160×120 BGR 영상과 73개 구간으로 요약한 LiDAR 거리 벡터를 입력으로 받습니다. |
| [`models_ver13/`](models_ver13/)의 `model.pt`, `model_best.pt` | PyTorch 체크포인트 |


## 🔄 시스템 구성도

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#e3f2fd", "primaryTextColor": "#00579f", "primaryBorderColor": "#d6dfe5", "lineColor": "#999999", "fontFamily": "sans-serif", "fontSize": "18px"}, "flowchart": {"curve": "rounded", "nodeSpacing": 45, "rankSpacing": 55}}}%%

flowchart TD
    A("run.sh 실행") --> B("차량 정지 · 모델 로드")
    B --> C("초록 원형 신호 대기")
    C -->|"3회 연속 검출 또는 기본 20초 경과"| D("주행 시작")

    D --> E("카메라 영상")
    D --> F("LiDAR")

    E --> G("카메라 CNN")
    E --> H("주황색 선 굽힘 분석")

    F --> I("LiDAR 신경망")
    F --> J("전방 장애물 거리 계산")

    G --> K("특징 결합 · 조향 예측")
    I --> K

    H --> L("속도 제한 계산")
    J --> L

    K --> M("최종 조향")
    L --> N("가속 제한 적용 · 최종 속도")

    M --> O("차량 API에 명령 전송")
    N --> O

    classDef default fill:#e3f2fd,stroke:#d6dfe5,stroke-width:1.5px,color:#00579f,font-weight:bold;
    linkStyle default stroke:#999999,stroke-width:1.5px;
```
