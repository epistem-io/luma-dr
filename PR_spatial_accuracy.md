## Summary

Syncs the Luma Development Reference with the `spatial-accuracy` branch of `luma-stack` (`src/luma_ge/classification.py` and `src/luma_ge/__init__.py`), documenting spatial uncertainty layers, per-class confusion summarization, active-learning candidate sample site suggestion, and updated references, while removing the deleted `compute_log_loss_from_arrays()` helper.

```diff
 luma-dr/
 ├── 06_classification.qmd      # +77/-17 (overview, inputs/outputs, process, callouts)
 │   ├── #sec-soft-classification
 │   │   + include_uncertainty & include_entropy (post-smoothing, MULTIPROBABILITY)
 │   │   + model_info['uncertainty_bands'] & ValueError guards (ovr / hard)
 │   ├── #sec-multitemporal-classification
 │   │   + forwards include_uncertainty / include_entropy for soft multiprobability
 │   ├── #sec-review-model-result
 │   │   - compute_log_loss_from_arrays() prose, callout, and error block
 │   ├── #sec-model-uncertainty          (new)
 │   │   + compute_uncertainty_layers(): confusion, tie-safe runner_up, entropy, K=1 edge case
 │   │   + summarize_class_confusion(): grouped AOI mean confusion & pixel count
 │   │   + Feature Note distinguishing RF tree agreement from ground truth
 │   │   + literature context (@comber_spatial_2012, @Loosevelt_2012, @Tamga_2023)
 │   └── Active Learning Sample Suggestion (new)
 │       + suggest_sample_sites() & select_spaced_candidates()
 │       + eligibility masking, bounded sampling, Haversine spacing, re-training practice
 │       + Related Functions & Error Handling Notification callouts (@Su_2020)
 ├── 07_accuracy.qmd            # removed compute_log_loss_from_arrays() reference
 ├── 09_multitemporal.qmd       # noted include_uncertainty/include_entropy forwarding -> @sec-model-uncertainty
 └── references.bib             # +comber_spatial_2012, +shannon_mathematical_1948,
                                # +Loosevelt_2012, +Tamga_2023, +Su_2020
```

Commits included (`main...HEAD`, 4 files, `+140/-20`):
- `fcabc88` — initial draft on spatial accuracy assessment
- `332998e` — add active learning section and improve references

## Changes Made

### `06_classification.qmd`
- **Module Overview**: Added spatial uncertainty/confusion mapping, wall-to-wall per-class confusion summarization, and active-learning candidate sample site suggestion.
- **Input table**:
  - Added `include_uncertainty=False` and `include_entropy=False` (requiring `'multiprobability'`) under *Classification & smoothing options*.
  - Added *Spatial uncertainty & active-learning options* (`scale`, `n_samples`, `min_distance_m`, `strategy`, `confusion_threshold`, `uncertainty_quantile`, `target_classes`, `oversample_factor`, `max_candidates`, `seed`, `tile_scale`, `max_pixels`).
  - Added *Area of Interest (AOI)* referencing `@sec-module-1`.
- **Output list**:
  - Updated soft classification output to include optional `confusion`, `runner_up`, and `entropy` bands for `MULTIPROBABILITY` runs (with optional `classification`/`confidence`).
  - Added optional wall-to-wall per-class confusion summary and suggested active-learning candidate sample sites (`EPSG:4326` `GeoDataFrame` and optional `ee.FeatureCollection`).
- **Hard and Soft Classification (`#sec-soft-classification`)**:
  - Noted `'multiprobability'` supports spatial uncertainty diagnostics (`@sec-model-uncertainty`) and fixed minor typo/parenthesis.
  - Noted Gaussian smoothing runs prior to deriving optional uncertainty bands.
  - Documented `include_uncertainty` and `include_entropy` in inference (usable independently of `include_final_map`) and `model_info['uncertainty_bands']` when `return_model=True`.
  - Updated `Related Functions` and `Error Handling Notification` callouts for `ValueError` guards when uncertainty/entropy flags are requested with `mode='ovr'` (`soft_classification()`) or `mode='hard'` (`classify_with_model()`).
- **Multitemporal Classification (`#sec-multitemporal-classification`)**: Noted that `include_uncertainty` and `include_entropy` are forwarded to `soft_classification()` and `classify_with_model()` for every period when `classification_type='soft'` and `soft_mode='multiprobability'`.
- **Reviewing classification model's quality (`#sec-review-model-result`)**: Removed prose, `Related Functions` entry, and `Error Handling Notification` callout for the deleted `classification.compute_log_loss_from_arrays()`.
- **Classification Model's Uncertainty (`#sec-model-uncertainty`)**: Added new subsection covering:
  - Literature context referencing `@comber_spatial_2012`, `@Loosevelt_2012`, and `@Tamga_2023`.
  - `compute_uncertainty_layers()` — server-side probability normalization, margin-based `confusion` formula, tie-safe `runner_up`, optional normalized Shannon `entropy` formula (`@shannon_mathematical_1948`), and `K = 1` edge case.
  - `Feature Note` caution distinguishing internal Random Forest tree agreement from ground-truth accuracy.
  - `summarize_class_confusion()` — single grouped `reduceRegion` (`mean` + `count`, `bestEffort=True`) per-class summary sorted by `mean_confusion` descending.
- **Active Learning Sample Suggestion**: Added new dedicated subsection (`@Su_2020`) documenting `suggest_sample_sites()` and `select_spaced_candidates()` (eligibility masking, bounded server-side sampling, Haversine spatial spacing, output schema, and train-only re-training practice), followed by `Related Functions` and `Error Handling Notification` callouts covering all four new functions.

### `07_accuracy.qmd`
- Removed the reference to the deleted `classification.compute_log_loss_from_arrays()` under **Multi-Class Cross-Entropy Loss (Log Loss)**.

### `09_multitemporal.qmd`
- Noted in `#sec-mt-classification` that `classify_multitemporal()` accepts `include_uncertainty=False` and `include_entropy=False` for `multiprobability` soft runs and links to `@sec-model-uncertainty`.

### `references.bib`
- Added `comber_spatial_2012` (Comber et al., 2012).
- Added `shannon_mathematical_1948` (Shannon, 1948).
- Added `Loosevelt_2012` (Loosvelt et al., 2012).
- Added `Tamga_2023` (Kanmegne Tamga et al., 2023).
- Added `Su_2020` (Su et al., 2020).

## Evidence

- **Before:**
  - `06_classification.qmd` lacked documentation for spatial uncertainty bands, `compute_uncertainty_layers()`, `summarize_class_confusion()`, `suggest_sample_sites()`, `select_spaced_candidates()`, and the new `include_uncertainty`/`include_entropy` flags.
  - `06_classification.qmd` and `07_accuracy.qmd` still referenced `classification.compute_log_loss_from_arrays()`, which was removed from `luma-stack`.
  - `references.bib` lacked entries for Comber et al. (2012), Shannon (1948), Loosvelt et al. (2012), Kanmegne Tamga et al. (2023), and Su et al. (2020).

- **After:**
  - `python .agents/skills/luma-dr-sync/scripts/verify_dr_symbols.py 06_classification.qmd 07_accuracy.qmd 09_multitemporal.qmd` exited `0`:
    ```text
    === 06_classification.qmd ===
      OK (all Related Function symbols, @sec- anchors, and @bib citations resolved)
    === 07_accuracy.qmd ===
      OK (all Related Function symbols, @sec- anchors, and @bib citations resolved)
    === 09_multitemporal.qmd ===
      OK (all Related Function symbols, @sec- anchors, and @bib citations resolved)

    Summary: 0 error(s), 0 warning(s).
    ```
  - `quarto render 06_classification.qmd --to html` exited `0` (`_book\06_classification.html` created cleanly on `332998e`).
  - `quarto render 07_accuracy.qmd --to html` and `quarto render 09_multitemporal.qmd --to html` exited `0` (unchanged since `fcabc88`).

## Merge Danger

**Door:** two-way

Documentation-only changes across three `.qmd` chapters and `references.bib` (no code, schema, or `_quarto.yml` structural edits); trivial to revert with a single `git revert`.

**Blast Radius:** low

Affects rendered HTML/PDF documentation for Chapters 6, 7, and 9 only. Should be merged alongside (or after) the corresponding `luma-stack` `spatial-accuracy` PR so documented symbols and the removed `compute_log_loss_from_arrays()` match `main`.
