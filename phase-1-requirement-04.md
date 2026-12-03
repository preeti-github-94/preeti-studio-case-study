# Phase 1 · Requirement 04
## Transfer natural hand gestures to PreetiVA

After publishing two talking-head videos, I wanted PreetiVA to point and use open-palm gestures while preserving her likeness, outfit and full-body framing.

![Four frames showing the SadTalker baseline, duplicate arms, a clearer pointing gesture and a foreground obstruction](preetiva-wan-gesture-trials.jpg)

| Frame | Result |
|---|---|
| Left | SadTalker baseline preserved the clearer face and full-body composition. |
| Second | Wan 2.2 full performance transfer animated new arms over the original pocketed arms. |
| Third | A tighter trial produced readable pointing, with altered facial detail and an unwanted foreground edge. |
| Right | A 576 × 1024 trial using the full portrait, scaled upper-body pose and expression guidance of 3 produced a foreground obstruction and identity drift. |

I conditioned the trials on an approved portrait and pose tracks from a reference performance. On the higher-resolution NVIDIA A100 run, stronger expression guidance required a second prediction per step. The run took roughly 20 minutes for 20 sampling steps. More visible mouth opening came with softer facial detail and an obstructed torso.

I went back to the SadTalker full-body render for speech and likeness and tried compositing a gesture layer over it. The body shapes did not align at the shoulders and waist, and some forearm pixels were missing from the source. The combined output failed visual review.

### Open question

What would best preserve continuous shoulders, wrists and hands as the arms enter and leave frame? I’m interested in pose retargeting onto a rigged avatar, temporally consistent upper-body masks, and motion transfer constrained to the arms and hands.

[Requirement 03 · First two PreetiVA releases](phase-1-requirement-03.md) · [Case study index](README.md)
