# Evidence Register

Prepared: 5 December 2026  
Candidate branch: `review/evidence-refresh-2026-12-05`  
Purpose: separate evidence that a public reviewer can inspect from internal project notes that remain behind private repository permissions.

## 1. Public evidence currently inspectable

### AutoClip Desktop

Repository: https://github.com/HusseinAI26/autoclip-desktop  
Upstream: https://github.com/zhouxiaoka/autoclip

This repository is an adaptation/working copy of an existing open-source project. It must not be described as an original product created from scratch by Hussein.

| Evidence | What it supports | What it does not prove |
|---|---|---|
| [Implementation commit, 1.7.0 work](https://github.com/HusseinAI26/autoclip-desktop/commit/dfa966a5c7110094eeed6892bcd3770d0a48da66) | Recorded changes to facecam detection, shared commentary effect planning, model-selected focus words with fallbacks, log translation, and CI repair | That every feature is production-ready, or that all code was authored without AI assistance |
| [Release/QA commit, 1.7.0](https://github.com/HusseinAI26/autoclip-desktop/commit/a8f48d17376f68b8fb75ff7cc1d2d998bde4d5e4) | Render-cache invalidation by app version, UI sizing/placement fixes, encoder test adjustment, wheel build/install check, and release metadata | That all possible machines, codecs, GPUs, and input videos have been tested |
| [GitHub Actions run 46624294228](https://github.com/HusseinAI26/autoclip-desktop/actions/runs/46624294228) | Both jobs completed successfully. The backend job ran the red-line quality gate, built and installed the Python wheel, and ran six named pytest modules. The frontend job completed install, lint, typecheck, tests, and production build. | The workflow does not run the entire backend test directory. It is not a complete independent security audit, usability study, or proof that all advertised product capabilities work in every environment |

**Direct test-source links:** [facecam-motion tests](https://github.com/HusseinAI26/autoclip-desktop/blob/main/backend/tests/test_170_facecam_motion.py), [commentary-plan tests](https://github.com/HusseinAI26/autoclip-desktop/blob/main/backend/tests/test_170_commentary_plan.py), and [render-cache version test](https://github.com/HusseinAI26/autoclip-desktop/blob/main/backend/tests/test_170_render_reuse.py). These files show the assertions being tested; they do not independently prove the tests passed outside the linked CI run.

**Workflow scope:** [the CI workflow file](https://github.com/HusseinAI26/autoclip-desktop/blob/main/.github/workflows/ci.yml) shows that the backend job runs the red-line quality gate, wheel build/install, and six specified pytest modules. It does not run the complete backend test directory. The Actions run currently has no uploaded artifacts, so there is no downloadable test report attached to that run.

**Authorship and attribution:** the inspected commits include a `Co-Authored-By: Claude Opus 5.5` trailer. The portfolio therefore identifies AI assistance rather than implying sole human authorship. The upstream AutoClip project and its authors must remain credited.

## 2. Private project evidence: verified internally, not publicly reviewable

The following findings were checked against repository files or commit records during preparation. They are not public proof for an external reviewer while the repositories remain private.

| Project | Internal evidence checked | Public-review limitation |
|---|---|---|
| ClipHub | Project plan, feature evidence notes, and recent commit history. The 1 December commit records an E2E harness, UI changes, and a Windows setup script. | Repository and test evidence are private; a public evaluator cannot inspect the implementation or rerun tests. |
| Zophous Local | Status tracker records an 89-task plan and detailed acceptance notes for the local backend, database, media serving, job recovery, SSE, frontend sync, and tests. | Status tracker and implementation are private. A summary in this portfolio is not a substitute for a public test report. |
| Insta360 Runtime Observation | Recent commits record ARM64/macOS emulator observation workflows and scripts. | Repository is intentionally private. Do not publish APKs, extracted application files, device logs, or sensitive artifacts. |
| Insta360 2.37.0 Recovery | APK fingerprint, scoped extraction counts, static native call-path notes, model integrity checks, and media sample provenance were inspected. Documentation explicitly distinguishes static analysis from device runtime verification. | Research repository and binaries are private. No claim of full application reconstruction or original-device parity is supported. |
| Insta360 Research Workspace | Recent commits record asset metadata, a model byte-reader, and task-register corrections. | Repository is private and requires a sanitized, independently understandable public evidence summary before it can help an external reviewer. |

## 3. Safety, privacy, and provenance rules

- Do not make private repositories public solely to improve a portfolio score.
- Do not publish proprietary APKs, extracted binaries, credentials, personal data, raw device logs, or third-party assets without checking rights and sensitivity.
- Do not claim private test results are publicly reproducible.
- Keep planned, partially implemented, statically inferred, and runtime-verified work as separate categories.
- Keep upstream attribution and AI co-author information visible where applicable.
- A successful CI run proves only that the configured checks in that run passed.

## 4. Sanitised public summaries added

A separate [PRIVATE-PROJECT-SUMMARIES.md](./PRIVATE-PROJECT-SUMMARIES.md) file has been added to the review branch. It gives high-level descriptions of ClipHub, Zophous Local, Insta360 Runtime Observation, and Insta360 2.37.0 Recovery Research, while stating what remains private and what evidence would be needed for independent review. It does not include source code, APKs, raw logs, credentials, personal data, or private repository artefacts. These summaries improve context and transparency only; they do not turn private records into publicly reproducible evidence.

## 5. Current evidence gap

The portfolio still has a substantial public-verifiability gap: most of the technically detailed projects are private, while the one public software repository is an adaptation of upstream AutoClip. To improve the portfolio without exposing private material, the next safe step is to prepare small, sanitised public evidence packs for selected projects. Each pack should include only approved architecture summaries, test names and results, screenshots with sensitive data removed, and a clear statement of what was personally implemented versus AI-assisted or upstream-derived.

## 5. Independent review hand-off

An [external reviewer prompt](./EXTERNAL-REVIEW-PROMPT.md) has been added. It provides the public links, evidence boundaries, a 100-point rubric, and a required response format. It is a hand-off document only; no external AI or human review has been performed or represented as completed.

## 6. Review status

This is an evidence inventory, not an external AI endorsement and not a 100/100 certification. A genuine external reviewer must be given the public portfolio URL and this evidence register, and their written feedback must be recorded separately. The current candidate README has not replaced the existing main-branch README.
