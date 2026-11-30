# 학습 체크포인트

실험별 학습 가중치를 보관하는 위치임. 가상환경·캐시와 별도이므로 `.local-experiments/`를 삭제해도 남음. 가중치 파일은 Git에 포함되지 않아 저장소를 clone하는 것만으로는 받을 수 없음.

## 로컬 U-Net

`rgb_unet/<실험 파일명>/<조건명>/`에 저장함.

- `best.pt`: 각 보고서에 명시된 AutoSplice 검증 기준의 최선 모델. 선택 epoch·설정·코드 해시·모델 가중치를 포함함.
- `last.pt`: 마지막으로 완료한 epoch의 모델·옵티마이저·학습 이력. 중단 후 재개에 사용함.
- 점수와 최종 파일 해시는 해당 실험 보고서에서 확인함. 후속 실험은 새 실험 경로에 저장해 기존 가중치를 보존함.

| 실험 | 조건 | 보고서 |
| --- | --- | --- |
| EXP_kimjaehak_013_rgb_unet_normal_control | manip_only, normal25 | [013 실행·보관 기록](../../docs/rgb_unet/EXP_kimjaehak_013_rgb_unet_normal_control.md) |
| EXP_kimjaehak_015_rgb_unet_paired_consistency | continuation, paired_consistency | [015 실행·보관 기록](../../docs/rgb_unet/EXP_kimjaehak_015_rgb_unet_paired_consistency.md) |
| EXP_kimjaehak_016_rgb_unet_resampling_robustness | plain, resize_aug | [016 실행·보관 기록](../../docs/rgb_unet/EXP_kimjaehak_016_rgb_unet_resampling_robustness.md) |
| EXP_kimjaehak_017_rgb_unet_encoder_freeze | frozen_encoder, last_stage | [017 실행·보관 기록](../../docs/rgb_unet/EXP_kimjaehak_017_rgb_unet_encoder_freeze.md) |
| EXP_kimjaehak_019_rgb_unet_noiseprint | rgb_zero, rgb_noiseprint | [019 실행·보관 기록](../../docs/rgb_unet/EXP_kimjaehak_019_rgb_unet_noiseprint.md) |
| EXP_kimjaehak_021_rgb_unet_blur_jpeg | continuation, blur_jpeg | [021 실행·보관 기록](../../docs/rgb_unet/EXP_kimjaehak_021_rgb_unet_blur_jpeg.md) |
| EXP_kimjaehak_022_rgb_unet_clip_encoder | clip_frozen, clip_laststage | [022 실행·보관 기록](../../docs/rgb_unet/EXP_kimjaehak_022_rgb_unet_clip_encoder.md) |

위 로컬 실험의 체크포인트는 로컬 보관이며 Drive 업로드는 수행하지 않음. Colab에서 사용할 때는 공유 Drive의 `AI_Forensics/project/models/checkpoints/` 아래 같은 상대 경로로 업로드하고 파일 해시를 대조함. `best.pt`의 `state_dict`를 해당 노트북과 같은 모델 구조에 로드함.

이 안내는 로컬 U-Net 체크포인트를 대상으로 함. 기존 CAT-Net 파일명·보관 여부는 각 CAT-Net 보고서의 기록을 따름.

019의 노이즈 입력을 사용하려면 [Noiseprint++ 가중치](../pretrained/noiseprintpp/README.md)도 함께 보관해야 함.

022의 두 조건 모두 `best.pt`는 11 epoch, `last.pt`는 16 epoch로 보관함. 노트북의 CLIPUNet 구조·채널 정규화·입력 변환을 함께 사용해야 함. CLIP 모델을 처음부터 구성하거나 재현하려면 [공식 가중치](../pretrained/clip/README.md)도 보존함. 파일 해시는 [022 보고서](../../docs/rgb_unet/EXP_kimjaehak_022_rgb_unet_clip_encoder.md)를 따름.
