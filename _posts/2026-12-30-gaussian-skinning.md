---
layout: post
title: Robust Skinning for Articulated Gaussian Characters
date: 2026-12-30 12:00:00
description: The goal of this project is to enable high-quality renders of rigged 3D Gaussian characters. The core challenge is to skin anisotropic Gaussians in a way that keeps their sharpness on training poses and stays clean on new, larger bends. I extended RigGS to skin anisotropic Gaussians robustly at joints by applying the blended LBS matrix to each Gaussian’s covariance and flooring its two shorter axes to their trained widths. Gaussians stay anisotropic away from joints and become rounder at joints.
tags: visual-computing graphics
categories: class-projects
thumbnail: assets/img/gaussian-skinning-cover.png
images:
  venobox: true
---

<div class="text-center mb-3">
  <a class="venobox" data-gall="gaussianSkinning" href="{{ '/assets/img/gaussian-poses.png' | relative_url }}">
    <img src="{{ '/assets/img/gaussian-poses.png' | relative_url }}" alt="Captured character posed into new poses with anisotropic Gaussians" style="max-width: 100%; height: auto; border-radius: 4px;" />
  </a>
  <div class="caption mt-1" style="font-size: 0.875rem; color: var(--global-text-color-light);">
    A captured character posed into new poses and rendered with anisotropic Gaussians skinned with the blend matrix and width floor.
  </div>
</div>

RigGS enables rigging and posing 3D Gaussian reconstructions from monocular video, but it defaults to isotropic (spherical) Gaussians because they are rotation invariant. While simple to animate, spherical Gaussians fit thin structures such as cloth folds, hair, and fingers poorly. RigGS's anisotropic ablation rotates each ellipsoid by a single averaged bone rotation using NLERP of quaternions, which keeps every Gaussian's full length and causes long ellipsoids to protrude as visible spikes at bent joints—especially in unseen poses far from the training distribution.

In this project, I extended RigGS to skin anisotropic Gaussians robustly by applying the linearly blended skinning (LBS) matrix directly to each Gaussian's covariance rather than using a single rotation. Because the blended matrix is an average of rotations, its singular values are at most 1: away from joints it acts nearly as a pure rotation, preserving trained shapes, while at bent joints it naturally shrinks long Gaussians instead of spiking. To prevent non-uniform shrinking from collapsing Gaussians aligned with a joint's hinge or twist axis into thin hairline strands, I added a **width floor** that computes the eigendecomposition of the transformed covariance and clamps its two shorter axes to their trained widths while leaving the long axis free to shrink. I also implemented and compared several alternatives—Markley eigenvector quaternion averaging, the full Jacobian of LBS (whose noisy learned weight gradients twisted Gaussians by 30–45° at sharp bends), and thresholded selective rounding.

I evaluated the approach on RigGS's released rigs for the D-NeRF `jumpingjacks` and `hook` scenes, on unseen natural poses using quantitative spike and strand metrics, and on a synthetic skinned arm tested at bends well beyond the training range. The width floor matches NLERP's quality on training poses, maintains a clear lead over NLERP on large bends, and reduces spikes by roughly 3–4× on unseen `jumpingjacks` poses while avoiding the thin strand artifacts produced by the plain blend matrix alone.

<div class="social mt-4">
  <div class="mb-4">
    <a class="venobox" data-gall="gaussianSkinning" href="{{ '/assets/img/gaussian-unseen.png' | relative_url }}">
      <img src="{{ '/assets/img/gaussian-unseen.png' | relative_url }}" alt="Comparison on unseen jumpingjacks and hook poses with detail offsets off and on" style="max-width: 100%; height: auto; border-radius: 4px;" />
    </a>
    <div class="caption mt-1" style="font-size: 0.875rem; color: var(--global-text-color-light);">
      Unseen poses of <code>jumpingjacks</code> and <code>hook</code> comparing spherical Gaussians, anisotropic + NLERP, and the blend matrix with width floor (detail offsets off vs. on).
    </div>
  </div>
  <div>
    <a class="venobox" data-gall="gaussianSkinning" href="{{ '/assets/img/gaussian-strands.png' | relative_url }}">
      <img src="{{ '/assets/img/gaussian-strands.png' | relative_url }}" alt="Close-up comparison of spike and strand artifacts across skinning methods" style="max-width: 100%; height: auto; border-radius: 4px;" />
    </a>
    <div class="caption mt-1" style="font-size: 0.875rem; color: var(--global-text-color-light);">
      Close-up comparison on unseen <code>jumpingjacks</code> poses: NLERP produces spikes, the blend matrix without a floor creates thin strand artifacts along the sleeve, and the width floor largely removes them.
    </div>
  </div>
</div>
