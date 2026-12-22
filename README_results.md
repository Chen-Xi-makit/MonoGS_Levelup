# MonoGS_Levelup: An improvement based on MonoGS by decoupling Pose-optimization

Decoupling camera-pose estimation from Gaussian optimization with DPVO increases end-to-end speed by **3.37×** and reduces wall time by **70.3%** on a 150-frame TUM RGB-D sequence, with final ATE RMSE changing from **0.78 cm to 1.25 cm**.

## Based on MonoGS

This project is a modified version of the MonoGS codebase. The original method and implementation are described in:

- **Source code:** [muskie82/MonoGS](https://github.com/muskie82/MonoGS)
- **Paper:** Hidenobu Matsuki, Riku Murai, Paul H. J. Kelly, and Andrew J. Davison, *Gaussian Splatting SLAM*, CVPR 2024 (Highlight) — [arXiv:2312.06741](https://arxiv.org/abs/2312.06741)

## Benchmark setup

| Item | Value |
| --- | --- |
| Dataset | TUM RGB-D `fr3/office`, first 150 frames (640×480) |
| Coupled baseline | MonoGS with photometric pose tracking |
| Decoupled system | MonoGS_Levelup with DPVO poses; Gaussian-based camera-pose optimization disabled |
| Hardware | NVIDIA GeForce RTX 5070 Ti, 16 GB |
| Runtime | WSL2 Ubuntu 24.04, CUDA 12.8, PyTorch 2.11.0+cu128 |
| Protocol | Headless; single run per configuration; same 150-frame smoke setup |

## End-to-end results

| Pipeline | Pose estimation | Gaussian pose optimization | Wall time | End-to-end FPS | Speedup | Final ATE RMSE |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Coupled MonoGS | Photometric tracking | Enabled | 83.73 s | 1.79 | 1.00× | 0.78 cm |
| Decoupled MonoGS_Levelup | DPVO | Disabled | 24.88 s | 6.03 | 3.37× | 1.25 cm |

- **Speedup:** 3.37× higher end-to-end FPS; wall time reduced from 83.73 s to 24.88 s (−70.3%).
- **Accuracy trade-off:** final keyframe ATE RMSE increases by 0.48 cm, from 0.78 cm to 1.25 cm.
- **Measure:** FPS and wall time are end-to-end and include VO, Gaussian mapping, and backend/queue overhead; this is not a mapping-thread-only benchmark.

![End-to-end FPS and final ATE RMSE](pose_decoupling_performance.png)

## Trajectories

Camera trajectories for the two runs, Sim(3)-aligned to the ground truth for visualization:

![Camera trajectories for coupled MonoGS and decoupled MonoGS_Levelup](pose_decoupling_trajectory.png)

## Rendering examples

150-frame TUM fr3/office subset, 480×360, 150 frames at 14 fps.

**MonoGS_Levelup final rendering** (includes the later clarity-densification and planar-regularization mapping modules):

![MonoGS_Levelup rendering](rendering_monogs_levelup.gif)

## Additional reference result

A decoupled-only run on the full TUM fr3/office sequence (2515 frames, 491 keyframes) completed in 451.74 s at 5.57 FPS, with final ATE RMSE 0.04532 m.

## Notes

- ATE RMSE is computed on the final keyframe trajectory with `evo` using Sim(3) alignment in monocular mode; lower is better.

