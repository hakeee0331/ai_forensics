# CLIP RN50

022의 공간 인코더 초기값임. 학습된 U-Net 체크포인트와 별도로 보관함. 가상환경 삭제 대상이 아니며 가중치는 Git에 포함하지 않음.

- [OpenAI 공식 저장소](https://github.com/openai/CLIP), commit `d05afc436d78f1c48dc0dbf8e5980a9d471f35f6`.
- [RN50.pt 공식 배포](https://openaipublic.azureedge.net/clip/models/afeb0e10f9e5a86da6080e35cf09123aca3b358a0c3e3b6c78a7b63bc04b6762/RN50.pt), 255,827,503 bytes.
- SHA-256: `afeb0e10f9e5a86da6080e35cf09123aca3b358a0c3e3b6c78a7b63bc04b6762`.
- Copyright (c) 2021 OpenAI. [MIT License](LICENSE.txt)를 함께 보존함.

공식 가중치를 CPU에서 열고 시각 인코더의 합성곱·BatchNorm 가중치를 float32로 사용함. 텍스트 인코더와 attention pooling은 학습·추론에 사용하지 않음. 022 노트북에 필요한 공간 인코더와 U-Net 구현이 포함돼 있어 CLIP 패키지를 따로 설치하지 않음.

채널 정규화는 공식 평균·표준편차를 사용함. 픽셀 분할을 위해 공식224 리사이즈·센터크롭 대신 프로젝트의256 학습 크롭과 원해상도 평가를 사용함. 공식 CLIP 이미지 분류 사용법과 같은 입력 파이프라인이 아님. 사전학습 이미지와 평가 자료의 중복은 미확인임.

학습 설정·선택 epoch·U-Net 체크포인트 경로는 [022 보고서](../../../docs/rgb_unet/EXP_kimjaehak_022_rgb_unet_clip_encoder.md)를 따름. Drive 업로드는 수행하지 않음.
