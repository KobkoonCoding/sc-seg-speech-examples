# Speech examples for the SC-SEG paper

Listening page: https://kobkooncoding.github.io/sc-seg-speech-examples/

| File | Content |
|---|---|
| `m_clean.wav`, `w_clean.wav` | clean recordings (male, female), 8 kHz, 9 s, 16-bit |
| `m_chaos.wav`, `w_chaos.wav` | degraded by the chaotic gain of the paper, 32-bit float |
| `m_refined.wav`, `w_refined.wav` | refined by the SC-SEG algorithm, 32-bit float |

## Source

Utterances `251-136532-0000` (male, LibriVox reader "Mark Nelson") and
`2412-153954-0004` (female, LibriVox reader "calystra") from the dev-clean subset of the
[LibriSpeech ASR corpus](https://www.openslr.org/12) (OpenSLR SLR12) by Vassil Panayotov,
Guoguo Chen, Daniel Povey and Sanjeev Khudanpur. LibriSpeech is derived from public-domain
audiobooks of the [LibriVox](https://librivox.org/) project.

V. Panayotov, G. Chen, D. Povey, S. Khudanpur, "Librispeech: an ASR corpus based on public
domain audio books," Proc. IEEE ICASSP 2015, pp. 5206–5210,
[doi:10.1109/ICASSP.2015.7178964](https://doi.org/10.1109/ICASSP.2015.7178964).

## License

LibriSpeech is licensed under the
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
All audio files in this repository are shared under the same license.

## Changes

The original audio was modified: resampled from 16 kHz to 8 kHz, trimmed at a pause, faded,
peak-normalized and padded with silence to 9 s (clean); multiplied by the chaotic gain
c0 = 0.3871, c(i+1) = 2c(i)^2 - 1, g(i) = 1 - k + k c(i), with k = 0.65 (male) and
k = 0.70 (female) (degraded); and processed with the SC-SEG algorithm (refined).
The creators of LibriSpeech and the LibriVox readers do not endorse this work.
