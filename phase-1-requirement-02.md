# Phase 1 · Requirement 02
## Verify the render workflow on every pull request

I wanted to catch render orchestration regressions without starting a GPU. In particular, a renderer can finish without leaving an MP4. The application must record that job as failed.

![Pull request checks exercise the shared job service with a simulated renderer, verify missing-output failure, and check SQLite job persistence.](ci-render-workflow.png)

### CI setup

I configured GitHub Actions to run on pull requests with an Ubuntu matrix for Python 3.10 and 3.14. Each job installs the application test dependencies, compiles Python with `compileall`, runs the `unittest` suite, and checks the frontend scripts with Node.js 24 and `node --check`. Fail-fast is disabled so both Python versions report their results. A newer run for the same pull request cancels the older run.

### What the tests exercise

| Scenario | Expected result |
|---|---|
| Submit a job through Flask | The request reaches the same Python job service that the CLI uses. |
| Substitute a test renderer that leaves no MP4 | The service records the job as failed. |
| Open the same SQLite database from a fresh service instance | The persisted job status is still available. |

The renderer adapter gives me a boundary where I can simulate inference outcomes while exercising application logic. The missing-output check asserts the recorded job status, so a renderer returning control by itself cannot pass the test.

### What this establishes

These checks cover application behaviour and syntax on the configured runtimes. A real render is needed to assess video playback, lip sync, and presenter quality.

[Requirement 01 · Shared render pipeline](phase-1-requirement-01.md) · [Back to the case study](README.md)
