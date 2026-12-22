InferNEON evidence — snapshot 2026-12-22

Open START_HERE.html in a browser (it needs no network). FACT_SHEET.txt is the plain-text version; read
EVALUATION_NOTES.txt before quoting a number.

- claims.csv: every result (C01-C43) with where it was measured, its limits and its source IDs. The page and the fact
  sheet are generated from it.
- sources/: source records S01-S37, SOURCE_INDEX.csv (with the SHA-256 of each original record) and public references.
- data/: the measured data, one dated folder per update (latest 2026-12-22).
- figures/: PNG and SVG figures; reproduce_figures.py regenerates them from data/.
- SHA256SUMS: check with  sha256sum -c SHA256SUMS

New in this snapshot:
- C40 (S33): matched 4-thread Gemma 3 1B CPU server benchmark on AMD Ryzen 9 8945HS vs llama.cpp (fast and exact).
- C41 (S34): Gemma 3 1B on the Arduino Uno Q CPU vs llama.cpp (interleaved, different harnesses).
- C42 (S35): full Cohere Transcribe 2 Nano speech-to-text pipeline on the Uno Q (5.76 s / 10.4 s clip, RTF 0.552).
- C38 updated (S36): Uno Q multi-core non-repeatability resolved by capping 2016000 kHz to 1804800 kHz (0 errors across 1-4 cores).
- C43 (S37): Uno Q Adreno 702 OpenCL exactness gates and CPU/GPU sweep (0 mismatches; GPU ~10x slower than CPU under Mesa).

Only this folder is published. It holds no implementation, method documents, training settings, model weights,
correspondence or credentials.
