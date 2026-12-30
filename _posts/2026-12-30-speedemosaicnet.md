---
layout: post
title: "SpeeDemosaicNet: Enabling Efficient Deep Demosaicing"
date: 2026-12-30 11:00:00
description: Demosaicing is a process required for all modern cameras to reconstruct all three color channels (R, G, B) at full resolution. While classical algorithms for solving this problem run quickly, they suffer from poor quality on difficult edge cases. Neural methods for solving this problem can handle these edge cases, but run slowly for large images. We take DemosaicNet, an existing Convolutional Neural Network for performing demosaicing, and compress it using distillation, pruning, and quantization to get a range of models that run quickly on the Neural Engine of an Apple M-Series computer while preserving much of the original performance on difficult edge cases.
tags: Python machine-learning visual-computing
categories: class-projects
thumbnail: assets/img/speedemosaicnet-cover.png
images:
  venobox: true
---

<div class="text-center mb-3">
  <a class="venobox" data-gall="speedemosaicnet" href="{{ '/assets/img/speedemosaicnet-intro.png' | relative_url }}">
    <img src="{{ '/assets/img/speedemosaicnet-intro.png' | relative_url }}" alt="Demosaicing comparison between ground truth, Bayer mosaic, bilinear interpolation, and DemosaicNet" style="max-width: 100%; height: auto; border-radius: 4px;" />
  </a>
  <div class="caption mt-1" style="font-size: 0.875rem; color: var(--global-text-color-light);">
    Illustration of Bayer demosaicing: reconstructing full RGB color from a single-channel RGGB mosaic, comparing bilinear interpolation against DemosaicNet.
  </div>
</div>

Digital cameras use a Bayer color filter array so each pixel records only one color channel, and demosaicing must reconstruct the other two. Classical algorithms like bilinear interpolation and Malvar filters are fast but produce zippering, false color, and moiré artifacts on fine textures and sharp edges. Learned methods such as DemosaicNet handle these hard cases much better, but they are expensive to run on large frames.

In this group project, Rahul Goel, Nnamdi Obi, and I compressed DemosaicNet in PyTorch to run efficiently on the Apple M4 Neural Engine (ANE) via Core ML. We applied three complementary techniques in sequence: **knowledge distillation** into a compact two-scale student (combining a short half-resolution path, a wide quarter-resolution branch, and a bilinear-initialized linear skip, after finding that low-rank filters gave little speedup on the ANE), **structured channel pruning** (evaluating L2 norm, Taylor/Fisher importance, ThiNet-style regression, APoZ, sensitivity-based widths, Network Slimming, NetAdapt, and iterative pruning with L1, teacher, and FitNets hint fine-tuning), and **quantization** (guided by a roofline analysis showing DemosaicNet is compute-bound, evaluating FP16, BF16, FP8, and INT8 before deploying native Core ML FP16 and calibrated W8A8 INT8 models). I designed the pruning and fine-tuning methodology and Core ML/ANE modifications, and collaborated on combining all three optimization stages.

On an Apple M4 Neural Engine running 1080p frames in Core ML, distillation drove the biggest speedup because pruning and quantization cannot remove the teacher's full-resolution layers. Combining our techniques yields a range of operating points: the quantized student runs over **5× faster** (~100 fps) than the original teacher, the pruned and quantized student reaches **6× faster**, and the quantized teacher alone preserves nearly full quality at a **1.7× speedup**.

[Code (GitHub)](https://github.com/rahul-goel/SpeeDemosaicnet) · [Video Demo (YouTube)](https://youtu.be/nhZJsACXxIg)

<div class="social mt-4">
  <a class="venobox" data-gall="speedemosaicnet" href="{{ '/assets/img/speedemosaicnet-quant.jpg' | relative_url }}">
    <img src="{{ '/assets/img/speedemosaicnet-quant.jpg' | relative_url }}" alt="Qualitative comparison on hard moiré patches across Malvar, DemosaicNet, FP16, and W8A8 quantization" style="max-width: 100%; height: auto; border-radius: 4px;" />
  </a>
  <div class="caption mt-1" style="font-size: 0.875rem; color: var(--global-text-color-light);">
    Qualitative results on hard moiré validation patches comparing classical Malvar filtering against DemosaicNet, native FP16, and simulated channel-wide W8A8 INT8 quantization.
  </div>
</div>
