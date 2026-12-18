---
date: 2026-12-17
title: "Key-Recoverable Conditional Flow Hijacking: Authorization-Aware Image Protection for DiT-Based In-Context Editing"
collection: "publications"
category: "conferences"
permalink: "/publication/key-recoverable-conditional-flow-hijacking"
excerpt: "An image-specific key lets authorized users restore reference-consistent editing while the protected image discourages unauthorized use."
venue: "ICLR"
publication_year: 2027
paperurl: "https://openreview.net/forum?id=ws864CxRZs"
authors: "Yuhao He, Jinyu Tian, Xianwei Zheng, Xingrun Wang, Hanyu Chen, Binze Wang, and Xinqi Jiang"
corresponding_authors: ["Jinyu Tian"]
abstract: "DiT-based in-context image editing has emerged as a powerful paradigm, but also enables unauthorized identity-preserving image manipulation, raising privacy and misuse concerns. Existing perturbation-based protections typically disrupt reference use indiscriminately, so legitimate users also lose the ability to perform reference-consistent editing once an image is protected. This motivates a more practical authorization-aware protection paradigm, moving beyond indiscriminate protection toward selective control over reference use. To this end, we introduce Key-Recoverable Conditional Flow Hijacking, an authorization-aware image protection framework for DiT-based in-context editing, where the same protected image blocks unauthorized reference-consistent editing while allowing authorized users to recover this capability with a valid credential. Our key insight is that the native visual- and text-conditioning pathways of a DiT act through different inputs but jointly influence the same target editing process, allowing a visual perturbation and a key embedding to form an asymmetric control pair. The visual perturbation disrupts unauthorized reference-conditioned editing, while the key embedding re-enables reference-consistent editing for authorized users. Our method only optimizes the protected image and its key embedding, leaving the pretrained editor unchanged and avoiding the cost of retraining or deploying an auxiliary recovery model. Experiments on FLUX.1-Kontext with CelebA-HQ and VGGFace2 demonstrate strong unauthorized protection and effective authorized recovery across standard and diverse editing prompts. For example, on CelebA-HQ under diverse edits, identity similarity drops from 0.78 for clean editing to 0.26 without the key and recovers to 0.68 with the correct key, while maintaining prompt alignment and visual quality. Further experiments verify key-specific recovery, sensitivity to protection hyperparameters, robustness to image transformations and purification, and transferability across unseen DiT-based editors."
image: "/images/publications/iclr-2027-key-recoverable.png"
image_alt: "Figure 1. Image protection and credential issuance, followed by editing with and without authorization."
links: [{"label": "Paper", "url": "https://openreview.net/pdf?id=ws864CxRZs"}, {"label": "OpenReview", "url": "https://openreview.net/forum?id=ws864CxRZs"}]
citation: "<strong>Y. H. He</strong>, J. Y. Tian, X. W. Zheng, X. R. Wang, H. Y. Chen, B. Z. Wang, and X. Q. Jiang, &ldquo;Key-Recoverable Conditional Flow Hijacking: Authorization-Aware Image Protection for DiT-Based In-Context Editing&rdquo;, <i>ICLR 2027</i>."
visible: true
generated_by: "curated"
source_url: "https://openreview.net/forum?id=ws864CxRZs"
bibtex: |-
  @inproceedings{he2027keyrecoverable,
    title     = {Key-Recoverable Conditional Flow Hijacking: Authorization-Aware Image Protection for {DiT}-Based In-Context Editing},
    author    = {Yuhao He and Jinyu Tian and Xianwei Zheng and Xingrun Wang and Hanyu Chen and Binze Wang and Xinqi Jiang},
    booktitle = {The Fifteenth International Conference on Learning Representations},
    year      = {2027},
    url       = {https://openreview.net/forum?id=ws864CxRZs}
  }
---

An image-specific key lets authorized users restore reference-consistent editing while the protected image discourages unauthorized use.

[[Paper]](https://openreview.net/pdf?id=ws864CxRZs) [[OpenReview]](https://openreview.net/forum?id=ws864CxRZs)
