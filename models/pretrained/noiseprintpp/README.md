# Noiseprint++ 사전학습 가중치

[TruFor 공식 저장소](https://github.com/grip-unina/TruFor)의 Noiseprint++ 가중치임. TruFor 전체 검출 모델의 가중치가 아님. [019 실험](../../../docs/rgb_unet/EXP_kimjaehak_019_rgb_unet_noiseprint.md)에서 고정된 추가 입력 추출기로 사용함.

- 저장소 commit: `ae54475df6f41a491d7615100feb19263dec13f7`.
- [원본 파일](https://raw.githubusercontent.com/grip-unina/TruFor/ae54475df6f41a491d7615100feb19263dec13f7/TruFor_train_test/pretrained_models/noiseprint%2B%2B/noiseprint%2B%2B.th).
- 로컬 파일: `noiseprintpp.pt`. 원본 바이트 그대로이며 확장자만 변경함.
- 크기: 2,267,965 bytes.
- SHA-256: `51c153596efecdfc9bdff1b961d63855b943e6a8fd37083cc7499e60b36dd8bf`.
- 모델: RGB 3채널 → 17층 DnCNN → 1채널 특징, 파라미터 557,249개.

가중치는 Git에서 제외하며 가상환경·캐시를 지워도 이 위치에 남음. Colab에서 사용할 경우 [공유 Drive 반영 절차](../README.md)를 따름. 이번 로컬 작업에서 Drive 업로드는 수행하지 않음.

저작자: Image Processing Research Group, University Federico II of Naples (GRIP-UNINA). [라이선스 원문](LICENSE.txt)의 비영리·정보 목적 사용, 고지 보존과 결과 공개 시 원저자 인용 조건을 유지함. [Guillaro et al., TruFor, CVPR 2023](https://arxiv.org/abs/2212.10957)을 인용함. 새 사용 목적은 라이선스 원문을 확인해야 함.

이 가중치의 사전학습 사진 전체와 프로젝트 데이터의 중복은 확인하지 못함. 우리 실험의 학습 데이터 구분과 사전학습 중복 검토를 구분함.

원 구현 저작권 고지: Copyright (c) 2023 Image Processing Research Group of University Federico II of Naples ('GRIP-UNINA'). All rights reserved. This work should only be used for nonprofit purposes.
