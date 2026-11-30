---
layout: default
title: Megha Negi
---

# Megha Negi

**Botanist turned GeoAI researcher** · PhD researcher, Spatial Informatics, IIIT Hyderabad

[Google Scholar](https://scholar.google.com/citations?user=irjeZUEAAAAJ&hl=en) · [LinkedIn](https://linkedin.com/in/megha-n-6980ab257) · [GitHub](https://github.com/Meghhh) · megha26lucky@gmail.com

I build interpretable, uncertainty-aware machine-learning models on satellite data (SAR and optical) to monitor forest health across India, with a focus on knowing when these signals can be trusted for conservation and land-management decisions.

---

## Publications & Presentations

### [P1] Multi-Sensor Analysis of Tropical Forest Phenology across Eco-Topographic Gradients and Climatic Variability in Central India {#p1}

**M. Negi**, P. R. C. Prasad · *Environmental Monitoring and Assessment* (Springer) · minor revision completed; both reviewers recommend acceptance (Oct 2026)

**Abstract.** Understanding how vegetation phenology responds to climatic variability and topographic heterogeneity is critical for assessing forest resilience yet remains poorly quantified in tropical deciduous systems. We analysed phenological dynamics in Bori Wildlife Sanctuary, central India, using multi-sensor satellite data (Sentinel-2, Landsat-8, MODIS) from 2018 to 2024. GPR-smoothed NDVI and EVI time series across five complete July–June phenological years were used to derive seasonal metrics, including Start of Season (SOS), Peak of Season (POS), End of Season (EOS), and growing season length, together with greenness metrics including seasonal amplitude and the seasonal Area Under the Curve (AUC), alongside a CHIRPS rainfall climatology referenced to the 1991–2020 normal. Green-up occurred in late May (mean calendar DOY 150), some five weeks before monsoon onset, and the landscape-mean growing season averaged 279 days. Topography controlled the amplitude of the seasonal cycle but not its timing: amplitude declined monotonically from valleys to steep slopes and from low to high elevation in all eight sensor–index comparisons (Sentinel-2 NDVI, elevation rho = −0.79, corrected p = 0.024), while start of season varied by under three days across the full elevation gradient and the seasonal integral did not decline. No phenological year reached the −19% rainfall deficit defining a deficient monsoon, so drought response could not be tested; the clearest interannual signal was instead a rise in dry-season baseline greenness of 0.06–0.11 NDVI over the final two years, reproduced by all three sensors and uncorrelated with monsoon rainfall. Cross-sensor agreement in start of season was strongest between Landsat-8 and Sentinel-2 (rho = 0.98). These findings highlight the value of multi-sensor phenology for detecting climate-driven vegetation dynamics and supporting adaptive forest management.

**Highlights**
- Five July–June phenological years (2018–2024) from Sentinel-2, Landsat-8 and MODIS with GPR-smoothed NDVI/EVI; green-up in late May, ~5 weeks before monsoon onset.
- Terrain controlled the *amplitude* of the seasonal cycle but not its *timing*: amplitude fell from valleys to steep slopes in all eight sensor–index comparisons, while start of season varied by under three days.
- A rise in dry-season baseline greenness (0.06–0.11 NDVI) reproduced by all three sensors and uncorrelated with monsoon rainfall; Landsat-8 vs Sentinel-2 start-of-season agreement ρ = 0.98.


---

### [P2] When Reproducible Is Not Reliable: An Operating-Envelope Audit of MODIS NIRv Across Indian Forests {#p2}

**M. Negi**, K. C. Thumaty · *IEEE InGARSS 2026* · accepted (camera-ready submitted); to appear in IEEE Xplore

**Abstract.** Near-infrared reflectance of vegetation (NIRv) is widely used as a proxy for canopy structure and productivity, and a signal that repeats from year to year is often read as a signal that can be trusted. This work asks what such a truth-free reproducibility score actually measures, using MODIS MCD43A4 NIRv over Indian forests (500 m, 8-day, 2003–2023, with 3600 pixels balanced across three biomes and two canopy-cover levels, replicated on three independent samples). Reproducibility is taken as year-to-year repeatability and measured in the two standard ways: level stability (intraclass correlation, ICC) and cycle repetition (each pixel's own-climatology R²). Annual-level repeatability is high and lowest in dry deciduous forest (ICC 0.74 versus 0.91 in evergreen and montane forest), stable across samples, record lengths and quality masks. The two definitions disagree about canopy cover: dense canopy is more reproducible by level stability but less reproducible by cycle repetition, in every sample and within the same location. The disagreement follows from the signal-to-noise ratio, with cycle repetition tracking each pixel's seasonal signal-to-noise ratio almost exactly (r = 0.97), and dense canopy has the lower ratio in every biome. Interannual variation shared across pixels exceeds a noise null that preserves each pixel's own variability (6.8%, 1.6% and 3.2% of variance in deciduous, evergreen and montane forest, against at most 2.4%, 0.6% and 0.4% in 20 null draws), and is largest in dry deciduous forest. A reproducibility score for NIRv is therefore a property of signal-to-noise and of its definition, and should be reported with both.

**Highlights**
- 21-year (2003–2023) 8-day MODIS NBAR NIRv panel: 3,600 forest pixels (~2.0M composites) balanced across 3 biomes × 2 canopy-cover levels, replicated on three independent samples.
- Two standard reproducibility scores, level stability (ICC) and cycle repetition (own-climatology R²), disagree about canopy cover, explained by seasonal signal-to-noise (r = 0.97).
- Shared year-to-year variation exceeds a noise null that preserves each pixel's own variability; reproducibility should be reported with its definition and signal-to-noise.


---

### [P3] Explainable SAR-Optical Fusion Using SHAP-Enhanced Random Forests for Wetland Mapping {#p3}

**M. Negi**, P. R. C. Prasad · *IEEE InGARSS 2025*, pp. 882–886 · [DOI: 10.1109/INGARSS67683.2025.11583861](https://doi.org/10.1109/INGARSS67683.2025.11583861)

**Highlights**
- 42-feature Sentinel-1 + Landsat-8 + DEM stack over Kolleru Lake (Ramsar site), with nested spatial cross-validation and leakage checks.
- Fusion gained +3.8 pp accuracy and +4.1 pp macro-F1 over optical-only; SHAP showed SAR carries 8–24% of attribution across classes.

---

### [P5] Assessing the Impacts of Land Cover Change on Kolleru Lake Ecosystem: A Multi-Model Approach {#p5}

*IEEE InGARSS 2024*, Goa · poster presentation (abstract only; Rapid Interactive Session; not published in the proceedings)

**Highlights**
- Earth Engine change-detection pipeline (Landsat-8, Sentinel-1, SRTM) for 2014 → 2019 → 2024.
- Benchmarked classifiers across three epochs (Random Forest best; overall accuracy 77.8% → 95.4%); transition matrices quantified aquaculture encroachment on open water.

---

## Projects

### Deep learning for glacier & supraglacial feature segmentation · GlacierHack, IEEE InGARSS 2025 {#glacier}

Finalist (top 15 teams); two-member team.
- Phase 1: from-scratch binary U-Net (BCE + Dice). Phase 2: 4-class U-Net with an ImageNet-pretrained ResNet34 encoder and scSE attention (PyTorch), class-weighted CE + Focal + Dice loss.
- Leaderboard MCC 0.64 (binary) and 0.78 (4-class); the debris class reduced glacier over-prediction; lake failure traced to extreme class imbalance (~0.05% of pixels).

[Code & trained model](https://github.com/Meghhh/GlacierHack25)
