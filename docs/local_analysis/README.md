# 로컬 CocoGlide 분석 환경

2026-11-27의 로컬 진단용 환경임. 팀 Colab 표준을 변경하지 않음. Python 3.12.13 / macOS arm64에서 생성함. 기본 Python은 기존 설치본을 사용하고 패키지는 별도 가상환경에 설치함.

## 구성과 재설치

프로젝트 루트에서 실행함. `uv`와 Python 3.12가 필요함. 아래 명령은 패키지 캐시와 가상환경을 전용 폴더 안에 둠.

```sh
mkdir -p .local-experiments/cocoglide/cache .local-experiments/cocoglide/tmp
export UV_CACHE_DIR="$PWD/.local-experiments/cocoglide/cache/uv"
export UV_PYTHON_INSTALL_DIR="$PWD/.local-experiments/cocoglide/python"
export TMPDIR="$PWD/.local-experiments/cocoglide/tmp"
uv venv --python 3.12.13 .local-experiments/cocoglide/.venv
uv pip install --python .local-experiments/cocoglide/.venv/bin/python -r docs/local_analysis/requirements.txt
```

노트북 실행 시 아래 캐시 경로를 사용함. VS Code에서는 위 가상환경의 Python을 로컬 커널로 선택함. Colab 커널로 실행하지 않음. 시스템 Python이나 사용자 공통 Jupyter 커널은 수정하지 않음.

```sh
export XDG_CACHE_HOME="$PWD/.local-experiments/cocoglide/cache"
export MPLCONFIGDIR="$XDG_CACHE_HOME/matplotlib"
export TORCH_HOME="$XDG_CACHE_HOME/torch"
export IPYTHONDIR="$XDG_CACHE_HOME/ipython"
export JUPYTER_CONFIG_DIR="$XDG_CACHE_HOME/jupyter_config"
export JUPYTER_DATA_DIR="$XDG_CACHE_HOME/jupyter_data"
export JUPYTER_RUNTIME_DIR="$PWD/.local-experiments/cocoglide/tmp/jupyter"
```

전체 설치 버전은 [requirements.txt](requirements.txt)에 고정함. 버전 차이에 따른 수치 차이가 가능하므로 Colab 점수를 그대로 재현했다고 가정하지 않음. 실행마다 환경·공통 코드 해시를 노트북 출력에 남김.

## 데이터와 가중치

데이터는 [data 안내](../../data/README.md)대로 `data/archives/`의 ZIP과 `data/AutoSplice/`, `data/CocoGlide/`의 해제본을 사용함. ZIP SHA-256을 확인함. 원본 파일을 변경하지 않으며 변환은 메모리 또는 전용 임시 폴더에서 수행함.

공식 코드 복제본·임시 가중치·실행 로그는 `.local-experiments/cocoglide/` 아래에 둠. 학습된 U-Net 체크포인트의 경로·실험명·해시가 확인되기 전에는 기존 모델을 재현했다고 기록하지 않음. CAT-Net 공식 가중치는 기존 실험과 같은 SHA-256을 확인해야 함.

013·015·016·017·019의 ResNet50 초기 가중치는 torchvision의 `IMAGENET1K_V2`를 사용함. 새 환경에서는 아래 명령으로 공식 가중치를 전용 캐시에 준비함. 노트북에서 파일 SHA-256을 확인함. 이미 있으면 다시 다운로드하지 않음.

```sh
TORCH_HOME="$PWD/.local-experiments/cocoglide/cache/torch" .local-experiments/cocoglide/.venv/bin/python -c 'from torchvision.models import resnet50, ResNet50_Weights; resnet50(weights=ResNet50_Weights.IMAGENET1K_V2)'
```

019의 고정 Noiseprint++는 [별도 가중치 안내](../../models/pretrained/noiseprintpp/README.md)를 따름. 이 파일도 가상환경 밖에 보관함.

## 삭제와 보존

- 013 이후 로컬 U-Net 학습 체크포인트는 `models/checkpoints/rgb_unet/<실험명>/<조건>/`에 별도로 보관함. `best.pt`는 검증 최선 모델, `last.pt`는 재개용임. 경로·epoch·해시는 해당 보고서에서 확인함. 이 폴더는 가상환경 삭제 대상이 아니며 Git에는 포함하지 않음.
- `.local-experiments/unet_local/`은 로컬 U-Net 실행 로그·초기 상태·임시 표 보관용임. 실행 종료와 노트북·보고서 저장을 확인한 후 삭제할 수 있음. U-Net도 아래의 기존 `cocoglide/.venv`를 사용하므로 학습 중에는 두 전용 폴더를 삭제하지 않음.
- 실행을 종료하고 노트북 출력을 저장한 다음 `.local-experiments/cocoglide/` 폴더를 삭제하면 이번 가상환경·캐시·공식 코드 복제본·임시 표·로그·임시 가중치를 함께 정리할 수 있음.
- 이 폴더 안에만 있는 유일한 학습 체크포인트가 생기면 삭제 전에 별도로 보관하고 해시를 기록해야 함.
- 실제 데이터는 별도임. 데이터까지 정리하려면 `data/archives/`, `data/AutoSplice/`, `data/CocoGlide/`와 이번 해제 완료 표시 `data/.AutoSplice.complete`를 확인한 뒤 삭제함. 기존 다운로드 원본은 건드리지 않음.
- `data/README.md`, `data/.gitkeep`, `notebooks/`, `docs/`는 보존함. 저장된 노트북 출력과 보고서는 환경 삭제 후에도 읽을 수 있음.
- 전용 환경과 데이터·가중치는 Git 추적 대상이 아님.

## 현재 실험

가설별 근거와 완료된 대조 결과는 [CocoGlide 일반화 진단](unet_generalization.md)에 모아 기록함. 이번 로컬 자율 실험은 2026-11-30에 022까지 실행·출력 검토 후 종료함. 추가 미세 조정의 기대 이득이 낮다는 판단이며 팀원 검토는 남아 있음. 가상환경·캐시는 자동 삭제하지 않았으므로 필요할 때 위 삭제·보존 절차를 따름.

- [013 정상 이미지 학습 대조](../rgb_unet/EXP_kimjaehak_013_rgb_unet_normal_control.md): Q75 RGB U-Net 기준 모델과 정상 25% 포함 모델을 로컬에서 비교함. AutoSplice train·val로 학습·선택하고 CocoGlide는 외부 평가에만 사용함.
- [008 입력·ELA 분석](../eda/EXP_kimjaehak_008_cocoglide_input_analysis.md): 원본 PNG, JPEG 품질·색차 서브샘플링의 영향. 학습된 모델의 성능 평가가 아님.

- [009 고정 모델 추론](../catnet/EXP_kimjaehak_009_cocoglide_local_inference.md): CAT-Net·kimjihwan 007·008의 CPU/MPS 대조와 입력 조건별 평가. 가중치는 팀 공유 Drive에서 받고 기존 출력의 SHA-256과 대조함.

- [014 AutoSplice 학습 쌍 점검](../eda/EXP_kimjaehak_014_autosplice_train_pair_audit.md): train 원본–조작본 2,925쌍의 마스크 안팎 픽셀 차이. 외부 테스트 데이터는 사용하지 않음.

- [015 원본–조작본 쌍 학습](../rgb_unet/EXP_kimjaehak_015_rgb_unet_paired_consistency.md): 013 normal25를 부모로 한 단순 추가 학습과 쌍 일관성 학습 비교. 새 실험 경로에 체크포인트를 보관함.

- [016 리사이즈 강건성 학습](../rgb_unet/EXP_kimjaehak_016_rgb_unet_resampling_robustness.md): 같은 부모에서 축소·복원 증강 유무를 비교하고 AutoSplice clean·stress 검증으로 선택함.

- [017 사전학습 특징 보존](../rgb_unet/EXP_kimjaehak_017_rgb_unet_encoder_freeze.md): ImageNet 인코더 전체 고정과 마지막 stage만 학습하는 U-Net 비교.

- [018 CocoGlide 원본–조작본 점검](../eda/EXP_kimjaehak_018_cocoglide_pair_audit.md): 마스크 밖 픽셀 변화 사후 진단, 모델 성능 평가 아님.

- [019 학습된 노이즈 특징](../rgb_unet/EXP_kimjaehak_019_rgb_unet_noiseprint.md): 고정 Noiseprint++ 입력의 기여를 RGB 대조군과 비교함. 대형 이미지는 문맥을 포함한 CPU 타일 계산을 사용하고 특징 캐시는 `.local-experiments/unet_local/cache/`에 보관함.

- [020 검증 임계값 진단](../rgb_unet/EXP_kimjaehak_020_rgb_unet_val_threshold.md): 학습 없이 013 모델을 재사용, AutoSplice val만으로 임계값 선택.

- [021 흐림·JPEG 증강](../rgb_unet/EXP_kimjaehak_021_rgb_unet_blur_jpeg.md): 013 조작 전용 부모에서 낮은 확률의 추가 흐림·압축 대조.

- [022 CLIP 공간 특징](../rgb_unet/EXP_kimjaehak_022_rgb_unet_clip_encoder.md): 고정 대조학습 특징·마지막 stage 학습 비교. [공식 CLIP 가중치](../../models/pretrained/clip/README.md)는 가상환경 밖에 보존함.
