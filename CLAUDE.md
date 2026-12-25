# CLAUDE.md

TUNI (ICRA 2026, arXiv 2509.10005v1): RGB-thermal semantic segmentation with one encoder that extracts and
fuses both modalities. PyTorch, no ROS. This repository is the conference version; the journal version is TUNI-v2,
whose encoder is slightly different, so weights are not interchangeable without checking the keys.

## Architecture
- `backbone_model/TUNI.py`: encoder `Model1_Backbone`; the paper's model is `backbone_384_2242()`. The thermal branch
  has half the channels and takes only the first thermal channel. `Attention` joins RGB-RGB local, RGB-T local
  (`LocalAttentionRGBT`) and RGB-T global attention.
- `decoder/MLP.py`: SegFormer-like head used by `model1.py` (`Model(mode='TUNI', input='RGBT', n_class=...)`).
- `toolbox/`: loaders (`datasets/`), metrics (`metrics_*.py`), losses, optimisers, `get_model(cfg)`.
- `configs/*.json`: FMB (15 classes), PST900 (5), CART (12).
- `evaluate_*.py`: evaluation, batch 1, single scale, no flip. There is no training script here.

## Things that do not run in a plain clone
- Imports expect a package `proposed` holding `model1.py`, `backbone_model/`, `decoder/`; the ablation encoders and
  `model_others/` are not released.
- Building the model loads the ImageNet encoder from an absolute path under `/home/ubuntu`.
- `evaluate_pst900.py` indexes the model output with `[0]` although the model returns a tensor;
  `evaluate_CART.py` uses `cuda:1`; `fps.py` asks for the unknown mode `TFormer`.

## Metrics
One confusion matrix over the whole test set. FMB and PST900 average every class with a defined IoU, class 0
included; CART skips classes 0 and 1.

## Docker (replication files)
`Dockerfile` header has build, data and run commands. `docker/fetch_data.sh` (downloads; the CART zip by hand) -> `docker/prepare_data.py`
(folder layout) -> `docker/run_demo.sh`: `complexity.py`, `evaluate.py` (runs the authors' scripts unedited),
`recompute.py` (independent mIoU from images), `verdict.py` (`[demo] RESULT: PASS|FAIL`).
`docker/stubs/` holds stand-ins for the unreleased modules that are only imported.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/xiaodonguo__tuni:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/xiaodonguo__tuni:demo osrr/xiaodonguo__tuni:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
- The order of the features in `backbone_model/TUNI.py` line 172 differs from TUNI-v2. The weights load into both without an error,
  but only this order gives the paper's scores (FMB 62.4; 29.2 with the other).
