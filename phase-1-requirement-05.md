# Phase 1 · Requirement 05
## Build a reusable full-body performance workflow for PreetiVA

The Wan 2.2 trials produced duplicate arms, changes to likeness and visible seams. For the approved Obsidian take, I rendered the speaking face and built the body gesture as separate layers, then assembled them locally.

| Stage | Implementation |
|---|---|
| Prepare inputs | Snapshot the approved full-length portrait, reference performance and voice. Use MediaPipe locally to extract body landmarks and 21 landmarks per detected hand. Prepare a hashed bundle containing the facial crop, 16 kHz mono speech and timing plan. |
| Render the face | EchoMimicV3-Flash used overlapping windows at 25 fps, eight inference steps and seed 43. The reusable kit includes a private Kaggle notebook configured for dual T4s. The render stage verifies that the returned output matches the input bundle. |
| Refine expression | Register mouth detail from a same-line SadTalker render and selected eyelid detail from a corrected Flash render. Apply a 0.72 gain to the calibrated head trajectory to restrain movement. |
| Rebuild the gesture | Repair the pocket and torso plate, then fit upper-arm, forearm and hand layers from four avatar poses. Drive their timing and orientation from the reference landmarks. Trace silhouettes at fast transitions and use mirrored hand detail in two short transitions in this take. |
| Compose and export | Use Python, NumPy and OpenCV for local composition and FFmpeg/FFprobe for media assembly and checks. Keep the original narration, preserve the character proportions and leave floor beneath both stilettos. |

### Result and verification

I approved **PreetiVA Obsidian Final**, a standing upper-body performance framed head to toe. The master is **1080 × 1920 at 25 fps, 178 frames, 7.12 seconds**. It preserves a recognisable face, restrained head movement, reference-driven gestures and both shoes in frame.

The private development kit includes the reusable renderer, pinned Flash notebook, fitted outfit profile, local tracking models, approved master, source layers and verification results. A fresh extraction verified the hashes of 299 archived files and replayed the approved MP4 byte for byte from saved inference. This verifies the local assembly with the recorded tool versions.

A separate transfer test used new wrist and finger tracks from a four-second gesture edit and reused compatible facial inference. Changing the portrait crop or voice triggered an input mismatch check for the old facial render. A shoe-cropped portrait was rejected. New outfits and occlusions still require visual review, and the transfer test did not run fresh dual-T4 inference.

The reusable implementation merged into the private development repository. This public write-up describes the workflow and verification without publishing the kit or source assets.

[Requirement 04 · Wan 2.2 trials](phase-1-requirement-04.md) · [Case study index](README.md)
