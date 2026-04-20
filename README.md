# SSVD: Structured SVD for Parameter-Efficient Fine-Tuning in ASR

This repository is the main public implementations for **SSVD** and **SSVD-O**.

## Papers

- Pu Wang, Shinji Watanabe, and Hugo Van hamme,  
  **SSVD: Structured SVD for Parameter-Efficient Fine-Tuning and Benchmarking under Domain Shift in ASR**,  
  *IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)*, 2025.

- Pu Wang, Shinji Watanabe, and Hugo Van hamme,  
  **SSVD-O: Parameter-Efficient Fine-Tuning with Structured SVD for Speech Recognition**,  
  *Proc. ICASSP 2026*.

## Overview

This repository provides:
- installation instructions for SSVD / SSVD-O
- ESPnet integration examples
- links to the extended LoRA backend used by the implementation

The current implementation uses:
- an extended LoRA backend: `https://github.com/wangpuup/LoRA`
- an ESPnet integration branch with configurable adapter backend selection

## Installation

```bash
pip install git+https://github.com/wangpuup/LoRA@ssvd
```

## ESPnet usage
An example ESPnet adapter configuration is provided in:

`examples/espnet/sample_adapter.yaml`

## Citation

If you use this code, please cite:
```BibTeX
@inproceedings{wang2025ssvd,
  author    = {Pu Wang and Shinji Watanabe and Hugo Van hamme},
  title     = {SSVD: Structured SVD for Parameter-Efficient Fine-Tuning and Benchmarking under Domain Shift in ASR},
  booktitle = {IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)},
  year      = {2025}
}

@inproceedings{wang2026ssvdo,
  author    = {Pu Wang and Shinji Watanabe and Hugo Van hamme},
  title     = {SSVD-O: Parameter-Efficient Fine-Tuning with Structured SVD for Speech Recognition},
  booktitle = {Proc. ICASSP},
  year      = {2026}
}
```

## Contact

For questions related to the SSVD / SSVD-O, please contact:

- Pu Wang (pu.wang@esat.kuleuven.be)