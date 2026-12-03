# 실험 결과

- CAT-Net v2의 단일 이미지 확인과 AutoSplice test·CocoGlide 전체 2,257장 평가, 저장된 그림 18개 검토를 마쳤다(2026-11-20).
- U-Net의 작은 배치 학습 동작 확인과 세 U-Net 기본 비교(kimjihwan 002~004, 2026-11-24, L4)를 마쳤다. CAT-Net 005·006의 학습·평가는 저장 출력 검토를 마쳤다(2026-11-22). 006은 학습 개선에 실패해 파인튜닝한 CAT-Net과의 비교는 아직 없다. 평가 함수 사용 예제, 데이터 EDA, 전처리 실데이터 검증은 Colab 실행·저장 출력 검토를 완료했다(2026-11-17~18).
- T05에서 기존 분할 유지를 확정했다. 검증 점수와 체크포인트 선택을 해석할 때 train–val에 같은 사진 1쌍이 있음을 고려한다. [분할 결정](../scripts/splits/README.md#분할-유지-결정--2026-11-24) 설명용 예측의 계산값은 모델 점수표에 넣지 않는다.
- T06의 공통 비교 규약 확정과 팀원 검증은 남아 있다.

## 평가 조건

AutoSplice는 [고정 분할 CSV](../scripts/splits/autosplice_seed42.csv)를 사용하고 CocoGlide는 외부 테스트용으로 유지한다. 공통 평가 규약 전체는 아직 미정이며, 임계값·해상도·후처리·집계의 세부 조건은 T06에서 확정한다. 공통 함수는 TP·FP·FN·TN과 개별 지표만 계산하고, 분모가 0이면 해당 지표는 `None`을 반환한다. 정상·조작 이미지 구분과 이미지별 평균은 노트북에서 처리한다. 조작 이미지의 F1·IoU와 정상 이미지의 픽셀 오탐률을 분리해 평균하는 안을 검토 중이다.

점수는 0~1 범위로 기록하고 표시 자릿수를 맞춘다. 정상 이미지가 없는 평가에서는 오탐률을 `미측정`으로 표시한다. 평가 조건이 다른 결과는 별도 표로 분리한다. 조건에는 데이터셋·분할 식별자, 해상도·임계값·후처리, 원본 또는 명시된 JPEG 품질 등을 포함한다. ELA 재압축 품질은 입력의 JPEG 평가 품질과 별개로 기록한다.

## 모델 실험

004는 임계값 0.5·원본 해상도에서 이미지별 점수를 평균함. 정상 원본은 품질별로 중복 집계하지 않음. CocoGlide 입력은 PNG→JPEG100·4:4:4이며 원본 PNG를 그대로 사용한 평가가 아님. 아래 오탐률은 정상 이미지별 **픽셀 오탐률의 평균**임. 사전학습 데이터 중복 검토와 일부 런타임 해시 확인은 남아 있으며, 상세한 입력 조건·그림·재현 한계는 [004 보고서](catnet/EXP_kimjaehak_004_catnet_pretrained_evaluation.md)에 기록함. T12는 진행 중임.

kimjihwan 002~004는 AutoSplice train 조작 이미지(JPEG100, 정상 제외)로 학습한 ResNet-50 U-Net이며, 손실 `bce_dice`, 시드 42, L4에서 실행함(실행 시점에 A100 미할당, 세 U-Net은 같은 L4로 통일). 평가는 004와 같은 조건(임계값 0.5, 원본 해상도, `pad_image`·`unpad_image`, 이미지별 평균)임. 002는 손실 세 조건 중 val로 선택된 `bce_dice`만 표에 넣었고 나머지는 보고서에 있음. U-Net은 AutoSplice로 학습했고 CAT-Net 004는 사전학습 모델이라 학습 조건이 다름.

| 실험·보고서 | 모델 | 데이터셋·분할 | 평가 조건 | 조작/정상 수 | Pixel F1 | IoU | 정상 픽셀 오탐률 | 상태 | 노트북 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [004](catnet/EXP_kimjaehak_004_catnet_pretrained_evaluation.md) | CAT-Net v2 사전학습 | AutoSplice test | JPEG100, 임계값 0.5 | 335 / 0 | 0.881532 | 0.804299 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/catnet/EXP_kimjaehak_004_catnet_pretrained_evaluation.ipynb) |
| [004](catnet/EXP_kimjaehak_004_catnet_pretrained_evaluation.md) | CAT-Net v2 사전학습 | AutoSplice test | JPEG90, 임계값 0.5 | 335 / 0 | 0.804874 | 0.717161 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/catnet/EXP_kimjaehak_004_catnet_pretrained_evaluation.ipynb) |
| [004](catnet/EXP_kimjaehak_004_catnet_pretrained_evaluation.md) | CAT-Net v2 사전학습 | AutoSplice test | JPEG75, 임계값 0.5 | 335 / 0 | 0.402828 | 0.320014 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/catnet/EXP_kimjaehak_004_catnet_pretrained_evaluation.ipynb) |
| [004](catnet/EXP_kimjaehak_004_catnet_pretrained_evaluation.md) | CAT-Net v2 사전학습 | AutoSplice test | 정상 JPEG 원본, 임계값 0.5 | 0 / 228 | 해당 없음 | 해당 없음 | 0.146428 | 완료: 저장 출력 확인 | [노트북](../notebooks/catnet/EXP_kimjaehak_004_catnet_pretrained_evaluation.ipynb) |
| [004](catnet/EXP_kimjaehak_004_catnet_pretrained_evaluation.md) | CAT-Net v2 사전학습 | CocoGlide external_test | PNG→JPEG100, 4:4:4, 임계값 0.5 | 512 / 0 | 0.363874 | 0.287961 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/catnet/EXP_kimjaehak_004_catnet_pretrained_evaluation.ipynb) |
| [004](catnet/EXP_kimjaehak_004_catnet_pretrained_evaluation.md) | CAT-Net v2 사전학습 | CocoGlide external_test | PNG→JPEG100, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.166143 | 완료: 저장 출력 확인 | [노트북](../notebooks/catnet/EXP_kimjaehak_004_catnet_pretrained_evaluation.ipynb) |
| [kimjihwan 002](rgb_unet/EXP_kimjihwan_002_rgb_unet_loss_compare.md) | RGB U-Net (bce_dice) | AutoSplice test | JPEG100, 임계값 0.5 | 335 / 0 | 0.968899 | 0.941057 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_kimjihwan_002_rgb_unet_loss_compare.ipynb) |
| [kimjihwan 002](rgb_unet/EXP_kimjihwan_002_rgb_unet_loss_compare.md) | RGB U-Net (bce_dice) | AutoSplice test | JPEG90, 임계값 0.5 | 335 / 0 | 0.278731 | 0.186072 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_kimjihwan_002_rgb_unet_loss_compare.ipynb) |
| [kimjihwan 002](rgb_unet/EXP_kimjihwan_002_rgb_unet_loss_compare.md) | RGB U-Net (bce_dice) | AutoSplice test | JPEG75, 임계값 0.5 | 335 / 0 | 0.005337 | 0.002859 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_kimjihwan_002_rgb_unet_loss_compare.ipynb) |
| [kimjihwan 002](rgb_unet/EXP_kimjihwan_002_rgb_unet_loss_compare.md) | RGB U-Net (bce_dice) | AutoSplice test | 정상 JPEG 원본, 임계값 0.5 | 0 / 228 | 해당 없음 | 해당 없음 | 0.000570 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_kimjihwan_002_rgb_unet_loss_compare.ipynb) |
| [kimjihwan 002](rgb_unet/EXP_kimjihwan_002_rgb_unet_loss_compare.md) | RGB U-Net (bce_dice) | CocoGlide external_test | PNG→JPEG100, 4:4:4, 임계값 0.5 | 512 / 0 | 0.360052 | 0.257634 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_kimjihwan_002_rgb_unet_loss_compare.ipynb) |
| [kimjihwan 002](rgb_unet/EXP_kimjihwan_002_rgb_unet_loss_compare.md) | RGB U-Net (bce_dice) | CocoGlide external_test | PNG→JPEG100, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.970198 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_kimjihwan_002_rgb_unet_loss_compare.ipynb) |
| [kimjihwan 003](ela_unet/EXP_kimjihwan_003_ela_unet_baseline.md) | ELA U-Net | AutoSplice test | JPEG100, 임계값 0.5 | 335 / 0 | 0.957054 | 0.921905 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/ela_unet/EXP_kimjihwan_003_ela_unet_baseline.ipynb) |
| [kimjihwan 003](ela_unet/EXP_kimjihwan_003_ela_unet_baseline.md) | ELA U-Net | AutoSplice test | JPEG90, 임계값 0.5 | 335 / 0 | 0.000959 | 0.000514 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/ela_unet/EXP_kimjihwan_003_ela_unet_baseline.ipynb) |
| [kimjihwan 003](ela_unet/EXP_kimjihwan_003_ela_unet_baseline.md) | ELA U-Net | AutoSplice test | JPEG75, 임계값 0.5 | 335 / 0 | 0.008440 | 0.004907 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/ela_unet/EXP_kimjihwan_003_ela_unet_baseline.ipynb) |
| [kimjihwan 003](ela_unet/EXP_kimjihwan_003_ela_unet_baseline.md) | ELA U-Net | AutoSplice test | 정상 JPEG 원본, 임계값 0.5 | 0 / 228 | 해당 없음 | 해당 없음 | 0.012541 | 완료: 저장 출력 확인 | [노트북](../notebooks/ela_unet/EXP_kimjihwan_003_ela_unet_baseline.ipynb) |
| [kimjihwan 003](ela_unet/EXP_kimjihwan_003_ela_unet_baseline.md) | ELA U-Net | CocoGlide external_test | PNG→JPEG100, 4:4:4, 임계값 0.5 | 512 / 0 | 0.359235 | 0.254559 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/ela_unet/EXP_kimjihwan_003_ela_unet_baseline.ipynb) |
| [kimjihwan 003](ela_unet/EXP_kimjihwan_003_ela_unet_baseline.md) | ELA U-Net | CocoGlide external_test | PNG→JPEG100, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.941426 | 완료: 저장 출력 확인 | [노트북](../notebooks/ela_unet/EXP_kimjihwan_003_ela_unet_baseline.ipynb) |
| [kimjihwan 004](rgb_ela_unet/EXP_kimjihwan_004_rgb_ela_unet_baseline.md) | RGB+ELA U-Net | AutoSplice test | JPEG100, 임계값 0.5 | 335 / 0 | 0.971787 | 0.946339 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_004_rgb_ela_unet_baseline.ipynb) |
| [kimjihwan 004](rgb_ela_unet/EXP_kimjihwan_004_rgb_ela_unet_baseline.md) | RGB+ELA U-Net | AutoSplice test | JPEG90, 임계값 0.5 | 335 / 0 | 0.004701 | 0.002771 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_004_rgb_ela_unet_baseline.ipynb) |
| [kimjihwan 004](rgb_ela_unet/EXP_kimjihwan_004_rgb_ela_unet_baseline.md) | RGB+ELA U-Net | AutoSplice test | JPEG75, 임계값 0.5 | 335 / 0 | 0.007563 | 0.004829 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_004_rgb_ela_unet_baseline.ipynb) |
| [kimjihwan 004](rgb_ela_unet/EXP_kimjihwan_004_rgb_ela_unet_baseline.md) | RGB+ELA U-Net | AutoSplice test | 정상 JPEG 원본, 임계값 0.5 | 0 / 228 | 해당 없음 | 해당 없음 | 0.000934 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_004_rgb_ela_unet_baseline.ipynb) |
| [kimjihwan 004](rgb_ela_unet/EXP_kimjihwan_004_rgb_ela_unet_baseline.md) | RGB+ELA U-Net | CocoGlide external_test | PNG→JPEG100, 4:4:4, 임계값 0.5 | 512 / 0 | 0.361080 | 0.258603 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_004_rgb_ela_unet_baseline.ipynb) |
| [kimjihwan 004](rgb_ela_unet/EXP_kimjihwan_004_rgb_ela_unet_baseline.md) | RGB+ELA U-Net | CocoGlide external_test | PNG→JPEG100, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.975726 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_004_rgb_ela_unet_baseline.ipynb) |

실험·보고서 열에는 개별 보고서 링크를, 노트북 열에는 대응하는 노트북 링크를 넣는다. 미실행·실패·미측정 항목을 0으로 기록하지 않는다. 노트북 출력·보고서·이 표의 숫자는 일치해야 한다.

## U-Net JPEG 증강·추가 실험 — 2026-11-25

kimjihwan 005·007·008은 004와 같은 모델·손실·학습 예산(최대 30 epoch, patience 5, 시드 42)에 학습 조건을 하나씩 더한 실험이며 T4에서 실행함(004는 L4). 대표 모델은 val 조작 F1의 JPEG100·90·75 평균이 가장 높은 epoch(`best_mean`)이고, 004와 같은 기준(val JPEG100 F1)으로 고른 epoch의 결과는 각 보고서에 있음. 평가는 004와 같은 조건이며 CocoGlide는 PNG를 JPEG 100·90·75(4:4:4)로 변환해 평가함. 위치 정보 진단(픽셀 AUC, 마스크 섞기 F1, 정상·조작 쌍 차이 AUC)은 각 보고서에 있음.

- 005: 제안서 4-3의 JPEG 품질 증강(70~100). Drive 용량 초과로 epoch 10 체크포인트를 잃었고, 표의 숫자는 노트북 출력임. 공유 폴더의 005 체크포인트는 epoch 3이므로 쓰지 않음.
- 009: 005를 같은 설정(설정 해시 `ef6315f99363`)으로 다시 실행해 체크포인트를 확보함. 조작 F1이 005와 ±0.007 이내로 재현됨. 이후 분석(010·011)과 "JPEG 증강 U-Net"의 대표 결과는 009를 씀. 공유 폴더의 JPEG 증강 체크포인트는 `EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun_best.pt`(epoch 11)임.
- 007·008: 제안서 이후의 추가 실험이며 CocoGlide 테스트 결과를 보고 설계한 탐색적 결과임. 007은 압축 격자 깨기를 의도했으나 짧은 변 256 이미지에서 적용되지 않아 사실상 "005 + 정상 이미지 포함"임. 008은 격자 깨기를 고쳐 007과 그것만 다름.
- 004의 CocoGlide JPEG90·75는 004 체크포인트로 005 노트북에서 평가함(JPEG100 재평가는 004 저장값과 일치).

| 실험·보고서 | 모델 | 데이터셋·분할 | 평가 조건 | 조작/정상 수 | Pixel F1 | IoU | 정상 픽셀 오탐률 | 상태 | 노트북 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [kimjihwan 004](rgb_ela_unet/EXP_kimjihwan_004_rgb_ela_unet_baseline.md) | RGB+ELA U-Net (005 노트북에서 재평가) | CocoGlide external_test | PNG→JPEG90, 4:4:4, 임계값 0.5 | 512 / 0 | 0.170326 | 0.112671 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.ipynb) |
| [kimjihwan 004](rgb_ela_unet/EXP_kimjihwan_004_rgb_ela_unet_baseline.md) | RGB+ELA U-Net (005 노트북에서 재평가) | CocoGlide external_test | PNG→JPEG90, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.265555 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.ipynb) |
| [kimjihwan 004](rgb_ela_unet/EXP_kimjihwan_004_rgb_ela_unet_baseline.md) | RGB+ELA U-Net (005 노트북에서 재평가) | CocoGlide external_test | PNG→JPEG75, 4:4:4, 임계값 0.5 | 512 / 0 | 0.236084 | 0.158642 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.ipynb) |
| [kimjihwan 004](rgb_ela_unet/EXP_kimjihwan_004_rgb_ela_unet_baseline.md) | RGB+ELA U-Net (005 노트북에서 재평가) | CocoGlide external_test | PNG→JPEG75, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.280365 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.ipynb) |
| [kimjihwan 005](rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.md) | RGB+ELA U-Net + JPEG 증강 (epoch 10) | AutoSplice test | JPEG100, 임계값 0.5 | 335 / 0 | 0.913669 | 0.866156 | 해당 없음 | 완료: 저장 출력 확인, 체크포인트 소실, 009로 재실행 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.ipynb) |
| [kimjihwan 005](rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.md) | RGB+ELA U-Net + JPEG 증강 (epoch 10) | AutoSplice test | JPEG90, 임계값 0.5 | 335 / 0 | 0.787214 | 0.689238 | 해당 없음 | 완료: 저장 출력 확인, 체크포인트 소실, 009로 재실행 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.ipynb) |
| [kimjihwan 005](rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.md) | RGB+ELA U-Net + JPEG 증강 (epoch 10) | AutoSplice test | JPEG75, 임계값 0.5 | 335 / 0 | 0.793707 | 0.698656 | 해당 없음 | 완료: 저장 출력 확인, 체크포인트 소실, 009로 재실행 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.ipynb) |
| [kimjihwan 005](rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.md) | RGB+ELA U-Net + JPEG 증강 (epoch 10) | AutoSplice test | 정상 JPEG 원본, 임계값 0.5 | 0 / 228 | 해당 없음 | 해당 없음 | 0.322640 | 완료: 저장 출력 확인, 체크포인트 소실, 009로 재실행 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.ipynb) |
| [kimjihwan 005](rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.md) | RGB+ELA U-Net + JPEG 증강 (epoch 10) | CocoGlide external_test | PNG→JPEG100, 4:4:4, 임계값 0.5 | 512 / 0 | 0.364916 | 0.262162 | 해당 없음 | 완료: 저장 출력 확인, 체크포인트 소실, 009로 재실행 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.ipynb) |
| [kimjihwan 005](rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.md) | RGB+ELA U-Net + JPEG 증강 (epoch 10) | CocoGlide external_test | PNG→JPEG100, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.957112 | 완료: 저장 출력 확인, 체크포인트 소실, 009로 재실행 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.ipynb) |
| [kimjihwan 005](rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.md) | RGB+ELA U-Net + JPEG 증강 (epoch 10) | CocoGlide external_test | PNG→JPEG90, 4:4:4, 임계값 0.5 | 512 / 0 | 0.357515 | 0.261167 | 해당 없음 | 완료: 저장 출력 확인, 체크포인트 소실, 009로 재실행 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.ipynb) |
| [kimjihwan 005](rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.md) | RGB+ELA U-Net + JPEG 증강 (epoch 10) | CocoGlide external_test | PNG→JPEG90, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.505091 | 완료: 저장 출력 확인, 체크포인트 소실, 009로 재실행 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.ipynb) |
| [kimjihwan 005](rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.md) | RGB+ELA U-Net + JPEG 증강 (epoch 10) | CocoGlide external_test | PNG→JPEG75, 4:4:4, 임계값 0.5 | 512 / 0 | 0.400454 | 0.293651 | 해당 없음 | 완료: 저장 출력 확인, 체크포인트 소실, 009로 재실행 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.ipynb) |
| [kimjihwan 005](rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.md) | RGB+ELA U-Net + JPEG 증강 (epoch 10) | CocoGlide external_test | PNG→JPEG75, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.491406 | 완료: 저장 출력 확인, 체크포인트 소실, 009로 재실행 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_005_rgb_ela_unet_jpeg_aug.ipynb) |
| [kimjihwan 009](rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.md) | RGB+ELA U-Net + JPEG 증강, 005 재실행 (epoch 11) | AutoSplice test | JPEG100, 임계값 0.5 | 335 / 0 | 0.916282 | 0.869295 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.ipynb) |
| [kimjihwan 009](rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.md) | RGB+ELA U-Net + JPEG 증강, 005 재실행 (epoch 11) | AutoSplice test | JPEG90, 임계값 0.5 | 335 / 0 | 0.780643 | 0.682253 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.ipynb) |
| [kimjihwan 009](rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.md) | RGB+ELA U-Net + JPEG 증강, 005 재실행 (epoch 11) | AutoSplice test | JPEG75, 임계값 0.5 | 335 / 0 | 0.796193 | 0.701682 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.ipynb) |
| [kimjihwan 009](rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.md) | RGB+ELA U-Net + JPEG 증강, 005 재실행 (epoch 11) | AutoSplice test | 정상 JPEG 원본, 임계값 0.5 | 0 / 228 | 해당 없음 | 해당 없음 | 0.285221 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.ipynb) |
| [kimjihwan 009](rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.md) | RGB+ELA U-Net + JPEG 증강, 005 재실행 (epoch 11) | CocoGlide external_test | PNG→JPEG100, 4:4:4, 임계값 0.5 | 512 / 0 | 0.364662 | 0.261353 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.ipynb) |
| [kimjihwan 009](rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.md) | RGB+ELA U-Net + JPEG 증강, 005 재실행 (epoch 11) | CocoGlide external_test | PNG→JPEG100, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.956066 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.ipynb) |
| [kimjihwan 009](rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.md) | RGB+ELA U-Net + JPEG 증강, 005 재실행 (epoch 11) | CocoGlide external_test | PNG→JPEG90, 4:4:4, 임계값 0.5 | 512 / 0 | 0.381099 | 0.279986 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.ipynb) |
| [kimjihwan 009](rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.md) | RGB+ELA U-Net + JPEG 증강, 005 재실행 (epoch 11) | CocoGlide external_test | PNG→JPEG90, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.473472 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.ipynb) |
| [kimjihwan 009](rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.md) | RGB+ELA U-Net + JPEG 증강, 005 재실행 (epoch 11) | CocoGlide external_test | PNG→JPEG75, 4:4:4, 임계값 0.5 | 512 / 0 | 0.417120 | 0.308880 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.ipynb) |
| [kimjihwan 009](rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.md) | RGB+ELA U-Net + JPEG 증강, 005 재실행 (epoch 11) | CocoGlide external_test | PNG→JPEG75, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.443637 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_009_rgb_ela_unet_jpeg_aug_rerun.ipynb) |
| [kimjihwan 007](rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 (epoch 14) | AutoSplice test | JPEG100, 임계값 0.5 | 335 / 0 | 0.933075 | 0.885618 | 해당 없음 | 완료: 저장 출력 확인, 격자 깨기 미적용 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.ipynb) |
| [kimjihwan 007](rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 (epoch 14) | AutoSplice test | JPEG90, 임계값 0.5 | 335 / 0 | 0.811570 | 0.721106 | 해당 없음 | 완료: 저장 출력 확인, 격자 깨기 미적용 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.ipynb) |
| [kimjihwan 007](rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 (epoch 14) | AutoSplice test | JPEG75, 임계값 0.5 | 335 / 0 | 0.804796 | 0.713913 | 해당 없음 | 완료: 저장 출력 확인, 격자 깨기 미적용 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.ipynb) |
| [kimjihwan 007](rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 (epoch 14) | AutoSplice test | 정상 JPEG 원본, 임계값 0.5 | 0 / 228 | 해당 없음 | 해당 없음 | 0.050651 | 완료: 저장 출력 확인, 격자 깨기 미적용 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.ipynb) |
| [kimjihwan 007](rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 (epoch 14) | CocoGlide external_test | PNG→JPEG100, 4:4:4, 임계값 0.5 | 512 / 0 | 0.366923 | 0.262798 | 해당 없음 | 완료: 저장 출력 확인, 격자 깨기 미적용 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.ipynb) |
| [kimjihwan 007](rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 (epoch 14) | CocoGlide external_test | PNG→JPEG100, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.921624 | 완료: 저장 출력 확인, 격자 깨기 미적용 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.ipynb) |
| [kimjihwan 007](rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 (epoch 14) | CocoGlide external_test | PNG→JPEG90, 4:4:4, 임계값 0.5 | 512 / 0 | 0.384882 | 0.281475 | 해당 없음 | 완료: 저장 출력 확인, 격자 깨기 미적용 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.ipynb) |
| [kimjihwan 007](rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 (epoch 14) | CocoGlide external_test | PNG→JPEG90, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.637361 | 완료: 저장 출력 확인, 격자 깨기 미적용 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.ipynb) |
| [kimjihwan 007](rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 (epoch 14) | CocoGlide external_test | PNG→JPEG75, 4:4:4, 임계값 0.5 | 512 / 0 | 0.400238 | 0.293281 | 해당 없음 | 완료: 저장 출력 확인, 격자 깨기 미적용 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.ipynb) |
| [kimjihwan 007](rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 (epoch 14) | CocoGlide external_test | PNG→JPEG75, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.599730 | 완료: 저장 출력 확인, 격자 깨기 미적용 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_007_rgb_ela_unet_grid_break.ipynb) |
| [kimjihwan 008](rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 + 격자 깨기 (epoch 4) | AutoSplice test | JPEG100, 임계값 0.5 | 335 / 0 | 0.834792 | 0.751244 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.ipynb) |
| [kimjihwan 008](rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 + 격자 깨기 (epoch 4) | AutoSplice test | JPEG90, 임계값 0.5 | 335 / 0 | 0.781299 | 0.681671 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.ipynb) |
| [kimjihwan 008](rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 + 격자 깨기 (epoch 4) | AutoSplice test | JPEG75, 임계값 0.5 | 335 / 0 | 0.783002 | 0.683608 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.ipynb) |
| [kimjihwan 008](rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 + 격자 깨기 (epoch 4) | AutoSplice test | 정상 JPEG 원본, 임계값 0.5 | 0 / 228 | 해당 없음 | 해당 없음 | 0.120172 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.ipynb) |
| [kimjihwan 008](rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 + 격자 깨기 (epoch 4) | CocoGlide external_test | PNG→JPEG100, 4:4:4, 임계값 0.5 | 512 / 0 | 0.414937 | 0.306906 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.ipynb) |
| [kimjihwan 008](rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 + 격자 깨기 (epoch 4) | CocoGlide external_test | PNG→JPEG100, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.526806 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.ipynb) |
| [kimjihwan 008](rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 + 격자 깨기 (epoch 4) | CocoGlide external_test | PNG→JPEG90, 4:4:4, 임계값 0.5 | 512 / 0 | 0.432842 | 0.324973 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.ipynb) |
| [kimjihwan 008](rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 + 격자 깨기 (epoch 4) | CocoGlide external_test | PNG→JPEG90, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.327006 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.ipynb) |
| [kimjihwan 008](rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 + 격자 깨기 (epoch 4) | CocoGlide external_test | PNG→JPEG75, 4:4:4, 임계값 0.5 | 512 / 0 | 0.437423 | 0.330402 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.ipynb) |
| [kimjihwan 008](rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.md) | RGB+ELA U-Net + JPEG 증강 + 정상 이미지 + 격자 깨기 (epoch 4) | CocoGlide external_test | PNG→JPEG75, 4:4:4, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.310730 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_kimjihwan_008_rgb_ela_unet_grid_break_fixed.ipynb) |

### Q75 재저장 입력 교차 평가 — 2026-11-29

[kimjihwan 010](rgb_ela_unet/EXP_kimjihwan_010_q75_input_cross_eval.md)은 학습 없이 004·009·007·008의 대표 체크포인트를 byhyun 003과 같은 Q75(4:2:0) 재저장 입력으로 평가함(CocoGlide는 PNG→JPEG100·4:4:4→Q75). 위 표의 팀 기준 입력과 조건이 다르므로 섞어 비교하지 않음. byhyun 값은 각 보고서의 값임.

| 지표 | 004 | 009 | 007 | 008 | byhyun 003 RGB | byhyun 004 RGB+노이즈 | byhyun 006 RGB+ELA |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AutoSplice JPEG100 / 90 / 75 F1 | 0.0015 / 0.0006 / 0.0054 | 0.7950 / 0.7921 / 0.7973 | 0.7981 / 0.8037 / 0.8048 | 0.7742 / 0.7799 / 0.7830 | 0.8484 / 0.8539 / 0.8497 | 0.8591 / 0.8616 / 0.8602 | 0.8005 / 0.8076 / 0.8011 |
| AutoSplice 정상 픽셀 오탐률 | 0.0008 | 0.2841 | 0.0494 | 0.1174 | 0.2237 | 0.2513 | 0.3135 |
| CocoGlide 조작 F1 | 0.0122 | 0.4310 | 0.3282 | 0.4182 | 0.4165 | 0.4492 | 0.4152 |
| CocoGlide 정상 픽셀 오탐률 | 0.0067 | 0.1798 | 0.0929 | 0.1236 | 0.1116 | 0.1270 | 0.1570 |
| CocoGlide 쌍 차이 AUC | 0.4992 | 0.6688 | 0.6835 | 0.6698 | 0.7469 | 0.7403 | 미계산 |

004는 입력의 압축 이력만 바꾸자 예측이 거의 사라져(AutoSplice·CocoGlide F1 0.002·0.012), AutoSplice 압축 지름길 의존이 직접 확인됨. 증강 모델들도 Q75 입력에서는 CocoGlide 정상 오탐률이 0.09~0.18로 내려감.

## CAT-Net 학습 결과 — 2026-11-22

005·006은 A100에서 같은 환경·설정 서명·데이터 목록으로 실행함. 공통 평가 조건은 004와 같이 임계값 0.5·원본 해상도·이미지별 평균이며 CocoGlide는 PNG→JPEG100·4:4:4임. 004와 GPU·수치 연산 설정은 다름. 각 노트북의 2,257행 혼동행렬에서 평균을 재검산함.

**005는 epoch 15 출력부 학습 모델, 006은 학습 개선 실패로 선택한 epoch 0 사전학습 모델임. 006을 파인튜닝 성능으로 비교하면 안 됨.** 각 보고서에 학습 이력·환경·체크포인트 해시·그림 검토를 기록함. Drive 보관·팀원 시각 검토 확인은 남아 있음. [학습·보관 안내](catnet_training.md)를 참고함.

| 실험·보고서 | 평가 모델 | 데이터·조건 | 조작/정상 수 | Pixel F1 | IoU | 정상 픽셀 오탐률 | 노트북 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [005](catnet/EXP_kimjaehak_005_catnet_transfer_learning.md) | 출력부 학습 epoch 15 | AutoSplice JPEG100 | 335 / 0 | 0.927879 | 0.875235 | 해당 없음 | [노트북](../notebooks/catnet/EXP_kimjaehak_005_catnet_transfer_learning.ipynb) |
| [005](catnet/EXP_kimjaehak_005_catnet_transfer_learning.md) | 출력부 학습 epoch 15 | AutoSplice JPEG90 | 335 / 0 | 0.492831 | 0.410191 | 해당 없음 | [노트북](../notebooks/catnet/EXP_kimjaehak_005_catnet_transfer_learning.ipynb) |
| [005](catnet/EXP_kimjaehak_005_catnet_transfer_learning.md) | 출력부 학습 epoch 15 | AutoSplice JPEG75 | 335 / 0 | 0.018991 | 0.011797 | 해당 없음 | [노트북](../notebooks/catnet/EXP_kimjaehak_005_catnet_transfer_learning.ipynb) |
| [005](catnet/EXP_kimjaehak_005_catnet_transfer_learning.md) | 출력부 학습 epoch 15 | AutoSplice original | 0 / 228 | 해당 없음 | 해당 없음 | 0.000335 | [노트북](../notebooks/catnet/EXP_kimjaehak_005_catnet_transfer_learning.ipynb) |
| [005](catnet/EXP_kimjaehak_005_catnet_transfer_learning.md) | 출력부 학습 epoch 15 | CocoGlide PNG→JPEG100·4:4:4 | 512 / 0 | 0.326771 | 0.227717 | 해당 없음 | [노트북](../notebooks/catnet/EXP_kimjaehak_005_catnet_transfer_learning.ipynb) |
| [005](catnet/EXP_kimjaehak_005_catnet_transfer_learning.md) | 출력부 학습 epoch 15 | CocoGlide PNG→JPEG100·4:4:4 | 0 / 512 | 해당 없음 | 해당 없음 | 0.807781 | [노트북](../notebooks/catnet/EXP_kimjaehak_005_catnet_transfer_learning.ipynb) |
| [006](catnet/EXP_kimjaehak_006_catnet_finetuning.md) | 학습 전 epoch 0 | AutoSplice JPEG100 | 335 / 0 | 0.881534 | 0.804299 | 해당 없음 | [노트북](../notebooks/catnet/EXP_kimjaehak_006_catnet_finetuning.ipynb) |
| [006](catnet/EXP_kimjaehak_006_catnet_finetuning.md) | 학습 전 epoch 0 | AutoSplice JPEG90 | 335 / 0 | 0.804909 | 0.717195 | 해당 없음 | [노트북](../notebooks/catnet/EXP_kimjaehak_006_catnet_finetuning.ipynb) |
| [006](catnet/EXP_kimjaehak_006_catnet_finetuning.md) | 학습 전 epoch 0 | AutoSplice JPEG75 | 335 / 0 | 0.402966 | 0.320134 | 해당 없음 | [노트북](../notebooks/catnet/EXP_kimjaehak_006_catnet_finetuning.ipynb) |
| [006](catnet/EXP_kimjaehak_006_catnet_finetuning.md) | 학습 전 epoch 0 | AutoSplice original | 0 / 228 | 해당 없음 | 해당 없음 | 0.146547 | [노트북](../notebooks/catnet/EXP_kimjaehak_006_catnet_finetuning.ipynb) |
| [006](catnet/EXP_kimjaehak_006_catnet_finetuning.md) | 학습 전 epoch 0 | CocoGlide PNG→JPEG100·4:4:4 | 512 / 0 | 0.363896 | 0.287980 | 해당 없음 | [노트북](../notebooks/catnet/EXP_kimjaehak_006_catnet_finetuning.ipynb) |
| [006](catnet/EXP_kimjaehak_006_catnet_finetuning.md) | 학습 전 epoch 0 | CocoGlide PNG→JPEG100·4:4:4 | 0 / 512 | 해당 없음 | 해당 없음 | 0.166196 | [노트북](../notebooks/catnet/EXP_kimjaehak_006_catnet_finetuning.ipynb) |

005는 JPEG100 F1이 004의 0.881532에서 0.927879로 개선됐지만 JPEG90·75와 CocoGlide에서는 하락함. 정상 CocoGlide의 평균 픽셀 오탐률은 0.166143에서 0.807781로 증가함. JPEG75 335장 중 286장에서 예측 양성이 없고 정상 CocoGlide 512장 모두에서 오탐이 발생함. JPEG 이력에 의존한 학습 가능성은 후속 가설이며 원인 확정이 아님.

006은 epoch 1 평균 train loss 22,663.437917, epoch 1~5 val F1·IoU·정상 FPR 모두 0으로 검출 성능이 붕괴함. val loss가 학습 전보다 개선되지 않아 epoch 0으로 복원함. 저장·재로드·평가 절차의 완료와 학습 개선 실패를 구분함. 후속 조건은 train·val에서 검토하고 테스트로 임계값·학습률을 고르지 않음.

## U-Net 입력 압축 이력 통일·채널 추가 실험 — byhyun 003~006 (2026-11-29)

[byhyun 005](rgb_unet/EXP_byhyun_005_localization_diagnosis.md)는 학습 없이 003·004 체크포인트로 CocoGlide 위치 신호를 진단함(쌍 차이 AUC: 003 0.7469, 004 0.7403, 차이 −0.0066, 95% 구간 −0.0216~+0.0086). 노이즈 채널의 위치 신호 개선은 확인되지 않아 점수표에 넣지 않음. [byhyun 006](rgb_ela_unet/EXP_byhyun_006_fixed_quality_rgb_ela_unet.md)은 003에 ELA 채널(Q75 재저장 이미지에서 계산)을 더한 RGB+ELA U-Net이며 ELA 설정은 quality 90·scale 15·subsampling 2, 시드 42, best epoch 9(val F1 0.7770)임. 003 대비 AutoSplice F1이 세 품질 모두 약 0.05 낮고 CocoGlide F1은 비슷하며 정상 오탐률은 올랐음. 005·006의 설계는 003·004의 test 결과를 본 뒤 세운 탐색적 실험이며, 006의 마스크 크기별·임계값 분석은 학습 없이 test를 본 탐색적 분석이라 점수표에 넣지 않고 [보고서](rgb_ela_unet/EXP_byhyun_006_fixed_quality_rgb_ela_unet.md) 9절에 기록함. 시드 1개이므로 0.01 안팎의 차이는 해석하지 않고 입력이 다른 실험끼리 순위를 매기지 않음.

| 실험·보고서 | 모델 | 데이터셋·분할 | 평가 조건 | 조작/정상 수 | Pixel F1 | IoU | 정상 픽셀 오탐률 | 상태 | 노트북 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [byhyun 003](rgb_unet/EXP_byhyun_003_fixed_quality_rgb_unet.md) | RGB U-Net + Q75 재저장 | AutoSplice test | JPEG100, Q75 재저장, 임계값 0.5 | 335 / 0 | 0.848362 | 0.770186 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_byhyun_003_fixed_quality_rgb_unet.ipynb) |
| [byhyun 003](rgb_unet/EXP_byhyun_003_fixed_quality_rgb_unet.md) | RGB U-Net + Q75 재저장 | AutoSplice test | JPEG90, Q75 재저장, 임계값 0.5 | 335 / 0 | 0.853924 | 0.776180 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_byhyun_003_fixed_quality_rgb_unet.ipynb) |
| [byhyun 003](rgb_unet/EXP_byhyun_003_fixed_quality_rgb_unet.md) | RGB U-Net + Q75 재저장 | AutoSplice test | JPEG75, Q75 재저장, 임계값 0.5 | 335 / 0 | 0.849740 | 0.772133 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_byhyun_003_fixed_quality_rgb_unet.ipynb) |
| [byhyun 003](rgb_unet/EXP_byhyun_003_fixed_quality_rgb_unet.md) | RGB U-Net + Q75 재저장 | AutoSplice test | 정상 JPEG 원본, Q75 재저장, 임계값 0.5 | 0 / 228 | 해당 없음 | 해당 없음 | 0.223728 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_byhyun_003_fixed_quality_rgb_unet.ipynb) |
| [byhyun 003](rgb_unet/EXP_byhyun_003_fixed_quality_rgb_unet.md) | RGB U-Net + Q75 재저장 | CocoGlide external_test | PNG→JPEG100, 4:4:4, Q75 재저장, 임계값 0.5 | 512 / 0 | 0.416475 | 0.332143 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_byhyun_003_fixed_quality_rgb_unet.ipynb) |
| [byhyun 003](rgb_unet/EXP_byhyun_003_fixed_quality_rgb_unet.md) | RGB U-Net + Q75 재저장 | CocoGlide external_test | PNG→JPEG100, 4:4:4, Q75 재저장, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.111568 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_byhyun_003_fixed_quality_rgb_unet.ipynb) |
| [byhyun 004](rgb_unet/EXP_byhyun_004_noise_residual_unet.md) | RGB+노이즈 잔차 U-Net + Q75 재저장 | AutoSplice test | JPEG100, Q75 재저장, 임계값 0.5 | 335 / 0 | 0.859069 | 0.786133 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_byhyun_004_noise_residual_unet.ipynb) |
| [byhyun 004](rgb_unet/EXP_byhyun_004_noise_residual_unet.md) | RGB+노이즈 잔차 U-Net + Q75 재저장 | AutoSplice test | JPEG90, Q75 재저장, 임계값 0.5 | 335 / 0 | 0.861626 | 0.788067 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_byhyun_004_noise_residual_unet.ipynb) |
| [byhyun 004](rgb_unet/EXP_byhyun_004_noise_residual_unet.md) | RGB+노이즈 잔차 U-Net + Q75 재저장 | AutoSplice test | JPEG75, Q75 재저장, 임계값 0.5 | 335 / 0 | 0.860241 | 0.787686 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_byhyun_004_noise_residual_unet.ipynb) |
| [byhyun 004](rgb_unet/EXP_byhyun_004_noise_residual_unet.md) | RGB+노이즈 잔차 U-Net + Q75 재저장 | AutoSplice test | 정상 JPEG 원본, Q75 재저장, 임계값 0.5 | 0 / 228 | 해당 없음 | 해당 없음 | 0.251289 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_byhyun_004_noise_residual_unet.ipynb) |
| [byhyun 004](rgb_unet/EXP_byhyun_004_noise_residual_unet.md) | RGB+노이즈 잔차 U-Net + Q75 재저장 | CocoGlide external_test | PNG→JPEG100, 4:4:4, Q75 재저장, 임계값 0.5 | 512 / 0 | 0.449228 | 0.359999 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_byhyun_004_noise_residual_unet.ipynb) |
| [byhyun 004](rgb_unet/EXP_byhyun_004_noise_residual_unet.md) | RGB+노이즈 잔차 U-Net + Q75 재저장 | CocoGlide external_test | PNG→JPEG100, 4:4:4, Q75 재저장, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.127024 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_unet/EXP_byhyun_004_noise_residual_unet.ipynb) |
| [byhyun 006](rgb_ela_unet/EXP_byhyun_006_fixed_quality_rgb_ela_unet.md) | RGB+ELA U-Net + Q75 재저장 | AutoSplice test | JPEG100, Q75 재저장, 임계값 0.5 | 335 / 0 | 0.800501 | 0.706332 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_byhyun_006_fixed_quality_rgb_ela_unet.ipynb) |
| [byhyun 006](rgb_ela_unet/EXP_byhyun_006_fixed_quality_rgb_ela_unet.md) | RGB+ELA U-Net + Q75 재저장 | AutoSplice test | JPEG90, Q75 재저장, 임계값 0.5 | 335 / 0 | 0.807587 | 0.714294 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_byhyun_006_fixed_quality_rgb_ela_unet.ipynb) |
| [byhyun 006](rgb_ela_unet/EXP_byhyun_006_fixed_quality_rgb_ela_unet.md) | RGB+ELA U-Net + Q75 재저장 | AutoSplice test | JPEG75, Q75 재저장, 임계값 0.5 | 335 / 0 | 0.801076 | 0.708372 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_byhyun_006_fixed_quality_rgb_ela_unet.ipynb) |
| [byhyun 006](rgb_ela_unet/EXP_byhyun_006_fixed_quality_rgb_ela_unet.md) | RGB+ELA U-Net + Q75 재저장 | AutoSplice test | 정상 JPEG 원본, Q75 재저장, 임계값 0.5 | 0 / 228 | 해당 없음 | 해당 없음 | 0.313531 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_byhyun_006_fixed_quality_rgb_ela_unet.ipynb) |
| [byhyun 006](rgb_ela_unet/EXP_byhyun_006_fixed_quality_rgb_ela_unet.md) | RGB+ELA U-Net + Q75 재저장 | CocoGlide external_test | PNG→JPEG100, 4:4:4, Q75 재저장, 임계값 0.5 | 512 / 0 | 0.415186 | 0.325120 | 해당 없음 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_byhyun_006_fixed_quality_rgb_ela_unet.ipynb) |
| [byhyun 006](rgb_ela_unet/EXP_byhyun_006_fixed_quality_rgb_ela_unet.md) | RGB+ELA U-Net + Q75 재저장 | CocoGlide external_test | PNG→JPEG100, 4:4:4, Q75 재저장, 임계값 0.5 | 0 / 512 | 해당 없음 | 해당 없음 | 0.156976 | 완료: 저장 출력 확인 | [노트북](../notebooks/rgb_ela_unet/EXP_byhyun_006_fixed_quality_rgb_ela_unet.ipynb) |

## EDA

- [kimjaehak 008 로컬 입력·ELA 분석](eda/EXP_kimjaehak_008_cocoglide_input_analysis.md): 완료(2026-11-27). 1,612장·16,120조건행의 입력·ELA 분석. 모델 성능과 구분함. 원본 PNG와 JPEG100 4:4:4의 CocoGlide ELA 픽셀 AUC는 각각 0.489882·0.490530임.

| 분석·보고서 | 데이터셋 | 주요 확인 내용 | 상태 | 노트북 |
| --- | --- | --- | --- | --- |
| [EXP_kimjaehak_007_colab_environment_check](eda/EXP_kimjaehak_007_colab_environment_check.md) | 합성 JPEG·마스크 | Colab 기본 환경·세 U-Net·CAT-Net 추가 의존성 및 작은 배치 검증 | 완료 · Tesla T4, 재로드 최대 오차 0.0, CAT-Net 출력부 갱신 통과 (2026-11-24) | [노트북](../notebooks/eda/EXP_kimjaehak_007_colab_environment_check.ipynb) |
| [EXP_kimjaehak_001_evaluation_example](eda/EXP_kimjaehak_001_evaluation_example.md) | AutoSplice, CocoGlide | 공통 ZIP 준비 함수·고정 ID 분할·파일 연결·이미지 및 마스크 표시·평가 함수 사용법 | 완료: Colab 저장 출력 확인 (2026-11-17) | [노트북](../notebooks/eda/EXP_kimjaehak_001_evaluation_example.ipynb) |
| [EXP_kimjaehak_002_dataset_eda](eda/EXP_kimjaehak_002_dataset_eda.md) | AutoSplice, CocoGlide | 전체 파일·마스크·분할·정확한 중복 검사, AutoSplice train 분포·마스크 시각화 | 완료: Colab 저장 출력 확인, 2026-11-17 실행 후 기존 분할 유지 확정(2026-11-24) | [노트북](../notebooks/eda/EXP_kimjaehak_002_dataset_eda.ipynb) |
| [EXP_byhyun_001_preprocessing_check](eda/EXP_byhyun_001_preprocessing_check.md) | AutoSplice | 이미지·마스크·정상 원본 크기·EXIF 정합성, Crop·뒤집기와 ELA 순서, ELA 수치 처리, 정상·조작 파일의 JPEG 저장 이력, ELA 설정 후보 비교, Crop 크기, 평가 규칙 확인 | 완료: Colab 저장 출력 확인, T06 규약 확정 대기 (2026-11-18) | [노트북](../notebooks/eda/EXP_byhyun_001_preprocessing_check.ipynb) |
| [EXP_kimjihwan_001_unet_pipeline_check](rgb_unet/EXP_kimjihwan_001_unet_pipeline_check.md) | AutoSplice | ResNet-50 U-Net(RGB·ELA·RGB+ELA)의 사전학습 가중치 로드, 3·6채널 입출력 크기, 작은 배치 학습, 체크포인트 재로드, 원본 해상도 추론·평가 함수 연결 동작 확인. 학습 설정은 임시값, 성능 미측정 | 완료: Colab 저장 출력 확인, T03·T06 확정 대기 (2026-11-20) | [노트북](../notebooks/rgb_unet/EXP_kimjihwan_001_unet_pipeline_check.ipynb) |
| [EXP_byhyun_002_preprocessing_padding_check](eda/EXP_byhyun_002_preprocessing_padding_check.md) | AutoSplice | 수정된 입력 검사(`foreground_value`·`scale`)와 평가용 패딩·언패딩 함수 확인(합성 입력, val 조작 이미지 361장) | 완료: Colab 저장 출력 확인 (2026-11-20) | [노트북](../notebooks/eda/EXP_byhyun_002_preprocessing_padding_check.ipynb) |
| [EXP_seonghun_001_near_duplicate_check](eda/EXP_seonghun_001_near_duplicate_check.md) | AutoSplice, CocoGlide | 정상 원본 2,785장의 perceptual hash(pHash·dHash) 근접 중복 검사, 그룹 간 후보 사람 확인 | 완료: Colab 저장 출력 확인, 2026-11-23 검토 후 기존 분할 유지 확정(2026-11-24) | [노트북](../notebooks/eda/EXP_seonghun_001_near_duplicate_check.ipynb) |
| [EXP_seonghun_002_near_duplicate_feature_check](eda/EXP_seonghun_002_near_duplicate_feature_check.md) | AutoSplice, CocoGlide | ResNet-50 특징 유사도·좌우반전 pHash로 모든 쌍의 근접 중복 검사, 분할 담당자에게 넘길 중복 묶음 정리 | 완료: Colab 저장 출력 확인, 2026-11-23 검토 후 기존 분할 유지 확정(2026-11-24) | [노트북](../notebooks/eda/EXP_seonghun_002_near_duplicate_feature_check.ipynb) |
| [EXP_seonghun_003_jpeg_history_check](eda/EXP_seonghun_003_jpeg_history_check.md) | AutoSplice, CocoGlide | 전체 14,160장의 JPEG 양자화 테이블로 저장 품질·서브샘플링 확인, 정상·조작 저장 이력 비교 | 완료: Colab 저장 출력 확인, 학습·평가 조건 논의 필요 (2026-11-23) | [노트북](../notebooks/eda/EXP_seonghun_003_jpeg_history_check.ipynb) |
| [EXP_kimjihwan_006_compression_trace_check](eda/EXP_kimjihwan_006_compression_trace_check.md) | AutoSplice, CocoGlide | 8×8 DCT 계수의 Q75 양자화 격자 정렬도·ELA·블록 경계 강도로 마스크 안·밖 압축 흔적 측정, CocoGlide 정상·조작 쌍 픽셀 차이 | 완료: Colab 저장 출력 확인 (2026-11-25) | [노트북](../notebooks/eda/EXP_kimjihwan_006_compression_trace_check.ipynb) |
| [EXP_kimjihwan_011_mask_size_bootstrap](eda/EXP_kimjihwan_011_mask_size_bootstrap.md) | AutoSplice, CocoGlide | 004·009·007·008의 조작 영역 크기 3등분(제안서 5.4, 경계 0.269·0.532)별 F1·쌍 차이 AUC와 단계별 비교의 이미지 짝 부트스트랩 95% 구간 | 완료: Colab 저장 출력 확인 (2026-11-29) | [노트북](../notebooks/eda/EXP_kimjihwan_011_mask_size_bootstrap.ipynb) |

EDA에는 모델 성능 점수를 만들지 않고 분석 보고서와 노트북을 연결한다.

- 2026-11-17: 002 코드 셀 10개·오류 출력 0개·그림 3개를 확인함. 이미지 14,160개·마스크 2,222개의 읽기·값·대응 크기 오류와 파일·RGB 해시 중복이 0개임. 기존 해제 파일을 재사용했으며 근접 중복 검사는 미실행임. 팀원의 표본 마스크 시각 검토와 분할 최종 확정이 남아 T05는 검토 필요 상태임.
- 2026-11-18: [byhyun 001](eda/EXP_byhyun_001_preprocessing_check.md) 코드 셀 12개·오류 출력 0개·그림 3개를 확인함. train 조작 이미지 2,925장에서 이미지·마스크·정상 원본의 크기 불일치와 EXIF 방향 이상은 0개임. 샘플 200장에서 정상 원본은 모두 Q75·4:2:0, 조작본은 모두 Q100·4:2:0 JPEG임. ELA 후보·scale·Crop 크기·패딩 필요 여부는 제안이며, 임계값·학습 조건·ELA 최종 설정은 T06에서 확정해야 함. 마스크 밖이 원본과 크게 다른 이미지가 100장 중 20장이라 T05의 마스크 시각 검토가 필요함.
- 2026-11-23: [seonghun 001](eda/EXP_seonghun_001_near_duplicate_check.md)·[002](eda/EXP_seonghun_002_near_duplicate_feature_check.md) 코드 셀 각 8개·오류 출력 0개를 확인함. 서로 다른 split 사이의 중복은 46217(train)–54313(val) 1쌍이며 test·CocoGlide와 겹치는 중복은 발견되지 않음. train 내부 중복 9쌍(크롭 1쌍 포함)은 그대로 두고 새 분할에서 같은 묶음으로 처리해야 함. 57665(val)–69776(train)은 같은 장면의 다른 프레임으로 중복이 아닌 것으로 판단함. 분할 CSV는 변경하지 않음.
- 2026-11-23: [seonghun 003](eda/EXP_seonghun_003_jpeg_history_check.md) 코드 셀 8개·오류 출력 0개를 확인함. AutoSplice 정상 원본은 train·val·test 모두 Q75, Forged_JPEG100·90·75는 각각 Q100·90·75이며 모두 4:2:0·표준 테이블이고 예외는 0개임. CocoGlide 1,024장은 모두 PNG임. 정상과 JPEG100 조작본이 저장 품질만으로 구분되므로 T06·T14에서 학습·평가 조건을 논의해야 함.
- 2026-11-25: [kimjihwan 006](eda/EXP_kimjihwan_006_compression_trace_check.md) CPU 실행 저장 출력을 확인함. AutoSplice test JPEG100 조작본은 335장 모두 마스크 밖에만 Q75 압축 흔적이 남아, 학습 없이 Q75 격자 정렬도로 안·밖 블록을 AUC 0.920(ELA 0.937)으로 구분함. JPEG90은 0.886, JPEG75는 0.489임. CocoGlide PNG에는 정렬된 8×8 격자 흔적이 없고(BAI 약 1.00), 마스크 밖 픽셀이 원본과 같은 부분 편집임(밖 차이 최대 1.0). CocoGlide 전부 조작 기준선 F1은 0.3546임.
- 2026-11-29: [kimjihwan 011](eda/EXP_kimjihwan_011_mask_size_bootstrap.md) CPU 실행 저장 출력을 확인함. CocoGlide 조작 512장 중 324장(63%)이 작음 그룹이며 F1이 0.18~0.25로 낮음. CocoGlide 큰 그룹의 F1 0.79~0.83은 전부 조작 기준선(0.819)과 같아 성능으로 해석하지 않음. 004→009→007→008 단계별 비교 56개 중 54개의 부트스트랩 95% 구간이 0을 제외함.
- 2026-11-20: [kimjihwan 001 U-Net 동작 확인](rgb_unet/EXP_kimjihwan_001_unet_pipeline_check.md)([노트북](../notebooks/rgb_unet/EXP_kimjihwan_001_unet_pipeline_check.ipynb))의 Colab 저장 출력을 확인함. 코드 셀 11개·오류 출력 0개·그림 3개임. torch 2.14.1+cu130·torchvision 0.29.1+cu130, A100에서 세 U-Net의 가중치 로드·학습·체크포인트 재로드·원본 해상도 추론·평가 함수 연결이 동작함. 몇 step만 학습한 동작 확인이라 모델 실험 표에 점수를 넣지 않음.
- 2026-11-20: [byhyun 002](eda/EXP_byhyun_002_preprocessing_padding_check.md) 코드 셀 4개·오류 출력 0개·그림 1개를 확인함. 실행번호는 1, 2, 6, 9로 오름차순이지만 연속이 아님. 수정된 입력 검사는 합성 입력에서 의도대로 동작했고, AutoSplice val 조작 이미지 361장 모두에서 32의 배수 우하단 패딩, 좌측 상단 보존, 패딩 영역 0, 마스크 복원이 일치함(패딩이 필요했던 이미지 250장). train·test·CocoGlide와 모델 출력 언패딩은 확인하지 않음. 평가 집계·임계값·학습 조건이 남아 T06은 완료가 아님.

## 모델 동작 확인 — 단일 이미지

아래 점수는 train 한 장의 실행 확인 결과임. 전체 테스트 평균과 구분하며 모델 순위 비교에 사용하지 않음. T12는 진행 중임.

| 실험·보고서 | 모델 | 데이터·이미지 | 평가 조건 | 조작/정상 수 | Pixel F1 | IoU | 정상 픽셀 오탐률 | 상태 | 노트북 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [EXP_kimjaehak_003_catnet_pretrained_check_singleImage](catnet/EXP_kimjaehak_003_catnet_pretrained_check_singleImage.md) | CAT-Net v2 | AutoSplice train, JPEG 100, 39406_0.jpg | 원본 256×374, 임계값 0.5, bilinear 복원 후 패딩 제거 | 1 / 0 | 0.906346 | 0.828732 | 미측정 | 완료: 단일 이미지 동작 확인 | [노트북](../notebooks/catnet/EXP_kimjaehak_003_catnet_pretrained_check_singleImage.ipynb) |

가중치 strict 로드의 누락·추가 키는 0개임. TP 8,105·FP 1,659·FN 16·TN 85,964를 확인함. 공통 코드·분할 버전은 기존 버전을 사용했다는 실행자 확인에 근거하며, 실행번호와 재현 정보의 한계는 개별 보고서에 기록함.

## 로컬 탐색적 입력 진단 — 2026-11-27

[009 고정 모델 입력 비교](catnet/EXP_kimjaehak_009_cocoglide_local_inference.md)([노트북](../notebooks/catnet/EXP_kimjaehak_009_cocoglide_local_inference.ipynb)) 완료. M4 Pro MPS에서 기존 CAT-Net·kimjihwan 007·008 가중치의 입력만 바꾸어 9,956회 추론함. 새 학습·임계값 선택은 하지 않음. CocoGlide 정상·조작 각512장, 임계값0.5·이미지별 평균임. 007·008은 탐색적 개선 모델이며 RGB/ELA 기본 비교를 대체하지 않음. 모델과 입력의 효과를 구분하며 test에서 유리한 조건을 최종 규약으로 선택하지 않음.

| 고정 모델 | CocoGlide 입력 | F1 | IoU | 정상 픽셀 오탐률 |
| --- | --- | ---: | ---: | ---: |
| kimjihwan 007 RGB+ELA | 원본 PNG | 0.368544 | 0.264213 | 0.912221 |
| kimjihwan 007 RGB+ELA | JPEG100 444 | 0.366923 | 0.262798 | 0.921624 |
| kimjihwan 007 RGB+ELA | JPEG100 420 | 0.374484 | 0.269797 | 0.820364 |
| kimjihwan 008 RGB+ELA | 원본 PNG | 0.419421 | 0.311173 | 0.523546 |
| kimjihwan 008 RGB+ELA | JPEG100 444 | 0.414937 | 0.306906 | 0.526806 |
| kimjihwan 008 RGB+ELA | JPEG100 420 | 0.431263 | 0.330159 | 0.311373 |
| CAT-Net 사전학습 | JPEG100 444 | 0.363896 | 0.287980 | 0.166196 |
| CAT-Net 사전학습 | JPEG100 420 | 0.361661 | 0.286333 | 0.161855 |

원본 PNG와 JPEG100 444의 U-Net 성능 차이는 작음. 서브샘플링 변경의 영향은 모델별로 달랐음. CAT-Net은 픽셀 AUC 0.788090으로 U-Net007의 전체 칠하기와 다른 양상임. 세부 AUC·쌍 비교·95% 구간·AutoSplice val 대조·시각화·환경은 보고서에 기록함. 개선 가능성과 독립 데이터 일반화 입증을 구분함.

## CAT-Net 품질·시간·면적 분석 — 2026-11-30

[010 보고서](catnet/EXP_kimjaehak_010_catnet_area_quality_latency.md) · [저장 출력](../notebooks/catnet/EXP_kimjaehak_010_catnet_area_quality_latency.ipynb). 로컬 Apple M4 Pro MPS, 사전학습 CAT-Net, 원본 PNG에서 독립 생성한 JPEG 4:4:4, 임계값 0.5. 품질마다 조작·정상 각 512장.

| JPEG 품질 | F1 | IoU | 정상 픽셀 오탐률 | 평균 ms/장 | 중앙값 ms/장 | 95백분위 ms/장 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Q100 | 0.363896 | 0.287980 | 0.166196 | 49.75 | 48.95 | 52.08 |
| Q90 | 0.333871 | 0.275998 | 0.024575 | 48.75 | 48.06 | 51.19 |
| Q75 | 0.392705 | 0.317026 | 0.111106 | 48.42 | 47.89 | 51.02 |

005·006 저장 출력의 크기별 결과는 010 보고서에 기록함. [011 실행 준비](catnet/EXP_kimjaehak_011_catnet_head_quality_latency.md)는 005 epoch 15 원본 가중치 미확보로 보류하며 새 품질·시간은 미측정임.

## CAT-Net 출력층 재학습·품질 평가 — 2026-11-30

[012 보고서](catnet/EXP_kimjaehak_012_catnet_transfer_rerun.md) · [Colab 저장 출력](../notebooks/catnet/EXP_kimjaehak_012_catnet_transfer_rerun.ipynb). L4에서 005와 같은 설정 서명으로 20 epoch 학습 후 최저 val loss의 epoch 18을 선택함. Drive 자동 보관·strict 재로드·최대 절대 확률 오차 0.0을 확인함. 005 epoch 15 원본 가중치를 복구한 것이 아니라 새로 학습한 012 모델임. 코드 16개·오류 0개·그림 13개를 검토함.

기본 평가 2,257행의 혼동행렬에서 지표를 재계산함. 임계값 0.5·원본 해상도, 조작 F1·IoU와 정상 픽셀 오탐률을 따로 이미지별 평균함.

| 데이터·입력 | 조작/정상 수 | F1 | IoU | 정상 픽셀 오탐률 |
| --- | ---: | ---: | ---: | ---: |
| AutoSplice JPEG100 | 335 / 0 | 0.927883 | 0.874028 | 해당 없음 |
| AutoSplice JPEG90 | 335 / 0 | 0.488425 | 0.407021 | 해당 없음 |
| AutoSplice JPEG75 | 335 / 0 | 0.021022 | 0.013100 | 해당 없음 |
| AutoSplice 정상 원본 | 0 / 228 | 해당 없음 | 해당 없음 | 0.000438 |
| CocoGlide PNG→JPEG100·4:4:4 | 512 / 512 | 0.322816 | 0.224394 | 0.827469 |

CocoGlide 추가 평가 3,072건은 같은 원본에서 품질별로 독립 변환함. 각 품질 정상·조작 512장씩이며, Q100은 기본 평가와 1,024장의 혼동행렬이 모두 일치함. 아래 시간은 L4에서 PNG 읽기·변환·DCT 입력 준비·추론·CPU 이진 마스크 반환·CUDA 동기화를 포함함. 010의 MPS 시간과 직접 비교하지 않음.

| JPEG 품질 | F1 | IoU | 정상 픽셀 오탐률 | 평균 ms/장 | 중앙값 ms/장 | 95백분위 ms/장 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Q100 | 0.322816 | 0.224394 | 0.827469 | 147.249647 | 146.432397 | 153.572213 |
| Q90 | 0.062431 | 0.043290 | 0.002368 | 145.279488 | 144.377672 | 152.130310 |
| Q75 | 0.031963 | 0.021594 | 0.000204 | 144.908749 | 143.961038 | 151.490270 |

AutoSplice Q100 성능과 외부 실패 양상이 005와 비슷함. CocoGlide Q90·75에서 오탐률은 낮아졌으나 TP=0인 조작 이미지가 각각 400/512·435/512장으로 검출도 대부분 사라짐. train 고유 마스크로 정한 면적 구간별 결과·표본 그림·체크포인트 해시는 012 보고서에 기록함. 추가 평가의 개별 3,072행은 셀 출력에 없으므로 요약표·검사 출력을 근거로 기록함. 팀원 시각 검토와 독립 일반화 확인은 남음.

## 로컬 RGB U-Net 정상 이미지 학습 대조 — 2026-11-30

[013 보고서](rgb_unet/EXP_kimjaehak_013_rgb_unet_normal_control.md) · [저장 출력](../notebooks/rgb_unet/EXP_kimjaehak_013_rgb_unet_normal_control.ipynb). 로컬 MPS, 같은 초기 가중치·Q75 입력·최대 예산. AutoSplice val로 모델 선택, 임계값 0.5. CocoGlide PNG→JPEG100 4:4:4→Q75 4:2:0, 조작·정상 각 512장.

| 조건 | 선택 epoch | AutoSplice Q100 F1 | AutoSplice 정상 오탐률 | CocoGlide F1 | CocoGlide IoU | CocoGlide 정상 오탐률 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 조작 이미지만 학습 | 19 | 0.844891 | 0.241090 | 0.404708 | 0.321632 | 0.114497 |
| 정상 25% 포함 | 16 | 0.856413 | 0.033549 | 0.344451 | 0.273659 | 0.051389 |

정상 포함은 AutoSplice에서 개선됐지만 **CocoGlide 위치 검출 개선에는 실패함**. CocoGlide에서 빈 예측은 76→123장, 10% 이하 편집 F1은 0.161982→0.110276임. 두 모델 모두 면적을 맞춘 균등 무작위 위치보다 높지만, 정상 포함 모델의 F1은 평균 마스크 기준선 0.338518과 가까움. 기준선의 정상 오탐률은 0.399185이므로 F1만으로 전체 성능을 비교하지 않음. 상세 품질별 수치·AUC·구간·그림·체크포인트는 보고서에 기록함. 탐색적 결과이며 독립 일반화 입증과 구분함.

## AutoSplice 학습 원본–조작본 점검 — 2026-11-30

[014 분석](eda/EXP_kimjaehak_014_autosplice_train_pair_audit.md) · [노트북](../notebooks/eda/EXP_kimjaehak_014_autosplice_train_pair_audit.ipynb). train 2,925쌍에서 Q75 후 평균 RGB 차이는 마스크 안 67.649408, 바깥 2.552323, 경계에서 떨어진 배경 0.160163임. 광범위한 배경 변화가 일반적이라는 가설은 지지되지 않음. CocoGlide를 읽지 않은 학습 데이터 진단이며 모델 성능 점수가 아님.

## 원본–조작본 쌍 학습 — 2026-11-30

[015 보고서](rgb_unet/EXP_kimjaehak_015_rgb_unet_paired_consistency.md) · [노트북](../notebooks/rgb_unet/EXP_kimjaehak_015_rgb_unet_paired_consistency.ipynb). 013 정상 포함 모델에서 기존 학습 지속과 원본–조작본 쌍 일관성 학습을 비교함. 두 조건 각각 2,257장 평가·그림 검토 완료. 조건은 013 외부 평가 전에 정함.

| 조건 | 선택 epoch | AutoSplice Q100 F1 | CocoGlide F1 | CocoGlide IoU | CocoGlide 정상 오탐률 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 기존 학습 지속 | 1 | 0.865560 | 0.328122 | 0.263738 | 0.036972 |
| 원본–조작본 쌍 학습 | 3 | 0.862353 | 0.284753 | 0.227298 | 0.022179 |

**위치 검출 개선 실패함.** 정상 오탐률과 함께 재현율도 0.311497→0.255619로 낮아짐. 세부 품질별 결과·검증·해시·실패 사례는 보고서에 기록함.

## 로컬 리사이즈 강건성 학습 — 2026-11-30

[016 보고서](rgb_unet/EXP_kimjaehak_016_rgb_unet_resampling_robustness.md) · [노트북](../notebooks/rgb_unet/EXP_kimjaehak_016_rgb_unet_resampling_robustness.ipynb). train 축소·복원 증강과 대조 조건을 비교함. clean·stress AutoSplice val로 선택하고 두 조건 각각 2,257장 평가·그림 검토 완료.

| 조건 | 선택 epoch | AutoSplice Q100 F1 | CocoGlide F1 | CocoGlide IoU | CocoGlide 정상 오탐률 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 대조군 plain | 7 | 0.867785 | 0.282632 | 0.225477 | 0.021718 |
| 축소·복원 증강 | 8 | 0.841336 | 0.342284 | 0.273750 | 0.027556 |

증강은 대조군보다 F1이 높지만, **013 부모의 F1 0.344451을 넘지 못함**. 부모 대비 정상 오탐률 감소는 확인했으나 충분한 위치 검출 개선으로 판단하지 않음.

## 로컬 U-Net 사전학습 특징 보존 — 2026-11-30

[017 보고서](rgb_unet/EXP_kimjaehak_017_rgb_unet_encoder_freeze.md) · [노트북](../notebooks/rgb_unet/EXP_kimjaehak_017_rgb_unet_encoder_freeze.ipynb). 인코더 전체 고정과 마지막 stage만 학습하는 조건을 비교함. AutoSplice val로 선택한 두 조건 각각 2,257장 평가·그림 검토 완료.

| 조건 | 선택 epoch | AutoSplice Q100 F1 | CocoGlide F1 | CocoGlide IoU | CocoGlide 정상 오탐률 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 인코더 전체 고정 | 15 | 0.817008 | 0.367739 | 0.279262 | 0.072710 |
| 마지막 stage 학습 | 13 | 0.805997 | 0.359977 | 0.277764 | 0.062117 |

013 정상 포함 모델 대비 F1 소폭 증가와 오탐 증가가 함께 나타남. 조작 전용 기준 F1 0.404708보다 낮아 충분한 개선으로 판단하지 않음.

## CocoGlide 원본–조작본 점검 — 2026-11-30

[018 분석](eda/EXP_kimjaehak_018_cocoglide_pair_audit.md) · [노트북](../notebooks/eda/EXP_kimjaehak_018_cocoglide_pair_audit.ipynb). 외부 테스트 512쌍을 사후 진단함. 원본 PNG의 마스크 안·밖 평균 RGB 차이는 52.005382·0.270526이고, 바깥에서 차이 4 초과 픽셀은 없음. 광범위한 배경 변경이 일반적이라는 가설은 지지되지 않음. 정상 원본을 사용하는 진단이며 모델 성능 점수가 아님.

## 학습된 노이즈 특징 입력 — 2026-11-30

[019 보고서](rgb_unet/EXP_kimjaehak_019_rgb_unet_noiseprint.md) · [노트북](../notebooks/rgb_unet/EXP_kimjaehak_019_rgb_unet_noiseprint.ipynb). RGB+0과 RGB+고정 Noiseprint++의 동일4채널 U-Net을 비교함. 각2,257장 평가·그림4개 검토 완료.

| 조건 | 선택 epoch | AutoSplice Q100 F1 | CocoGlide F1 | IoU | 정상 오탐률 |
| --- | ---: | ---: | ---: | ---: | ---: |
| RGB+0 | 14 | 0.857832 | 0.323525 | 0.257919 | 0.036318 |
| RGB+Noiseprint++ | 14 | 0.840592 | 0.296169 | 0.234218 | 0.025915 |

노이즈 추가는 정상 오탐을 줄였으나 위치 검출도 악화됨. 기존013 기준보다 낮아 개선 실패로 판단함.

## AutoSplice 검증 임계값 진단 — 2026-11-30

[020 보고서](rgb_unet/EXP_kimjaehak_020_rgb_unet_val_threshold.md) · [노트북](../notebooks/rgb_unet/EXP_kimjaehak_020_rgb_unet_val_threshold.ipynb). 013 고정 모델의 임계값을 AutoSplice val에서만 정해 고정0.5와 비교함. 실제 추론4,514회·그림 검토 완료.

| 모델 | 정책 | 임계값 | CocoGlide F1 | IoU | 정상 오탐률 |
| --- | --- | ---: | ---: | ---: | ---: |
| manip_only | 고정 | 0.50 | 0.404708 | 0.321632 | 0.114497 |
| manip_only | val F1 최대 | 0.64 | 0.383025 | 0.301785 | 0.093727 |
| manip_only | val 정상 오탐≤5% | 0.98 | 0.172222 | 0.116175 | 0.012566 |
| normal25 | 고정 | 0.50 | 0.344451 | 0.273659 | 0.051389 |
| normal25 | 두 val 정책 동일 | 0.54 | 0.336136 | 0.266484 | 0.047772 |

임계값을 검증 데이터에서 선택해도 위치 검출은 개선되지 않음. 기존0.5 점수는 보존함.

## RGB U-Net 흐림·JPEG 증강 — 2026-11-30

[021 보고서](rgb_unet/EXP_kimjaehak_021_rgb_unet_blur_jpeg.md) · [노트북](../notebooks/rgb_unet/EXP_kimjaehak_021_rgb_unet_blur_jpeg.ipynb). 013 조작 전용 부모에서 저확률 흐림·JPEG 증강과 단순 추가 학습을 비교함. 각2,257장 평가·그림 검토 완료.

| 조건 | 선택 epoch | AutoSplice Q100 F1 | CocoGlide F1 | IoU | 정상 오탐률 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 단순 추가 학습 | 6 | 0.852608 | 0.436213 | 0.350430 | 0.133785 |
| 증강 조건 | 0 | 0.844891 | 0.404708 | 0.321632 | 0.114497 |

증강은 학습 전 부모가 선택됐으므로 개선으로 해석하지 않음. 단순 추가 학습은 F1과 오탐이 함께 올라 충분한 개선으로 판단하지 않음.

## 로컬 CLIP 공간 특징 비교 — 2026-11-30

[022 노트북](../notebooks/rgb_unet/EXP_kimjaehak_022_rgb_unet_clip_encoder.ipynb) · [보고서](rgb_unet/EXP_kimjaehak_022_rgb_unet_clip_encoder.md). CLIP RN50 전체 고정·마지막 stage 학습의 U-Net 비교를 완료함. 각 2,257장, 총 4,514회 평가함. 임계값 0.5이며 AutoSplice 원본 품질별 이미지를 Q75로 통일하고 CocoGlide는 PNG→JPEG100 4:4:4→Q75 4:2:0으로 변환함.

| 조건 | 선택 epoch | AutoSplice Q100 F1 | CocoGlide F1 | CocoGlide IoU | CocoGlide 정상 오탐률 |
| --- | ---: | ---: | ---: | ---: | ---: |
| CLIP 인코더 전체 고정 | 11 | 0.825684 | 0.381764 | 0.298412 | 0.054258 |
| CLIP 마지막 stage 학습 | 11 | 0.819863 | 0.343988 | 0.268408 | 0.045420 |

전체 고정은 013 정상 포함 기준보다 F1이 0.037313 높고 오탐률 차이는 0.002869임. 제한적인 개선은 있으나 반복되는 누락과 기존 조작 전용 기준과의 절충이 남아 충분한 개선으로 판단하지 않음. 마지막 stage 학습은 고정보다 외부 성능이 낮음. 구조·정규화 차이와 한 시드의 탐색이라는 한계는 보고서에 기록함.

이번 로컬 자율 실험은 022까지 종료함. 현재 범위에서 추가 미세 조정의 기대 이득이 낮다는 판단이며, 개선 자체가 불가능하다는 뜻은 아님. 원인별 해석·대조 관계·종료 근거는 [CocoGlide 일반화 진단](local_analysis/unet_generalization.md)에 정리함. 팀원 검토는 남아 있음.
