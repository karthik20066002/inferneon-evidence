InferNEON evidence — snapshot 2026-12-25

Open START_HERE.html in a browser (it needs no network). FACT_SHEET.txt is the plain-text version; read
EVALUATION_NOTES.txt before quoting a number.

- claims.csv: every result (C01-C49) with where it was measured, its limits and its source IDs. The page and the fact
  sheet are generated from it.
- sources/: source records S01-S43, SOURCE_INDEX.csv (with the SHA-256 of each original record) and public references.
- data/: the measured data, one dated folder per update (latest 2026-12-25).
- figures/: PNG and SVG figures; reproduce_figures.py regenerates them from data/.
- SHA256SUMS: check with  sha256sum -c SHA256SUMS

New in this snapshot:
- C49 (S43): Gemma 3 1B CUDA with the CUTLASS sm_89 FP16 prefill cubin merged to main and built via build.rs (f16acc: Q4 pp512 17652 tok/s, 1.27x llama-bench; Q8 pp512 16519 tok/s, 1.08x), re-measured 2026-12-25.
- C48 (S42): Gemma 3 1B on CUDA with standalone CUTLASS sm_89 FP16 prefill cubin (f16acc: Q4 pp512 20003 tok/s, 1.43x llama-bench; Q8 pp512 18761 tok/s, 1.23x).
- C45 (S39): Qwen3-32B, too big in 8-bit for one PC's memory, split across two and four PCs.
- C46 (S40): many requests at once on one, two and four PCs.
- C47 (S41): splitting a small model across PCs does not help at full load.
- C44 (S38): Gemma 3 1B on CUDA (inferneon-nv custom sm_89 cubins, no cuBLAS/CUTLASS) vs llama-bench -ngl 99 on RTX 4070 Laptop GPU.
- Previous snapshot (2026-12-22): C40 (S33), C41 (S34), C42 (S35), C38 updated (S36), C43 (S37).

Only this folder is published. It holds no implementation, method documents, training settings, model weights,
correspondence or credentials.
