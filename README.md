# Lithology Visualization and Advanced Well-Log Plots

## Repository archived after consolidation

This repository is retained as a historical record of the earlier lithology-visualization notebook. Active development has moved to the consolidated project:

**[Well-Log QC, Lithology Prediction & Uncertainty Analysis](https://github.com/arnab-mitra/Well-Log-Data-Analysis)**

The consolidation brings the earlier visualization work into a broader, reproducibility-focused workflow covering FORCE 2020 data provenance, LAS ingestion, quality control, well-grouped modelling, uncertainty analysis, persisted artifacts, and an artifact-driven Streamlit review interface.

## What moved

| Earlier repository concern | Consolidated location/direction |
|---|---|
| Notebook-based lithology visualization | Workflow notebook and reusable plotting/dashboard components |
| Single local CSV input | Published FORCE 2020 LAS archive with checksum and provenance records |
| Ad hoc interpretation plots | Saved prediction/QC artifacts reviewed by `app.py` |
| Standalone experiment | Package-oriented QC, feature, model, and evaluation workflow |

The historical `Lithology Visualization.ipynb` and `15_9-19.csv` are not maintained on this archive branch. No performance result should be inferred from their removal or from the consolidation itself.

## Migration guidance

For new work:

1. clone `https://github.com/arnab-mitra/Well-Log-Data-Analysis`;
2. follow its README for environment setup and FORCE 2020 acquisition;
3. use its documented grouped-by-well evaluation protocol; and
4. open issues or submit changes in the consolidated repository.

Existing links may continue to reference this repository for historical context, but fixes, features, dataset documentation, reproducibility work, and dashboard changes should target the consolidated project. There is no automatic compatibility guarantee for old notebook paths, cell outputs, local CSV schemas, or plotting calls.

## Data and license note

The historical input data and the FORCE 2020 dataset are third-party materials and are not relicensed by repository code licenses. Review provenance and applicable terms in the consolidated project's `data/README.md` and `data/registry.json` before reuse or redistribution.
