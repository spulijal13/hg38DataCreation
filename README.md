# hg38 exon conservation database

## Active notebooks

- `HG38_Exon_Conservation.ipynb`: exon preparation, phyloP calculation and external splice-score merging, in separate original cells.
- `Ultra_In.ipynb`: independent Ultra-In scoring, diagnostic summaries and normalization. All original multiz cells are preserved in order.

Calculation source is copied verbatim from the archived originals. Added Markdown explains sections, and one added setup cell in each notebook handles the organized paths. Saved cell outputs are cleared. The upstream notebook omits only the obsolete alternative splice-window cell and the undefined `data` scratch cell from Splice_Site_Calc. Original formulas, imports and behaviors have not been corrected or refactored.

Run setup first in either notebook. It creates `results/notebook_workspace/`, links reference inputs, copies saved writable tables only if absent, and changes the kernel's working directory there. The original relative filenames therefore work unchanged. Both notebooks share that working folder; avoid concurrent writes. Setup does not reset existing working results.

For normalization alone, run setup in Ultra_In, then its final original normalization code cell. For full scoring, run its original cells in order. For rebuilding main.csv, run the upstream stages first. There are no rebuild flags in these preservation versions.

The phyloP BigWig `data/inputs/hg38.phyloP100way.bw` is missing. The original upstream imports also require pygtftk, pyranges, numpy, pandas and pyBigWig. Splice sequence extraction/scoring was external to the original notebooks; keep the supplied score tables matched to the original row ordering.

The original Multiz warning about saved scores potentially predating the corrected calculation is preserved. Full scoring is expensive; it loads species annotation indexes and scans the alignment. Neither original calculation workflow was rerun as part of the cell-preservation change. Validation checked notebook format, Python syntax and exact source equality for all 110 copied cells.

## Files

- `data/inputs/`: filtered BioMart source, external splice scores, compressed alignment, species annotations and download log.
- `data/checkpoints/`: saved main table and Ultra-In summary.
- `results/existing/`: original normalized database.
- `results/notebook_workspace/`: shared outputs of the active notebooks, created by setup.
- `results/run_*/`: results from testing the earlier refactored notebook; retained as historical outputs.
- `archive/notebooks/`: six unchanged original notebooks and the superseded refactored consolidation.
- `archive/legacy/`: older data and intermediates. The original uncompressed alignment remains here and is linked by setup; do not delete it while using the original Ultra-In code.
- `archive/move_manifest.json`: paths from the initial organization.
- `archive/notebook_preservation.json`: original notebook hashes and copied-cell source hashes.
- Audit folder and root audit scripts: untouched, not inspected. Their old relative paths may require adaptation before running.

## Original notebook purposes

| Notebook | Purpose |
| --- | --- |
| Splice_Site_Calc | Filter exon metadata, assign row IDs and calculate splice windows |
| PhyloPCalc | Calculate mean exon phyloP from a BigWig |
| Splice_Site_Score_Merge | Join externally calculated donor/acceptor scores |
| multiz | Cross-species Ultra-In scoring, summaries and normalization |
| fail_multiz | Earlier coordinate-matching experiments |
| check | Splice diagnostics and species annotation downloads |

Unique research files were archived rather than permanently deleted. Archived original notebooks still use their original filenames and paths. Use the active notebooks' setup for the reorganized layout.
