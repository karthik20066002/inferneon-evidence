Records added 2026-12-11.

Arduino Uno Q (Qualcomm QRB2210: four Cortex-A53 cores and a Hexagon DSP), running Linux, not bare metal:

  unoq-whisper-vs-whisper-cpp.csv
                        Whisper-tiny speech to text, the Lambda Engine against whisper.cpp, 4 threads,
                        101 LibriSpeech test-clean utterances; model time (encoder and decoding), the
                        audio front end excluded (10-11 December)
  unoq-whisper-vs-whisper-cpp-per-utterance.csv
                        the same, per utterance
  unoq-whisper-vs-onnxruntime.csv
                        the same set against onnxruntime (30 November)
  unoq-dsp-audio-front-end.csv
                        the audio features computed by this project's code on the DSP, checked value for
                        value against a CPU reference; synthetic audio (29 November)

Laptop:

  lambda-engine-tier1-real-weights.csv
                        21 published checkpoints on their real weights, now including a speech model
                        (Whisper), and Gemma 3 4B's vision tower alone
