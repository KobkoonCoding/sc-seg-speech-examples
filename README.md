# Speech restoration examples

Listening page: https://kobkooncoding.github.io/sc-seg-speech-examples/

Audio examples for the paper "A Variational Inequality Approach to Speech Restoration". All files are 8 kHz.

| File | Content | License |
|---|---|---|
| `r_clean.wav` | clean utterance 174-168635-0000 (16-bit) | CC BY 4.0 |
| `r_<room>_reverberant.wav` | convolved with the measured RIR of the room (office, lecture, aula) and recorded cafeteria noise at 20 dB | CC BY-SA 3.0 |
| `r_<room>_restored.wav` | Wiener-type deconvolution computed by SC-SEG | CC BY-SA 3.0 |
| `m_clean.wav`, `w_clean.wav` | clean recordings 251-136532-0000 and 2412-153954-0004, 9 s | CC BY 4.0 |
| `m_chaos.wav`, `w_chaos.wav` | degraded by the chaotic gain of the paper, 32-bit float | CC BY 4.0 |
| `m_refined.wav`, `w_refined.wav` | refined by SC-SEG, 32-bit float | CC BY 4.0 |

The reverberant and restored files are scaled to a peak of 0.9.

## Sources

- Speech: LibriSpeech ASR corpus, dev-clean (https://www.openslr.org/12), V. Panayotov, G. Chen, D. Povey,
  S. Khudanpur, Proc. IEEE ICASSP 2015, pp. 5206-5210, doi:10.1109/ICASSP.2015.7178964. CC BY 4.0.
  LibriVox readers: Peter Eastman (174), Mark Nelson (251), calystra (2412).
- Room impulse responses: Aachen Impulse Response (AIR) database v1.4, RWTH Aachen University;
  M. Jeub, M. Schäfer, P. Vary, Proc. 16th Int. Conf. Digital Signal Processing, 2009,
  doi:10.1109/ICDSP.2009.5201259. The database page states an MIT license.
- Noise: DEMAND, PCAFETER channel 1 (https://zenodo.org/records/1227121); J. Thiemann, N. Ito, E. Vincent,
  Proc. Meet. Acoust. 19 (2013) 035081, doi:10.1121/1.4799597. CC BY-SA 3.0.

## Changes

Speech resampled from 16 kHz to 8 kHz and peak-normalized; the chaotic-gain recordings were also trimmed at a
pause, faded and padded with silence to 9 s. RIRs and noise resampled to 8 kHz. Degraded signals generated
and processed as described in the paper. The creators of LibriSpeech, AIR and DEMAND and the LibriVox readers
do not endorse this work.
