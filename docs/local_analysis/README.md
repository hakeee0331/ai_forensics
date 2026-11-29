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

## 삭제와 보존

- 실행을 종료하고 노트북 출력을 저장한 다음 `.local-experiments/cocoglide/` 폴더를 삭제하면 이번 가상환경·캐시·공식 코드 복제본·임시 표·로그·임시 가중치를 함께 정리할 수 있음.
- 이 폴더 안에만 있는 유일한 학습 체크포인트가 생기면 삭제 전에 별도로 보관하고 해시를 기록해야 함.
- 실제 데이터는 별도임. 데이터까지 정리하려면 `data/archives/`, `data/AutoSplice/`, `data/CocoGlide/`와 이번 해제 완료 표시 `data/.AutoSplice.complete`를 확인한 뒤 삭제함. 기존 다운로드 원본은 건드리지 않음.
- `data/README.md`, `data/.gitkeep`, `notebooks/`, `docs/`는 보존함. 저장된 노트북 출력과 보고서는 환경 삭제 후에도 읽을 수 있음.
- 전용 환경과 데이터·가중치는 Git 추적 대상이 아님.

## 현재 실험

- [008 입력·ELA 분석](../eda/EXP_kimjaehak_008_cocoglide_input_analysis.md): 원본 PNG, JPEG 품질·색차 서브샘플링의 영향. 학습된 모델의 성능 평가가 아님.

- [009 고정 모델 추론](../catnet/EXP_kimjaehak_009_cocoglide_local_inference.md): CAT-Net·kimjihwan 007·008의 CPU/MPS 대조와 입력 조건별 평가. 가중치는 팀 공유 Drive에서 받고 기존 출력의 SHA-256과 대조함.
