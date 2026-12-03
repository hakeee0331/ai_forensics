# AutoSplice 검증 임계값 진단

- 작성자: kimjaehak / 실행·기록: Codex(사용자 승인 로컬 실행)
- 날짜: 2026-11-30 / 상태: 실행·저장 출력 검토 완료, 개선 실패
- [노트북](../../notebooks/rgb_unet/EXP_kimjaehak_020_rgb_unet_val_threshold.ipynb)
- 기준: [013](EXP_kimjaehak_013_rgb_unet_normal_control.md)

013의 두 고정 모델에서0.5, val F1 최대, val 정상 오탐률5% 이하에서 F1 최대의 세 정책을 비교함. 후보는0.01~0.99 간격0.01이고 동점은0.5에 가까운 값·큰 값 순서임. 정상 오탐5%는 이번 실험의 사전 진단 조건이며 팀 표준이 아님.

AutoSplice val588장으로 두 모델의 임계값을 모두 결정한 뒤 AutoSplice test1,233장·CocoGlide1,024장을 읽음. CocoGlide로 임계값을 선택하지 않음. 가중치·입력·마스크를 변경하지 않고 새 학습도 하지 않음. 고정0.5 결과를 바꾸지 않는 별도 진단임. val은 기존 체크포인트 선택에도 사용된 자료여서 독립 성능 추정이 아님. 외부 결과를 이미 알고 진행한 탐색적 연구라는 한계도 유지함.

체크포인트는 013의 `models/checkpoints/rgb_unet/EXP_kimjaehak_013_rgb_unet_normal_control/<조건>/best.pt`를 그대로 사용함. 실제 파일 해시는 준비 셀에서 확인함. MPS·기존 전용 가상환경을 사용하며 실제 결과를 아래에 기록함.

## AutoSplice val 선택 결과

| 모델 | 정책 | 임계값 | val F1 | val IoU | val 정상 오탐률 |
| --- | --- | ---: | ---: | ---: | ---: |
| manip_only | fixed_0.5 | 0.50 | 0.842847 | 0.759890 | 0.231624 |
| manip_only | val_best_f1 | 0.64 | 0.844634 | 0.760708 | 0.199755 |
| manip_only | val_fpr_le_0.05 | 0.98 | 0.621449 | 0.482592 | 0.026888 |
| normal25 | fixed_0.5 | 0.50 | 0.853652 | 0.769607 | 0.037278 |
| normal25 | val_best_f1 | 0.54 | 0.853960 | 0.770333 | 0.034583 |
| normal25 | val_fpr_le_0.05 | 0.54 | 0.853960 | 0.770333 | 0.034583 |

정상 포함 모델에서는 두 선택 정책이 같은 임계값0.54를 택함. 서로 다른 학습 결과나 독립 모델 두 개로 세지 않음. 검증 F1 곡선이 중앙 범위에서 평평하며 극단적인 높은 임계값에서 급락함. 조작 전용 모델은 정상 오탐5% 제한을 맞추려면0.98까지 올려야 해 F1 손실이 큼.

## 전체 평가

2개 모델×2,257장, 실제 추론4,514회임. 한 확률 배열에3개 정책을 적용해13,542행을 집계함. 테스트에서는 이미 선택된 값과0.5만 계산하며 테스트 임계값 탐색은 수행하지 않음. 정상 이미지는 F1·IoU 집계에서 제외하고 이미지별 픽셀 오탐률을 평균함.

| 모델 | 정책 | 데이터 | 원본·입력 | 종류 | 수 | F1 | IoU | 정상 오탐률 |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| manip_only | fixed_0.5 | AutoSplice | JPEG100 | manipulated | 335 | 0.844891 | 0.772825 | 해당 없음 |
| manip_only | fixed_0.5 | AutoSplice | JPEG75 | manipulated | 335 | 0.846691 | 0.774995 | 해당 없음 |
| manip_only | fixed_0.5 | AutoSplice | JPEG90 | manipulated | 335 | 0.848834 | 0.775846 | 해당 없음 |
| manip_only | fixed_0.5 | AutoSplice | normal | normal | 228 | 해당 없음 | 해당 없음 | 0.241090 |
| manip_only | fixed_0.5 | CocoGlide | PNG_to_JPEG100_444_to_Q75_420 | manipulated | 512 | 0.404708 | 0.321632 | 해당 없음 |
| manip_only | fixed_0.5 | CocoGlide | PNG_to_JPEG100_444_to_Q75_420 | normal | 512 | 해당 없음 | 해당 없음 | 0.114497 |
| manip_only | val_best_f1 | AutoSplice | JPEG100 | manipulated | 335 | 0.842743 | 0.769400 | 해당 없음 |
| manip_only | val_best_f1 | AutoSplice | JPEG75 | manipulated | 335 | 0.844719 | 0.771792 | 해당 없음 |
| manip_only | val_best_f1 | AutoSplice | JPEG90 | manipulated | 335 | 0.846491 | 0.772314 | 해당 없음 |
| manip_only | val_best_f1 | AutoSplice | normal | normal | 228 | 해당 없음 | 해당 없음 | 0.212150 |
| manip_only | val_best_f1 | CocoGlide | PNG_to_JPEG100_444_to_Q75_420 | manipulated | 512 | 0.383025 | 0.301785 | 해당 없음 |
| manip_only | val_best_f1 | CocoGlide | PNG_to_JPEG100_444_to_Q75_420 | normal | 512 | 해당 없음 | 해당 없음 | 0.093727 |
| manip_only | val_fpr_le_0.05 | AutoSplice | JPEG100 | manipulated | 335 | 0.607898 | 0.469726 | 해당 없음 |
| manip_only | val_fpr_le_0.05 | AutoSplice | JPEG75 | manipulated | 335 | 0.615765 | 0.478174 | 해당 없음 |
| manip_only | val_fpr_le_0.05 | AutoSplice | JPEG90 | manipulated | 335 | 0.622247 | 0.484398 | 해당 없음 |
| manip_only | val_fpr_le_0.05 | AutoSplice | normal | normal | 228 | 해당 없음 | 해당 없음 | 0.031228 |
| manip_only | val_fpr_le_0.05 | CocoGlide | PNG_to_JPEG100_444_to_Q75_420 | manipulated | 512 | 0.172222 | 0.116175 | 해당 없음 |
| manip_only | val_fpr_le_0.05 | CocoGlide | PNG_to_JPEG100_444_to_Q75_420 | normal | 512 | 해당 없음 | 해당 없음 | 0.012566 |
| normal25 | fixed_0.5 | AutoSplice | JPEG100 | manipulated | 335 | 0.856413 | 0.783370 | 해당 없음 |
| normal25 | fixed_0.5 | AutoSplice | JPEG75 | manipulated | 335 | 0.861176 | 0.787792 | 해당 없음 |
| normal25 | fixed_0.5 | AutoSplice | JPEG90 | manipulated | 335 | 0.865952 | 0.792501 | 해당 없음 |
| normal25 | fixed_0.5 | AutoSplice | normal | normal | 228 | 해당 없음 | 해당 없음 | 0.033549 |
| normal25 | fixed_0.5 | CocoGlide | PNG_to_JPEG100_444_to_Q75_420 | manipulated | 512 | 0.344451 | 0.273659 | 해당 없음 |
| normal25 | fixed_0.5 | CocoGlide | PNG_to_JPEG100_444_to_Q75_420 | normal | 512 | 해당 없음 | 해당 없음 | 0.051389 |
| normal25 | val_best_f1 | AutoSplice | JPEG100 | manipulated | 335 | 0.856343 | 0.783645 | 해당 없음 |
| normal25 | val_best_f1 | AutoSplice | JPEG75 | manipulated | 335 | 0.861452 | 0.788386 | 해당 없음 |
| normal25 | val_best_f1 | AutoSplice | JPEG90 | manipulated | 335 | 0.866176 | 0.793062 | 해당 없음 |
| normal25 | val_best_f1 | AutoSplice | normal | normal | 228 | 해당 없음 | 해당 없음 | 0.031058 |
| normal25 | val_best_f1 | CocoGlide | PNG_to_JPEG100_444_to_Q75_420 | manipulated | 512 | 0.336136 | 0.266484 | 해당 없음 |
| normal25 | val_best_f1 | CocoGlide | PNG_to_JPEG100_444_to_Q75_420 | normal | 512 | 해당 없음 | 해당 없음 | 0.047772 |
| normal25 | val_fpr_le_0.05 | AutoSplice | JPEG100 | manipulated | 335 | 0.856343 | 0.783645 | 해당 없음 |
| normal25 | val_fpr_le_0.05 | AutoSplice | JPEG75 | manipulated | 335 | 0.861452 | 0.788386 | 해당 없음 |
| normal25 | val_fpr_le_0.05 | AutoSplice | JPEG90 | manipulated | 335 | 0.866176 | 0.793062 | 해당 없음 |
| normal25 | val_fpr_le_0.05 | AutoSplice | normal | normal | 228 | 해당 없음 | 해당 없음 | 0.031058 |
| normal25 | val_fpr_le_0.05 | CocoGlide | PNG_to_JPEG100_444_to_Q75_420 | manipulated | 512 | 0.336136 | 0.266484 | 해당 없음 |
| normal25 | val_fpr_le_0.05 | CocoGlide | PNG_to_JPEG100_444_to_Q75_420 | normal | 512 | 해당 없음 | 해당 없음 | 0.047772 |

## 해석·그림 검토 — 2026-11-30 / Codex

val F1 최대 정책에서 CocoGlide 조작 F1·IoU는 두 모델 모두 낮아졌음. 정상 오탐은 조금 감소했으나 사용자가 원하는 위치 검출 개선이 아님. 조작 전용 모델의 정상 오탐을 강하게 제한한 정책에서는 CocoGlide F1이0.172222로 붕괴함. AutoSplice test F1도0.607898로 떨어짐.

검증 곡선·normal25의 기존 네 쌍 예측 그림을 검토함. 임계값0.54는0.5보다 예측 범위를 조금 줄이지만 우산 대부분·큰 얼룩말 영역 누락을 해결하지 못함. 정상 오븐 오른쪽과 얼룩말 귀 부근 오탐도 일부 남음. 키보드 영역은 여전히 검출하지만 경계·내부의 누락이 남음.

**AutoSplice val 기반 임계값 조정만으로 CocoGlide 일반화가 개선되지 않았음.** 확률 보정이 전혀 영향을 주지 않거나 다른 보정 방법도 불가능하다는 결론은 아님. 특정 생성기에서 낮아지는 확률의 원인은 특징 표현·학습 데이터 차이와 함께 남아 있음. CocoGlide로 임계값을 다시 고르지 않음.

## 재현·보관

- macOS26.6.2 arm64, MPS float32, Python3.12.13, torch2.15.0, torchvision0.29.2, NumPy2.5.5, Pillow13.0.0, pandas3.1.1, scikit-learn1.9.1.
- 코드 셀5개, 오류0개, 그림2개 확인. 별도 로컬 가상환경 사용.
- 013의0.5 평가와 전 이미지 TP·FP·FN·TN이 정확히 같음을 확인함. 모델·입력 변경 없이 임계값만 비교한 것임.
- 원본 체크포인트: manip_only epoch19 SHA-256 `49ae67a73e3d561de839760555850121c9aaf940dffe3e52418bfbb2839497fb`, normal25 epoch16 `152b333095e7d559c0401b91e37f5b1c39465bd78af758ee69845aea92abba90`.
- 새 학습·체크포인트·Drive 업로드 없음. 공통 코드·ZIP·분할·환경·설정 해시는 준비 셀 출력에 기록함.
- 보존 노트북 SHA-256: `1ec73e608ae1997c0976997013197a50eef73da05893775f0d661739057f99cf`.

단일 학습 시드, 기존 train–val 근접 중복 한 쌍, 반복된 외부 결과 관찰의 한계는013과 같음. 팀원 검토는 미확인임.
