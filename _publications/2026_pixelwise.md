---
title: "Pixel-Wise Multimodal Contrastive Learning for Remote Sensing Images"
collection: publications
permalink: /publication/2026-pixelwise
excerpt: 'Published in Sensors 26(24), 8039, 2026.'
date: 2026-01-08
venue: 'Sensors 26(24), 8039'
venue_short: 'Sensors'
paperurl: 'https://www.mdpi.com/1424-8220/26/24/8039'
doi: '10.3390/s26248039'
citation: 'Stival, L., da Silva Torres, R., & Pedrini, H. (2026). "Pixel-Wise Multimodal Contrastive Learning for Remote Sensing Images." <i>Sensors</i>, 26(24), 8039. https://doi.org/10.3390/s26248039'
authors: 'Leandro Stival, Ricardo da Silva Torres, Helio Pedrini'
authors_short: '<b>L. Stival</b>, R. da S. Torres, H. Pedrini'
tldr: 'Self-supervised pretraining that aligns each pixel''s vegetation index time series with its surrounding image patch, without labels. It helps most with frozen encoders and 1% to 10% of the labels.'
teaser: '/images/papers/pixelwise-overview.png'
teaser_alt: 'Pipeline of pixel-wise multimodal self-supervised learning from satellite image time series.'
selected: true
---

**Authors:** Leandro Stival, Ricardo da Silva Torres, Helio Pedrini

**Venue:** Sensors, 26(24), 8039

**Year:** 2026

**DOI:** [10.3390/s26248039](https://doi.org/10.3390/s26248039)

**Abstract:**  
In Earth Observation (EO), effectively modeling the fine-grained temporal evolution of land surfaces while retaining spatial context remains a challenge. A fundamental trade-off persists in existing deep learning approaches: patch-based methods often aggregate local temporal signals, blurring fine-scale dynamics, while pixel-wise 1D models inherently lack the receptive field to incorporate broader spatial semantics. To resolve this dilemma, we propose Pixel-wise Multimodal Contrastive (PIMC) learning, a novel self-supervised framework that aligns local temporal dynamics with spatial context. Our main contribution is pixel-to-patch alignment: we align a pixel’s vegetation index time series (NDVI, EVI, and SAVI) with the surrounding RGB patch, without labels. The series is read either as a 1D sequence or as a 2D recurrence plot, which encodes non-linear temporal dependencies as visual textures and lets standard 2D vision encoders extract temporal features. We evaluate PIMC on PASTIS (pixel classification and forecasting), EuroSAT (land cover classification), and two datasets unseen in pre-training: m-so2sat (image encoder) and TimeSen2Crop (temporal encoder). We compare frozen and fine-tuned encoders, with 1% to 100% of the labels, against the same networks trained from scratch or with SimCLR, foundation models (MOMENT, Chronos-2, Galileo, and Presto), L-TAE, and XGBoost. PIMC gives its largest gains with frozen encoders and 1% to 10% of the labels; with all labels and fine-tuning, it matches training from scratch.

[BibTeX entry]
```bibtex
@article{s26248039,
  author  = {Stival, Leandro and da Silva Torres, Ricardo and Pedrini, Helio},
  title   = {Pixel-Wise Multimodal Contrastive Learning for Remote Sensing Images},
  journal = {Sensors},
  volume  = {26},
  year    = {2026},
  number  = {24},
  article-number = {8039},
  url     = {https://www.mdpi.com/1424-8220/26/24/8039},
  issn    = {1424-8220},
  doi     = {10.3390/s26248039}
}
```
