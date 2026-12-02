# Phase 1 · Requirement 03
## Define acceptance criteria for a realistic AI presenter

A render can produce a playable MP4 and still fail review. I wanted a way to tell whether PreetiVA was ready to publish that would also let me compare renderers on the same material.

![Presenter quality review compares a proof clip with an approved portrait and recorded speech, then records timestamped defects.](presenter-quality-workflow.png)

### Review protocol

Use the same approved portrait and recording when comparing renderers. Start with a short proof that includes speech, a pause, and representative pronunciation. If it passes, review a 30–60 second sample before approval.

| Check | Evidence to capture |
|---|---|
| Identity and framing | Compare the face, outfit and crop with the approved reference. Flag visible identity drift or unstable framing. |
| Lip sync and audio clarity | Compare mouth movement with the recorded speech. Flag timing mismatches, unnatural pauses and unclear audio. |
| Motion and visual artefacts | Review head movement and flag eye or teeth distortions and visible flicker. |

Record a pass or fail for each check and a timestamp for each visible defect. The proposed acceptance rule requires approval of every category on both samples. A successful render establishes that the pipeline returned a file. Playback and presenter quality are evaluated separately.

### Why the criteria matter

In a later experiment, Wan 2.2 produced more convincing pointing and open-palm gestures in reviewed samples, but facial detail and likeness degraded. A separate facial baseline preserved a clearer full-body presentation, while the gesture composite still had visible cutoffs and gaps. The rubric makes that trade-off explicit without treating the experiment as a finished release.

This entry documents the review criteria and observations from experiments. It does not claim an automated quality gate or an approved combined render.

[Requirement 02 · Pull-request verification](phase-1-requirement-02.md) · [Back to the case study](README.md)
