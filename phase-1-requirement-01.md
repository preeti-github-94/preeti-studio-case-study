# Phase 1 · Requirement 01
## One render pipeline for two entry points

Preeti Studio began with a Python CLI and a local Flask interface. Before adding features, I scoped a modular refactor on a feature branch and used Codex for implementation. The existing entry points had to keep working, with consistent processing and failure rules.

![Two inputs converge on the shared Python job service, which stages files, prepares audio, calls SadTalker and checks the MP4. SQLite, a JSON manifest and logs preserve job information.](render-workflow.png)

### What we built

Both entry points call one Python job service. It stages the supplied inputs and normalises the recording with FFmpeg. A SadTalker adapter owns the rendering step. Job status persists in SQLite. Each job has a separate output directory with a JSON manifest and logs, giving me a place to look when a job fails or when I reopen the studio.

### How we verified it

| Question | Documented local result |
|---|---|
| Does a web submission reach the shared pipeline? | The local test exercises the web submission through the shared job service using a simulated renderer. |
| Can I still inspect a job after restarting? | Persisted job status remains available to a new service instance. |
| What happens when the renderer leaves no MP4? | The job is recorded as failed. |

![Three verification questions cover shared orchestration, persistence after restart and missing output.](verification-workflow.png)

### What we achieved

The CLI and Flask app share one place to define processing and failure behaviour. I can verify those rules locally with a simulated renderer. This milestone checks output existence and job handling. Playability, lip sync and presenter quality require separate media checks and visual review.

[Back to the series](README.md)
