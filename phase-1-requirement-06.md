# Phase 1 · Requirement 06
## Refine hand transitions and reproduce the approved take

Requirement 05 established reference-driven hand motion. On review, the head still bobbed independently of the torso, and the hands snapped between raised palm, pointing and open palm at 1.36 s and 2.80 s.

### Local corrections

- **Head:** I used a neck-anchored 2D pivot with smoothed, bounded roll, zero added translation and unit scale. Eye-line tracking provides the roll signal for new takes. Mouth and eyelid layers are registered separately.
- **Arms and palms:** I adjusted upper-arm thickness across the limb while preserving the shoulder and elbow anchors. I fitted palm and finger proportions against held-pose reference frames while retaining the wrist track.
- **Transitions:** I eased the hand contour across frames 29–39 and 63–76. Crossfading the photographic poses produced double finger creases, and optical-flow alignment stretched curled fingers. The approved correction uses one registered texture source per frame and includes the original filmed-hand outline in the cleanup mask.
- **Replay:** I chained arm fitting, palm fitting and transition cleanup from an immutable head-only baseline. Each stage consumes the newly rebuilt upstream output, so replay cannot accidentally apply corrections twice to the approved master.

### Verification

The approved result has 178 frames at 25 fps. The transition repair reused 153 frames from the preceding palm proof before encoding. All 178 frames passed pre-encoding spatial checks, and the decoded voice matched the approved source. A fresh ordered replay reproduced the final MP4 byte for byte with the recorded toolchain. The work used existing inference outputs and ran locally on CPU.

The two transition windows and pose assets are fitted to this take. New references require their own fitting and visual review, especially at wrist boundaries and when fingers occlude one another.

[Requirement 05](phase-1-requirement-05.md) · [Case study index](README.md)
