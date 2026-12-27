# The Hidden Cost of Skeletons

**End-to-End Latency, Memory, and Reliability Profiling of Raw-Pixel vs. Landmark-Based Sign Language Pipelines on Constrained Edge Hardware**

This repository provides the reproducibility package, exported ONNX models, benchmark CSV, and 300-DPI figures comparing raw-pixel vision backbones (`MobileNetV4-Small`, `EfficientNet-Lite0`) against skeleton-based pipelines (`MediaPipe HandLandmarker + 1D-CNN`).

All tables below are generated programmatically from `benchmark_summary.csv`.

---

## Stage 1 Results: Static NSL Alphanumeric (720p, 33 Classes)

### CPU-Locked Latency Breakdown (Kaggle CPU)

| Pipeline | Threads / Mode | Disk Size | Val Acc | Det. Rate | Prep / Extract | Inference | Total p50 | Total p95 | Prep Share |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **MediaPipe + 1D-CNN** | 1T IMAGE | 7.57 MB | 70.62% | 74.6% | 18.03 ms | 0.15 ms | **18.08 ms** | 20.02 ms | **99.2%** |
| **MediaPipe + 1D-CNN** | 2T IMAGE | 7.57 MB | 70.62% | 74.6% | 17.62 ms | 0.17 ms | **17.67 ms** | 19.13 ms | **99.0%** |
| **MobileNetV4-Small** | 1T | 9.65 MB | - | 100.0% | 1.12 ms | 3.97 ms | **5.07 ms** | 5.58 ms | **22.0%** |
| **MobileNetV4-Small** | 2T | 9.65 MB | - | 100.0% | 1.17 ms | 3.21 ms | **4.01 ms** | 6.22 ms | **26.8%** |
| **EfficientNet-Lite0** | 1T | 13.04 MB | 99.64% | 100.0% | 1.23 ms | 14.40 ms | **15.58 ms** | 16.89 ms | **7.9%** |
| **EfficientNet-Lite0** | 2T | 13.04 MB | 99.64% | 100.0% | 1.18 ms | 10.22 ms | **10.80 ms** | 16.08 ms | **10.4%** |

![CPU Latency Breakdown](figures/fig1_cpu_latency_breakdown.png)

### Qualcomm AI Hub Mobile Hardware Profile

| Model | Device | Runtime | Inference Latency | Peak Memory | QAI Hub Job ID |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **MobileNetV4-Small** | Galaxy S24 (SD 8 Gen 3) | QAI Hub ONNX | **0.245 ms** | 138.54 MB | `j5mrnjvyg` |
| **EfficientNet-Lite0** | Galaxy S24 (SD 8 Gen 3) | QAI Hub ONNX | **0.412 ms** | 145.97 MB | `jp28k24xp` |
| **1D-CNN (Classifier Only)** | Galaxy S24 (SD 8 Gen 3) | QAI Hub ONNX | **0.057 ms** | 123.81 MB | `jpye1974g` |
| **MobileNetV4-Small** | SD 7 Gen 4 QRD | QAI Hub ONNX | **5.115 ms** | 156.05 MB | `jp8oql18g` |
| **EfficientNet-Lite0** | SD 7 Gen 4 QRD | QAI Hub ONNX | **12.273 ms** | 166.43 MB | `jgdwxj2l5` |
| **1D-CNN (Classifier Only)** | SD 7 Gen 4 QRD | QAI Hub ONNX | **0.028 ms** | 149.80 MB | `jgjxvj78p` |

![Mobile Hardware Comparison](figures/fig2_mobile_hardware_comparison.png)

---

## Stage 2 Results: Dynamic Video (WLASL-Processed, 30 Clips / 2,021 Frames)

| Pipeline | Threads / Mode | Det. Rate | Prep / Extract | Inference | Total p50 | Total p95 | Prep Share |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **MediaPipe + 1D-CNN** | 1T VIDEO | 65.6% | 15.43 ms | 0.14 ms | **14.45 ms** | 21.78 ms | **99.1%** |
| **MediaPipe + 1D-CNN** | 2T VIDEO | 65.6% | 15.30 ms | 0.18 ms | **14.46 ms** | 22.57 ms | **98.8%** |
| **MobileNetV4-Small** | 1T | 100.0% | 1.11 ms | 3.89 ms | **4.96 ms** | 5.52 ms | **22.1%** |
| **MobileNetV4-Small** | 2T | 100.0% | 1.14 ms | 3.09 ms | **4.09 ms** | 5.81 ms | **26.9%** |

![Stage 1 vs Stage 2 Comparison](figures/fig3_stage1_vs_stage2_video.png)

---

## Datasets Used

* **Stage 1 (Static):** Nigerian Sign Language (NSL) Alphanumeric Dataset (`10.5281/zenodo.21672976`, Kaggle `adelekeadeniyan/nsl-alphanumeric-dataset`).
* **Stage 2 (Dynamic Video):** WLASL-processed (`risangbaskoro/wlasl-processed`).

## Citation

```bibtex
@misc{adeniyan2026hidden,
  author       = {Adeniyan, Adeleke},
  title        = {The Hidden Cost of Skeletons: End-to-End Latency and Memory Profiling of Raw-Pixel vs. Landmark-Based Sign Language Pipelines on Constrained Edge Hardware},
  year         = {2026},
  institution  = {Wesley University},
  url          = {[https://github.com/adelekeadeniyan/hidden-cost-of-skeletons](https://github.com/adelekeadeniyan/hidden-cost-of-skeletons)}
}
```
