# InferNEON evidence

Measured results for InferNEON: language models on a Raspberry Pi Compute Module 4 and a 2017 office PC with no operating
system, the Lambda Engine that builds each model's engine from its published files, speech to text on an Arduino Uno Q, and one 32B model
split across desktop PCs.
Every claim comes with its limits and with the source records it rests on.

**Start with [`START_HERE.html`](START_HERE.html)** (open it in a browser; it needs no network).

| File | Contents |
|---|---|
| `START_HERE.html` | The evidence page |
| `claims.csv` | Every claim (C01–C49): where it was measured, the result, its limits and its sources |
| `FACT_SHEET.txt` | The same claims as plain text |
| `EVALUATION_NOTES.txt` | How the measurements were taken and what they do not show |
| `sources/` | Source records S01–S43, with `SOURCE_INDEX.csv` and public references |
| `data/` | The measured data, one dated folder per update (latest `2026-12-25`) |
| `figures/` | Figures as PNG and SVG; `reproduce_figures.py` regenerates them from `data/` |
| `SHA256SUMS` | Checksums of every file |

## Check the files

```sh
sha256sum -c SHA256SUMS
```

Every line should end in `OK`. The records were checked against the original files before release; that is not an
independent audit.
