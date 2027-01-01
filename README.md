# POSE_Hand_RGBPosePrior

**PAI-SG Phase 11 `RGB hand pose (HandSegNet + PosePrior)` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| RGB hand pose (HandSegNet + PosePrior) | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 0.884 | 8 / 8 |

## Method

Hand segmentation, crop, 2D heat maps, canonical 3D pose and viewpoint. Reference: the mean pose; minimum 0.30.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Zimmermann & Brox, Learning to estimate 3D hand pose from single RGB images, ICCV 2017

## Results

Data: synthetic articulated hands (no human images, no licensed data); 2,048 fixed test samples.

Value: skill = 1 - MPJPE / MPJPE of the mean pose.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `pp_handrgb` | 0.884 | 0.000 | 0.300 | 2.202 -> 0.549 | pass |
| 778 | `pp_handrgb_s778` | 0.891 | 0.000 | 0.300 | 2.191 -> 0.524 | pass |
| 779 | `pp_handrgb_s779` | 0.891 | 0.000 | 0.300 | 2.143 -> 0.519 | pass |
| 780 | `pp_handrgb_s780` | 0.899 | 0.000 | 0.300 | 1.904 -> 0.490 | pass |
| 781 | `pp_handrgb_s781` | 0.897 | 0.000 | 0.300 | 1.972 -> 0.491 | pass |
| 782 | `pp_handrgb_s782` | 0.898 | 0.000 | 0.300 | 2.057 -> 0.490 | pass |
| 783 | `pp_handrgb_s783` | 0.895 | 0.000 | 0.300 | 2.104 -> 0.504 | pass |
| 784 | `pp_handrgb_s784` | 0.898 | 0.000 | 0.300 | 1.966 -> 0.495 | pass |

All 8 finished seeds: mean 0.894, range 0.884 - 0.899 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 3397819 |
| bs | 32 |
| simple_reference | 0.0 |
| train_min | 3.6 |
| peak_vram_gb | 0.56 |

</details>

Synthetic data only: this says nothing about accuracy on real images or on COCO, BOP or hand benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `pp_handrgb_model.pth` (13.6 MB), SHA-256 `ebe0c8e21f9479d1d5ce304897773375785e1b83d5e17f838492bff67d1bfabc`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose2.py --model handrgb --name pp_handrgb
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
