<!-- Badges -->
[![Model](https://img.shields.io/badge/%F0%9F%A4%97%20Model-spotnackgen--sm8750-yellow.svg)](https://huggingface.co/spotnack/spotnackgen-sm8750-qnn)

<!-- Logo: -->
<div align="center">
  <a href="https://spotnack.com" target="_blank" rel="noopener noreferrer">
    <img src="assets/icon.png" height="250" width="250" alt="Logo">
  </a>
</div>

<!-- Title: -->
<div align='center'>
  <h1> Spotnack AI </h1>
  <h2> On-Device AI Inference Pipelines for Image-to-3D Mesh Generation and 3D Gaussian Splatting </h2>
</div>

<!-- Demo: -->
<div align='center'>
  <h2><a href="https://spotnack.com"> Download the Mobile App </a></h2>
</div>

# Table of Contents

- [About](#about)
- [On-Device AI Inference Pipelines](#pipelines)
- [Benchmark](#benchmark)

---

# About

Two on-device AI inference pipelines for image-to-3D mesh generation (SpotnackGen) and 3D Gaussian Splatting (SpotnackSplat). Each pipeline processes an AI model comprising approximately 2 billion parameters and is optimized for Qualcomm NPUs. Compilation time on a low-end laptop involved block-wise ONNX model export and adapting unsupported neural network operators for hardware compatibility.

Tech stack: C++, ONNX Runtime, and Qualcomm QNN.
    
<p align="center">
  <a href="https://spotnack.com" target="_blank" rel="noopener noreferrer">
    <img src="https://github.com/camponogaraviera/camponogaraviera.github.io/blob/main/assets/spotnack/ai_inference.gif" width="65%" />
  </a>
</p>

---

<!-- #region AI Pipeline -->
<details>
  <summary><h1 id="pipelines">On-Device AI Inference Pipelines</h1></summary>

<p align="center">
  <img src="./assets/ai_inference_pipeline.png" width="50%" />
</p>

## SpotnackGen

<p align="center">
  <img src="./assets/spotnack_gen_ai_pipeline.png" width="100%" />
</p>

## SpotnackSplat

<p align="center">
  <img src="./assets/spotnack_splat_ai_pipeline.png" width="100%" />
</p>

</details>
<!-- #endregion -->

---

<!-- #region Benchmark -->
<details>
  <summary><h1 id="benchmark">Benchmark</h1></summary>

<table>
  <tr>
    <th>Metric</th>
    <th>SpotnackGen (mesh)</th>
    <th>SpotnackSplat (Gaussian splats)</th>
  </tr>
  <tr>
    <td>Match with the original FP32 model</td>
    <td>Chamfer/diagonal 4.0-5.5e-3, F-score 0.917-0.987, IoU 0.958-0.974 on 5 test images (pass: ≤ 1e-2, ≥ 0.90, ≥ 0.95).</td>
    <td>Every part within 0.7% of PyTorch FP32. Splats look the same as the original's.</td>
  </tr>
  <tr>
    <td>Conversion time</td>
    <td>170 s (98 s at 25 sampling steps).</td>
    <td>~287 s with ~8.8 GB RAM free (~509 s on a crowded phone).</td>
  </tr>
  <tr>
    <td>Sampling steps (default)</td>
    <td>50</td>
    <td>10</td>
  </tr>
  <tr>
    <td>Guidance scale (default)</td>
    <td>7.0</td>
    <td>3.0</td>
  </tr>
  <tr>
    <td>NPU memory during a conversion</td>
    <td>5.3 GB.</td>
    <td>5.8 GB (3.85 GB when parts load one at a time).</td>
  </tr>
  <tr>
    <td>Model download</td>
    <td>5.2 GB.</td>
    <td>5.1 GB.</td>
  </tr>
  <tr>
    <td>Offline</td>
    <td>Yes.</td>
    <td>Yes.</td>
  </tr>
  <tr>
    <th colspan="3"><strong>Hardware:</strong> Snapdragon 8 Elite (SM8750, Hexagon V79), 16 GB RAM.</th>
  </tr>
</table>

</details>
<!-- #endregion -->
