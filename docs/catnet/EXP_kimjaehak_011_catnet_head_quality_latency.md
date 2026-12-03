# 005 출력층 모델의 CocoGlide JPEG 품질·추론 시간 평가

- 작성자 kimjaehak, 준비일 2026-11-30. 상태는 **005 체크포인트 미확보로 보류 · 추론 미실행**.
- [011 실행 노트북](../../notebooks/catnet/EXP_kimjaehak_011_catnet_head_quality_latency.ipynb) · [005 원 실험](EXP_kimjaehak_005_catnet_transfer_learning.md) · [010 사전학습 모델·면적 분석](EXP_kimjaehak_010_catnet_area_quality_latency.md)

## 체크포인트와 입력

공유 Drive의 `AI_Forensics/project/models/checkpoints/catnet/EXP_kimjaehak_005_catnet_transfer_learning_best.pt`를 사용함. SHA-256은 `0162d5b9e6b606820db14910cf2740e526c042b6118b70c1a2d7de7b3787075e`임. 로컬에서 010과 같은 장치로 실행할 때는 프로젝트의 `models/checkpoints/catnet/`에 같은 이름으로 배치함.

Colab은 [공통 실행 안내](../workflow.md)의 데이터 ZIP 두 개, 분할 CSV와 `__init__.py`가 포함된 공통 스크립트, 공식 초기 가중치 `AI_Forensics/project/models/pretrained/catnet/CAT_full_v2.pth.tar`를 사용함. 공통 스크립트 변경은 없음. 로컬은 [009의 실행 환경](../local_analysis/README.md)을 사용함.

## 실행과 확인할 출력

1. 새 커널에서 노트북을 열고 위에서부터 실행함. Colab에서는 GPU를 선택하고 Drive를 마운트함.
2. 공식 모델에 005의 epoch 15를 strict 로드함. 가중치·공식 코드·공통 파일 해시와 체크포인트에 저장된 val 표본의 재로드 예측 오차를 출력함.
3. CocoGlide 정상·조작 각 512장의 PNG를 품질별로 독립 변환함. 4:4:4와 임계값 0.5를 고정함. Q100은 005의 저장 점수와 대조함. 각 품질의 평균 F1·IoU·정상 픽셀 오탐률, 전처리 포함 지연 시간, 조작 면적별 집계를 출력함. Q90·75를 포함한 새 평가 3,072건에서 세 품질의 파일 목록과 개수를 확인함.
4. 실행 출력을 저장함. 010·011의 시간이 직접 비교 가능한지는 실행 장치·라이브러리·측정 범위를 함께 확인함.

원본 가중치가 확보되지 않으면 005의 새 Q90·75 점수와 추론 시간은 미측정으로 남김. [010](EXP_kimjaehak_010_catnet_area_quality_latency.md)에 있는 005 면적별 결과는 원 실험에 저장된 이미지별 혼동행렬을 사용함.
