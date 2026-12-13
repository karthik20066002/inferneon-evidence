InferNEON evidence — snapshot 2026-12-14

Open START_HERE.html in a browser (it needs no network). FACT_SHEET.txt is the plain-text version; read
EVALUATION_NOTES.txt before quoting a number.

- claims.csv: every result (C01-C39) with where it was measured, its limits and its source IDs. The page and the fact
  sheet are generated from it.
- sources/: source records S01-S32, SOURCE_INDEX.csv (with the SHA-256 of each original record) and public references.
- data/: the measured data, one dated folder per update.
- figures/: PNG and SVG figures; reproduce_figures.py regenerates them from data/.
- SHA256SUMS: check with  sha256sum -c SHA256SUMS

New in this snapshot: claims C36-C39 (a second speech model on the Uno Q, Whisper's encoder on the Uno Q's DSP, multi-core
repeatability on the Uno Q, and the Lambda Engine split checked on the laptop), and every claim reworded for plainness
with its numbers unchanged.

Only this folder is published. It holds no implementation, method documents, training settings, model weights,
correspondence or credentials.
