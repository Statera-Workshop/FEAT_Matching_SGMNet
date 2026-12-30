# FEAT_Matching_SGMNet

**PAI-SG Phase 11 `SGMNet` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained and tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| SGMNet | `representation.local_feature_matching` | supervised (synthetic homographies) | from_scratch, S budget | pass | 0.782 | 5 / 5 |

## Method

64 seed matches, attentional pooling, seed processing, unpooling. Reference: mutual nearest neighbours of the same OpenCV SIFT descriptors; minimum = reference.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Chen et al., Learning to match features with seeded graph matching network, ICCV 2021

## Results

Data: KITTI Object images (grey, 128x416, frames 0-2999, every 5th frame is test) and random homographies of them with exact ground truth; 300 test pairs.

Value: F1 of the matches (3 px) on up to 256 SIFT points per image.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `fm_sgmnet` | 0.782 | 0.729 | 0.729 | 0.812 -> 0.312 | pass |
| 778 | `fm_sgmnet_s778` | 0.783 | 0.729 | 0.729 | 0.796 -> 0.312 | pass |
| 779 | `fm_sgmnet_s779` | 0.782 | 0.729 | 0.729 | 0.806 -> 0.312 | pass |
| 780 | `fm_sgmnet_s780` | 0.782 | 0.729 | 0.729 | 0.788 -> 0.309 | pass |
| 781 | `fm_sgmnet_s781` | 0.781 | 0.729 | 0.729 | 0.775 -> 0.314 | pass |

All 5 finished seeds: mean 0.782, range 0.781 - 0.783 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 2751425 |
| bs | 32 |
| precision | 0.9607 |
| mutual_nn_precision | 0.8882 |
| gt_matches | 228.0033 |
| simple_reference | 0.7288 |
| train_min | 5.0 |
| peak_vram_gb | 1.2 |

</details>

Planar synthetic motion only: this says nothing about real viewpoint change, day/night or indoor benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `fm_sgmnet_model.pth` (11.1 MB), SHA-256 `79c18fbfa470e87871f46306787f000f42d02d9f5b279ff9162e23fbe5017c5c`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_match.py --model sgmnet --name fm_sgmnet
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
