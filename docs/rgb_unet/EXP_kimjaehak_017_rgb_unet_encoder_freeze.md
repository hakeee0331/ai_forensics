# RGB U-Net 사전학습 특징 보존 실험

- 작성자: kimjaehak / 실행·기록: Codex(사용자 승인 로컬 실행)
- 날짜: 2026-11-30 / 상태: 실행·저장 출력 검토 완료, 위치 검출 개선 불충분
- [노트북](../../notebooks/rgb_unet/EXP_kimjaehak_017_rgb_unet_encoder_freeze.ipynb)
- 기준: [013 정상 포함 학습](EXP_kimjaehak_013_rgb_unet_normal_control.md)

## 가설과 설정

AutoSplice에 전체 특징을 맞추면서 다른 생성기의 조작을 정상으로 처리하는 경향이 강화됐을 가능성을 점검함. ImageNet 특징을 보존해 일반화가 달라지는지 비교함. 특정 원인을 입증한 것은 아님.

[Ojha et al., CVPR 2023](https://openaccess.thecvf.com/content/CVPR2023/html/Ojha_Towards_Universal_Fake_Image_Detectors_That_Generalize_Across_Generative_Models_CVPR_2023_paper.html)은 사전학습 CLIP 특징을 이용한 이미지 단위 생성 이미지 분류를 다룸. 이번 실험은 그 아이디어를 참고한 ImageNet ResNet 기반 픽셀 분할이며 해당 논문 결과의 재현이 아님.

| 항목 | frozen_encoder | last_stage |
| --- | --- | --- |
| 인코더 | ImageNet ResNet50 전체 고정 | 마지막 stage만 학습 |
| 인코더 BatchNorm 통계 | 모두 고정 | 마지막 stage만 갱신 |
| 디코더·출력층 | 학습, lr 1e-4 | 동일 |
| 마지막 stage lr | 해당 없음 | 1e-5 |
| 학습 파라미터 | 9,012,945 | 23,977,681 |

두 조건 모두 013과 동일한 학습 전 초기 가중치에서 시작함. 013의 학습된 부모 모델을 사용하는 015·016과 다름. 배치 조작 12장·정상 4장, Q75 4:2:0, 크롭256·stride16·좌우반전, BCE+이미지별 Dice, Adam, 182 step/epoch, 최대30 epoch, patience5임. AutoSplice val 조작 F1로 선택하고 임계값0.5를 고정함. 선택 후 AutoSplice test 1,233장·CocoGlide 1,024장을 평가함.

CocoGlide는 학습·검증·임계값 선택에 사용하지 않음. 이미 본 외부 결과를 바탕으로 설계한 탐색적 후속이며 독립된 최종 일반화 입증과 구분함. 기존 기본 비교 규약을 대체하지 않음. 전체 인코더 학습의 기준값은 013 normal25를 사용하며 이미 완료한 실험을 재실행하지 않음.

## 실행·보관

013·015·016과 같은 전용 가상환경·MPS를 사용함. 공통 코드·분할·가중치·설정 해시는 출력에 기록함. 매 epoch마다 고정 영역의 가중치와 BatchNorm 통계가 초기값과 같은지 검사함.

합성 CPU 입력에서 두 고정 정책의 gradient 범위와 가중치·통계 보존을 확인함. 실제 MPS 순전파·역전파와 고정 상태 보존도 확인했고 학습·외부 평가·저장 출력 검토를 마침.

체크포인트는 `models/checkpoints/rgb_unet/EXP_kimjaehak_017_rgb_unet_encoder_freeze/<조건>/best.pt`, `last.pt`에 보관함. 가상환경·캐시와 별도이며 Drive 업로드는 하지 않음.

## 학습·선택 결과 — 2026-11-30 / Codex

| 조건 | 종료 epoch | 선택 epoch | val F1 | val IoU | val 정상 오탐률 |
| --- | ---: | ---: | ---: | ---: | ---: |
| frozen_encoder | 20 | 15 | 0.801847 | 0.696553 | 0.105603 |
| last_stage | 18 | 13 | 0.798576 | 0.696261 | 0.091836 |

학습 곡선에서 손실은 감소하고 검증 F1은 약0.8에서 정체함. 정상 오탐 감소만으로 외부 위치 검출 개선을 단정하지 않음. 외부 결과를 아래에 기록함.

## 전체 평가 결과

각 조건 AutoSplice test1,233장·CocoGlide1,024장, 총4,514회 평가함. JPEG100·90·75는 AutoSplice 원본 품질 이름이며 최종 입력은 Q75임. 조작 이미지별 F1·IoU·AUC 평균과 정상 이미지별 픽셀 오탐률 평균을 분리함.

| 조건 | 데이터 | 원본·입력 | 종류 | 수 | F1 | IoU | 정상 오탐률 | 정밀도 | 재현율 | AUC |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| frozen_encoder | AutoSplice | JPEG100 | manipulated | 335 | 0.817008 | 0.721693 | 해당 없음 | 0.801428 | 0.883884 | 0.949662 |
| frozen_encoder | AutoSplice | JPEG75 | manipulated | 335 | 0.821043 | 0.726490 | 해당 없음 | 0.802128 | 0.888932 | 0.951091 |
| frozen_encoder | AutoSplice | JPEG90 | manipulated | 335 | 0.826368 | 0.732854 | 해당 없음 | 0.798072 | 0.903761 | 0.954871 |
| frozen_encoder | AutoSplice | normal | normal | 228 | 해당 없음 | 해당 없음 | 0.100723 | 해당 없음 | 해당 없음 | 해당 없음 |
| frozen_encoder | CocoGlide | PNG_to_JPEG100_444_to_Q75_420 | manipulated | 512 | 0.367739 | 0.279262 | 해당 없음 | 0.546577 | 0.362351 | 0.752842 |
| frozen_encoder | CocoGlide | PNG_to_JPEG100_444_to_Q75_420 | normal | 512 | 해당 없음 | 해당 없음 | 0.072710 | 해당 없음 | 해당 없음 | 해당 없음 |
| last_stage | AutoSplice | JPEG100 | manipulated | 335 | 0.805997 | 0.713302 | 해당 없음 | 0.837427 | 0.822730 | 0.946871 |
| last_stage | AutoSplice | JPEG75 | manipulated | 335 | 0.809279 | 0.717202 | 해당 없음 | 0.837683 | 0.826891 | 0.948240 |
| last_stage | AutoSplice | JPEG90 | manipulated | 335 | 0.820629 | 0.729534 | 해당 없음 | 0.841486 | 0.843601 | 0.951223 |
| last_stage | AutoSplice | normal | normal | 228 | 해당 없음 | 해당 없음 | 0.087642 | 해당 없음 | 해당 없음 | 해당 없음 |
| last_stage | CocoGlide | PNG_to_JPEG100_444_to_Q75_420 | manipulated | 512 | 0.359977 | 0.277764 | 해당 없음 | 0.548581 | 0.344609 | 0.772628 |
| last_stage | CocoGlide | PNG_to_JPEG100_444_to_Q75_420 | normal | 512 | 해당 없음 | 해당 없음 | 0.062117 | 해당 없음 | 해당 없음 | 해당 없음 |

**위치 검출 개선이 충분하지 않음.** 013 normal25의 CocoGlide F1 0.344451·IoU 0.273659보다 F1은 조금 높지만 정상 오탐률 0.051389도 함께 증가함. 조작 전용 기준의 F1 0.404708·IoU 0.321632보다 낮음. AutoSplice Q100 F1도 013 normal25의 0.856413보다 낮음.

## 차이의 범위

CocoGlide 원본 ID를 맞춘 이미지별 차이를 seed42로 2,000회 bootstrap함. 이미지 표본 변동만 반영하며 학습 시드 변동은 반영하지 못함.

| 조건−기준 | 지표 | 평균 차이 | 95% 구간 |
| --- | --- | ---: | --- |
| last_stage−frozen_encoder | f1 | -0.007762 | [-0.022034, +0.006300] |
| last_stage−frozen_encoder | iou | -0.001498 | [-0.013269, +0.010601] |
| last_stage−frozen_encoder | fpr | -0.010593 | [-0.016394, -0.004792] |
| frozen_encoder−normal25 | f1 | +0.023287 | [+0.005750, +0.041786] |
| frozen_encoder−normal25 | iou | +0.005603 | [-0.008643, +0.021232] |
| frozen_encoder−normal25 | fpr | +0.021321 | [+0.012377, +0.030494] |
| last_stage−normal25 | f1 | +0.015526 | [-0.005066, +0.035697] |
| last_stage−normal25 | iou | +0.004105 | [-0.012531, +0.020398] |
| last_stage−normal25 | fpr | +0.010728 | [+0.001756, +0.019994] |
| frozen_encoder−manip_only | f1 | -0.036970 | [-0.054789, -0.019855] |
| frozen_encoder−manip_only | iou | -0.042369 | [-0.057906, -0.027025] |
| frozen_encoder−manip_only | fpr | -0.041787 | [-0.054164, -0.029963] |
| last_stage−manip_only | f1 | -0.044732 | [-0.065211, -0.025200] |
| last_stage−manip_only | iou | -0.043868 | [-0.061055, -0.027223] |
| last_stage−manip_only | fpr | -0.052380 | [-0.064934, -0.040231] |

## 크기·위치·정성 분석

| 조건 | CocoGlide 면적 | 수 | F1 | IoU |
| --- | --- | ---: | ---: | ---: |
| frozen_encoder | 10% 이하 | 192 | 0.149703 | 0.099915 |
| frozen_encoder | 10~30% | 154 | 0.405566 | 0.299985 |
| frozen_encoder | 30% 초과 | 166 | 0.584831 | 0.467475 |
| last_stage | 10% 이하 | 192 | 0.145960 | 0.101438 |
| last_stage | 10~30% | 154 | 0.375662 | 0.275921 |
| last_stage | 30% 초과 | 166 | 0.592962 | 0.483417 |

빈 예측은 frozen_encoder43장·last_stage76장, F1=0은95장·127장, 재현율0.1 미만은176장·204장임.

- frozen_encoder: 예측 면적을 고정한 균등 무작위 위치 기대 F1 0.179437, 실제 F1 0.367739.
- last_stage: 예측 면적을 고정한 균등 무작위 위치 기대 F1 0.170032, 실제 F1 0.359977.

원본 쌍 예측 차이 AUC는 frozen_encoder0.712663·last_stage0.694878임. 정상 원본을 사용하는 진단이며 단일 이미지 모델 성능이 아님. train 평균 마스크 기준선은 F1 0.338518·IoU 0.226907·정상 오탐률 0.399185로 이전과 같음.

학습 곡선·고정 표본4쌍·train 평균 마스크 그림을 확인함. 표본은 이전과 같은 seed42의 ID임.

| ID | frozen_encoder F1 | last_stage F1 | 관찰 |
| --- | ---: | ---: | --- |
| 146363 | 0.007330 | 0.278830 | 마지막 단계 학습에서 우산 양끝 일부를 검출하지만 대부분 누락함 |
| 320632 | 0.066454 | 0.096510 | 큰 얼룩말 편집의 하단·작은 부분만 반응함 |
| 426253 | 0.865071 | 0.853203 | 키보드 교체는 검출함. 정상 오븐의 오탐은 마지막 단계 학습에서 줄어듦 |
| 504439 | 0.452962 | 0.551525 | 양쪽 편집 일부를 찾지만 왼쪽 누락이 큼. 정상 이미지의 오른쪽 귀 부근 오탐도 남음 |

## 재현·체크포인트

macOS26.6.2 arm64, MPS float32, Python3.12.13, torch2.15.0, torchvision0.29.2, NumPy2.5.5, Pillow13.0.0, pandas3.1.1, scikit-learn1.9.1. 코드 셀8개 실행·저장, 오류0개, 그림3개를 확인함. 기존 노트북·공통 코드·분할은 변경하지 않음.

- 기준 커밋: `c2d4c420da40eb0bc4822350ddd2c5c007212140`.
- 초기 모델 SHA-256: `1fa3ed52d21941083cc9673476ef67be021c5eef48e723fa42241b36cd61ba47`.
- 설정 SHA-256: `6efd3d0f1d167644a5a730c7906e704551be1983e581e560a4f57e0254da4f58`.
- ZIP·공통 코드·분할·ImageNet 해시는 준비 셀에 기록함. 013과 동일함.

| 조건 | 파일 | epoch | SHA-256 |
| --- | --- | ---: | --- |
| frozen_encoder | best.pt | 15 | `f2c2659222bda74a598eeaf23eccbb3f390ecb594be34c9b0b08bd10bf3f424a` |
| frozen_encoder | last.pt | 20 | `928b03996c173f487687e9305496334e2e28bbf208a7dafd34226b35290a7f36` |
| last_stage | best.pt | 13 | `06be57c8cf1c952f589678f0c4ee65dc0b22dba4b6179606d7ddd72ff815a4ef` |
| last_stage | last.pt | 18 | `07c9738b9715188c3a9255f7b02e7d51fa7c3bcde580b31df791e73c6c97b874` |

보존 노트북 SHA-256: `992727f58886f2b5789ab02adfb666f430868ec592f73adf72d6cfeb35b48e55`.

단일 학습 시드·기존 train–val 근접 중복 한 쌍·반복된 외부 테스트 관찰의 한계는 013과 동일함. 팀원 검토는 미확인임.

## 결론·후속

ImageNet 인코더를 고정하거나 마지막 단계만 학습해도 CocoGlide 위치 검출 문제는 해결되지 않음. 이미지 분류용 일반 특징의 보존만으로 충분하다는 근거는 얻지 못함. [019](EXP_kimjaehak_019_rgb_unet_noiseprint.md)에서 학습된 Noiseprint++를 고정된 입력 추출기로 사용해 RGB 대조군과 비교함.
