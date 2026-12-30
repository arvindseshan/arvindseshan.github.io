---
layout: post
title: Camera-Shake Deblurring with Diffusion Models
date: 2026-12-30 13:00:00
description: An undergraduate research project on recovering sharp photographs and the underlying camera motion from a single blurry image. By pairing a pretrained diffusion prior with learned iterative blur estimation and a lightweight reconstruction stage, the approach handles both uniform and rotational camera shake with a strong quality–runtime tradeoff.
tags: Python visual-computing machine-learning
categories:
thumbnail: assets/img/blind-deblurring-blurry.png
thumbnail_hover: assets/img/blind-deblurring-sharp.png
featured: true
images:
  venobox: true
---

Removing camera-shake blur from a single photograph requires solving two coupled problems at once: recovering a sharp image and estimating the unknown camera motion that blurred it. Real-world camera shake can also include rotation, which causes the blur to vary across the frame rather than staying uniform.

In this project, I explored how to combine a pretrained diffusion image prior with explicit, iterative blur estimation so that image recovery and motion estimation reinforce each other during sampling. The approach progressively refines its blur estimate over the course of generation, supports spatially varying rotational camera motion, and finishes with a reconstruction step that enforces consistency with the blurry observation. Most of the pretrained diffusion backbone stays frozen, while lightweight auxiliary components and inference parameters are trained end-to-end to improve both restoration quality and runtime compared with existing diffusion-based solvers.

<div class="social mt-4">
  <a class="venobox" data-gall="blindDeblurring" href="{{ '/assets/img/blind-deblurring-examples.png' | relative_url }}">
    <img src="{{ '/assets/img/blind-deblurring-examples.png' | relative_url }}" alt="Qualitative comparison on synthetic 3-D camera shake and real camera shake" style="max-width: 100%; height: auto; border-radius: 4px;" />
  </a>
  <div class="caption mt-1" style="font-size: 0.875rem; color: var(--global-text-color-light);">
    Qualitative examples comparing blurry input, diffusion-based baselines, our method, and ground truth on synthetic 3-D rotational shake and recorded real camera shake. Insets show the estimated blur (colored by roll angle for 3-D shake).
  </div>
</div>
