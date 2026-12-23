InferNEON evidence — snapshot 2026-12-23

Open START_HERE.html in a browser (it needs no network). FACT_SHEET.txt is the plain-text version; read
EVALUATION_NOTES.txt before quoting a number.

- claims.csv: every result (C01-C47) with where it was measured, its limits and its source IDs. The page and the fact
  sheet are generated from it.
- sources/: source records S01-S41, SOURCE_INDEX.csv (with the SHA-256 of each original record) and public references.
- data/: the measured data, one dated folder per update (latest 2026-12-23).
- figures/: PNG and SVG figures; reproduce_figures.py regenerates them from data/.
- SHA256SUMS: check with  sha256sum -c SHA256SUMS

New in this snapshot:
- C45 (S39): Qwen3-32B, too big in 8-bit for one PC's memory, split across two and four PCs.
- C46 (S40): many requests at once on one, two and four PCs.
- C47 (S41): splitting a small model across PCs does not help at full load.
- C44 (S38): Gemma 3 1B on CUDA (inferneon-nv custom sm_89 cubins, no cuBLAS/CUTLASS) vs llama-bench -ngl 99 on RTX 4070 Laptop GPU.
- Previous snapshot (2026-12-22): C40 (S33), C41 (S34), C42 (S35), C38 updated (S36), C43 (S37).

Only this folder is published. It holds no implementation, method documents, training settings, model weights,
correspondence or credentials.
