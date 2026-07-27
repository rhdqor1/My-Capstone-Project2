# 🌙 엣지 디바이스 기반 초고속 야간 객체 인식 시스템 (Fast Night Vision AI)

## 📌 프로젝트 개요
본 프로젝트는 조도가 극히 낮은 야간 환경에서도 객체를 실시간으로 정확하게 인식하기 위한 AI 파이프라인 최적화 포트폴리오입니다. 
무거운 파이토치(PyTorch) 환경을 벗어나 **ONNX 변환 및 최적화**를 진행하였으며, 엣지 디바이스(Jetson Orin Nano 등) 및 제한된 GPU 환경에서도 딜레이 없는 실시간 영상 처리를 구현하는 것을 목표로 하였습니다.

## 📊 시스템 개념도 및 업무 흐름
> 프로젝트의 전체적인 구조와 데이터 파이프라인 흐름입니다.

![시스템 개념도](system_architecture.png)
![업무 흐름도](Work_flow_chart.png)

## 🚀 핵심 기술 및 최적화 성과 (Core Technologies & Optimization)
* **Zero-DCE (ONNX):** 딥러닝 기반 저조도 영상 화질 개선. 모델 경량화(Simplifier) 및 고정 사이즈 할당을 통해 연산 속도 극대화.
* **YOLO11 Nano:** 개선된 영상에서 즉각적인 객체 탐지 및 바운딩 박스 처리.
* **ONNX Runtime (CUDA):** 기존 OpenCV DNN 모듈의 CPU 연산 병목을 해결하기 위해 ONNX Runtime 기반의 GPU(CUDA) 가속 추론 엔진 도입, **실시간 프레임(FPS) 대폭 향상.**

## 📁 파일 구성
* `test_ir_yolo.py` : 메인 파이프라인 실행 코드 (Zero-DCE 및 YOLO 직렬화, 병목 제거 완료)
* `zero-dce_pp.onnx` / `.data` : 다림질(Simplifier) 최적화가 완료된 영상 개선 모델
* `yolo11n.pt` : 객체 탐지 모델
* `requirements.txt` : 구동 필수 패키지 목록 (ONNX Runtime-GPU 포함)

## 🛠️ 실행 방법 (How to Run)
1. 본 저장소를 클론(Clone)합니다.
2. 터미널에서 필수 라이브러리를 설치합니다.
   ```bash
   pip install -r requirements.txt

3. GPU 가속을 활용하여 파이프라인을 실행합니다.
Bash
python test_ir_yolo.py

📸 실행 화면 (Demo & Performance)
ONNX Runtime 및 GPU(CUDA) 가속을 적용하여 영상 개선 프로세스의 병목을 해소하고 실시간 FPS를 확보한 시연 화면입니다.
<img width="1920" height="1152" alt="고양이" src="https://github.com/user-attachments/assets/522ab6b6-f5d0-482d-9f43-886f9d2328d9" />
한계점 및 향후 개선 방향 (Limitations & Future Work)
객체 오인식 문제 (데이터셋 종속성): 시연에 사용된 YOLO11 기본 모델은 COCO 데이터셋(80개 클래스)으로 사전 학습되어 있어, 멧돼지 등 야생 동물 클래스가 부재합니다. 이로 인해 미학습 객체를 형태가 유사한 다른 객체(새, 오렌지 등)로 추론하는 한계가 있습니다.
해결 방안: 본 프로젝트의 핵심 성과인 '실시간 고속 추론 파이프라인'을 유지한 상태에서, 추후 타겟 환경(야생동물 탐지, 보안 구역 등)에 맞춘 커스텀 데이터셋(Custom Dataset)을 구축하고 파인튜닝(Fine-tuning)을 진행하면 즉각적으로 상용화 수준의 정확도를 확보할 수 있습니다.
