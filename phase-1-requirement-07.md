# Phase 1 · Requirement 07 · Reusable script-to-audio for PreetiVA

**Requirement:** Generate new English narration in PreetiVA’s approved synthetic voice and fit it to fixed scene durations.

## Implementation

I built a local Chatterbox Turbo CPU workflow that uses an 11.8-second excerpt from my original PreetiVA intro as its voice reference. It accepts plain text for standalone narration or JSON with text and a duration for each scene. I pinned the baseline settings, including seed 87 and temperature 0.72, so the same configuration can be reused. I review each take for pronunciation, emphasis and voice likeness.

For timed scenes, the workflow reserves 120 ms at the end of each slot. It uses FFmpeg’s pitch-preserving tempo filter to fit the generated audio and pads shorter reads with silence. Pace changes beyond 15% produce a warning. An export fails if the audio still exceeds its slot after processing.

## Result and verification

The output is a 48 kHz mono PCM WAV and a timing report showing each scene’s raw duration, speed factor, padding and sample boundaries. The documented two-scene verification totals exactly 480,000 samples, or 10 seconds. Automated checks cover timing, invalid input and output overwrite protection.

The production pipeline and voice recording remain private. The local workflow retains model watermarking and targets −16 LUFS and −1.5 dBTP.

[Back to the case study](README.md)
