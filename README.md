<div align="center">

# CDO: Conditioning Deformation Operators for Adaptive Multi-Task Trajectory Generation

[![Conference](https://img.shields.io/badge/AAAI-2027-blue)](https://aaai.org/conference/aaai/aaai-27/)
[![Paper](https://img.shields.io/badge/arXiv-Coming%20Soon-b31b1b)](#)

</div>

Official repository for the AAAI-27 paper "CDO: Conditioning Deformation Operators for Adaptive Multi-Task Trajectory Generation".

## Overview

CDO (Conditioning Deformation Operators) is a multi-task trajectory generation method that learns from disjoint, unlabeled single-task demonstrations of exploration, navigation, and dynamic obstacle avoidance. Instead of inferring a task token or switching among task-specific policies, CDO reshapes the conditioning signal of a single shared diffusion trajectory decoder through a learned, context-dependent mixture of affine deformations. An ambiguity-gated regularizer lets the policy commit to one behavior when the context is unambiguous and blend behaviors in transitional states, so that the robot can, for example, keep making progress toward its goal while avoiding a moving obstacle. The policy is evaluated in simulation and deployed on physical robots without test-time tuning.

## Release Status

The codebase is currently being cleaned and documented for public release. Planned contents include:

- Simulation environment for the explore / navigate / avoid task
- Training code for the diffusion backbone and the conditioning deformation operator
- Evaluation scripts, including the out-of-distribution settings and baselines

## Citation

If you find this work useful in your research, please consider citing:

```bibtex
@inproceedings{dong2027cdo,
  title     = {{CDO}: Conditioning Deformation Operators for Adaptive Multi-Task Trajectory Generation},
  author    = {Dong, Yubo and Xiong, Ziqin and Li, Jianan and Yang, Penghui and Wang, Liansheng and Zhao, Bin and Dong, Peng and Wang, Zhigang},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)},
  year      = {2027}
}
```
