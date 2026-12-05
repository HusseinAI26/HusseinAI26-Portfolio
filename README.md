# HusseinAI26 | Builder Portfolio

**Independent builder focused on practical AI tools, desktop software, media workflows, Android investigation, and local-first automation.**

This portfolio brings together selected projects and research work from my GitHub account. It distinguishes original development, reference-based implementation, private research, and work that is still in progress. The descriptions are based on project documentation currently available in each repository.

- GitHub: [@HusseinAI26](https://github.com/HusseinAI26)
- X: [@HusseinRasool8](https://x.com/HusseinRasool8)

## At a glance

| Project | Focus | Status | Source visibility |
|---|---|---|---|
| [ClipHub](https://github.com/HusseinAI26/cliphub) | Desktop video editing for interviews, podcasts, and creator clips | Active development | Private |
| [Zophous Local](https://github.com/HusseinAI26/zophous-local) | Local-first creator workstation and automation foundation | Foundation implemented; larger plan remains | Private |
| [Insta360 Runtime Observation](https://github.com/HusseinAI26/insta360-runtime-obs) | Repeatable Android runtime observation and evidence capture | Research harness documented | Private by design |
| [Insta360 2.37.0 Recovery Research](https://github.com/HusseinAI26/Insta360-2.37.0-Recovery) | APK and media-format investigation | Static analysis and bounded desktop verification; device work remains open | Private |
| [AutoClip Desktop](https://github.com/HusseinAI26/autoclip-desktop) | Working copy / desktop adaptation of an existing open-source project | Public; upstream attribution applies | Public |
| [Insta360 Research Workspace](https://github.com/HusseinAI26/Insta360) | Additional Insta360-related workspace | Not described in detail because its README does not document scope | Private |

> **Access note:** Several source repositories are private. Their high-level summaries are included for portfolio context, but visitors cannot inspect their code unless access is separately granted. Private source code, APKs, credentials, personal data, and restricted research files are not included in this public portfolio.

---

## 1. ClipHub

**A desktop video-editing application for creator content.**

Repository: [HusseinAI26/cliphub](https://github.com/HusseinAI26/cliphub) · Private

### Goal

ClipHub is being developed as a professional desktop editor for turning long-form streamer interviews and podcast recordings into shorter clips. It is an editing application, not a social-media feed or publishing platform.

The project uses [OpenClip](https://openclip.app/) as a feature and workflow reference. The intention is to implement comparable workflows under the ClipHub name and its own interface, rather than reuse OpenClip branding, testimonials, or marketing material.

### Technical structure documented

- **Client:** React and TypeScript.
- **Server:** TypeScript.
- **Database:** Drizzle ORM and migration files.
- **Evidence and planning:** feature-level documentation, per-video notes, a master evidence index, and a data/build plan.
- **Build workflow:** Bun is documented for dependency installation and project builds.

### Product areas

The project documentation describes work around importing and organising source videos, finding useful moments and clip candidates, editing clips in a desktop workspace, captions and transcript editing, word-level navigation, vertical reframing, reusable caption styles, and preparing clips for different social platforms. A 1 December 2026 commit also records a Playwright end-to-end harness, a local Bangers suggestion generator, a minimap detector, measured Quiet/Frame caption treatments, and a Windows setup script. These are implementation records, not proof that the full end-to-end suite has passed on a user's Windows machine.

These are project goals and documented feature areas. They should not be interpreted as proof that every feature is complete or production-ready.

### Validation approach

ClipHub uses reference material and recorded evidence to compare its behaviour with selected reference workflows. The repository includes feature notes and video-specific evidence. Larger video files and some image assets are stored outside Git because of their size; a clone of the repository alone is therefore not a complete, ready-to-run copy.

### Current limitations

- The repository is private and not directly reviewable by public visitors.
- Some binary assets and reference videos are not committed to Git.
- The project is intended for personal use, not commercial use, according to its data plan.
- Third-party model and dataset licences, attribution, and voice/likeness consent requirements need to remain attached to the relevant components.

---

## 2. Zophous Local

**A local-first foundation for a creator workstation and automation environment.**

Repository: [HusseinAI26/zophous-local](https://github.com/HusseinAI26/zophous-local) · Private

### Goal

Zophous Local is organised around running creator-oriented tools and workflows locally, with a local backend, persistent data storage, media handling, background jobs, and a desktop-facing interface. Its status tracker records an 89-task plan estimated at approximately 349 hours across three batches.

### Implemented foundation recorded in the status tracker

1. **Environment setup and diagnostics:** setup and diagnostic scripts, checks for core development tools and local services, and hardware and local data-directory checks.
2. **Backend foundation:** Python backend using Starlette, a local health endpoint, structured request logging, and environment-based configuration.
3. **Database:** SQLite, SQLModel data models, Alembic migrations, workspace-scoped records, and startup migration/seed handling.
4. **Media file handling:** local media storage and browser-accessible serving, HTTP range responses for video seeking, path validation, traversal protection, ETag, and content-type handling.
5. **Background processing:** job queue and worker, CPU/GPU task lanes, recovery after worker interruption, cancellation and retry handling, and server-sent events for progress updates.
6. **Desktop development workflow:** local runner for the API, worker, and Vite client, with a browser-facing interface connected to the local backend.
7. **Shared composition format:** JSON schema generated from backend models, validation, and migration support for saved compositions.

### Testing and evidence

The status tracker records automated Python tests, Node tests, frontend builds, API checks, media-range tests, and job-recovery tests for completed foundation tasks. It also records limitations and items deliberately left for later tasks.

### Current status

The foundation is documented as implemented, but the overall project plan is larger than the completed foundation. Integrations that require personal API credentials, developer accounts, or external domains are kept separate from tasks that can be completed locally.

---

## 3. Insta360 Runtime Observation Harness

**A repeatable way to observe Android application behaviour in an emulator.**

Repository: [HusseinAI26/insta360-runtime-obs](https://github.com/HusseinAI26/insta360-runtime-obs) · Private by design

### Goal and workflow

This repository provides a controlled runtime-observation workflow for comparing an original Insta360 Android application with a rebuilt test APK. The latest inspected repository activity (29 November 2026) adds a macOS-portable observation workflow targeting a native ARM64 Android emulator on Apple Silicon, alongside the existing observation scripts.

A manually triggered GitHub Actions workflow starts an Android emulator on a runner with hardware acceleration. It installs and launches the two supplied APKs separately, then collects diagnostic evidence.

### Evidence collected

- Screenshots at defined points after launch.
- Android UI hierarchy files.
- Activity and window-state information.
- Selected logcat output.
- A run summary and execution log.
- Separate evidence folders for the original application and the rebuilt application.

The workflow is designed to upload its evidence even when an installation or launch step fails, so unsuccessful runs can still be investigated.

### Safety and scope

This repository is explicitly marked private in its own README and must remain private. Its documented scope is observation only. It does not contain a workflow for dumping, Frida instrumentation, unpacking, or decompiling the application. APKs are supplied to the workflow through download URLs rather than committed to Git.

---

## 4. Insta360 2.37.0 Recovery Research

**Static investigation of an Android APK and related camera-media formats.**

Repository: [HusseinAI26/Insta360-2.37.0-Recovery](https://github.com/HusseinAI26/Insta360-2.37.0-Recovery) · Private

### Goal

This is a research workspace for examining a supplied Insta360 Android APK, its packaged resources, selected native components, and related media-format behaviour. The work is separated into APK recovery and media recovery so that evidence from different sources is not mixed together.

### APK investigation documented

- Input APK fingerprinting and SHA-256 verification.
- A catalog of APK archive entries.
- Scoped extraction with recorded file hashes.
- Inspection of selected Android resources and native libraries.
- Static mapping of selected native call paths.
- Documentation of model and configuration assets.
- A 30 November 2026 update records a packaged-model inventory, comparison against the APK's internal model manifest, and identification of Hermes bytecode bundles. This remains static package analysis, not proof of runtime behaviour.
- A recovery manifest to support restoration and integrity checks.

### Media investigation documented

- INSV and INSP file structures.
- Metadata, timing, stream, and auxiliary-data observations.
- Static code references related to media parsing.
- Desktop probes and format experiments.
- Sample provenance and verification records.
- A separation between observed behaviour, reconstructed behaviour, and hypotheses.

### Evidence boundaries and remaining work

The project documentation explicitly distinguishes static findings and desktop experiments from original-device runtime verification. Some media samples and synthetic tests help investigate specific structures, but they do not prove complete compatibility with the original application.

Open work includes testing on the target Android device and camera, validating real capture and transfer workflows, and checking cases that require genuine device, camera, accessory, or service access.

### Privacy and intellectual-property boundary

The repository remains private. It contains research material and references to supplied application binaries and extracted artifacts. This public portfolio gives only a high-level description and does not redistribute those files.

---

## 5. AutoClip Desktop

**A public working copy / desktop adaptation of an existing open-source project.**

Repository: [HusseinAI26/autoclip-desktop](https://github.com/HusseinAI26/autoclip-desktop) · Public

Upstream project: [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)

The public repository's README identifies the upstream AutoClip project and links to its releases and documentation. For that reason, this portfolio does **not** claim that I created the original AutoClip product or its underlying code.

This repository is listed as a working copy / adaptation area. Any specific original contribution should be assessed from the commit history and the actual changes in the repository, not from the upstream README. The upstream project and its authors retain their attribution.

### Publicly verifiable engineering evidence

The following evidence is available without requesting access to a private repository:

- [AutoClip 1.7.0 QA commit](https://github.com/HusseinAI26/autoclip-desktop/commit/a8f48d17376f68b8fb75ff7cc1d2d998bde4d5e4): records a render-cache versioning fix, window-layout adjustments, encoder-test updates, CI changes, and a Python wheel build/install check.
- [AutoClip 1.7.0 implementation commit](https://github.com/HusseinAI26/autoclip-desktop/commit/dfa966a5c7110094eeed6892bcd3770d0a48da66): records face-camera detection changes, a shared commentary effect plan for preview/export, multilingual focus-word fallback, log translation work, and CI repair.
- [GitHub Actions run for the 1.7.0 QA commit](https://github.com/HusseinAI26/autoclip-desktop/actions/runs/46624294228): both jobs completed successfully. The backend job ran the red-line quality gate, built and installed the Python wheel, then ran six named pytest modules: facecam motion, commentary planning, English logs, commentary layout, stream layout, and caption timing. The frontend job passed dependency installation, lint, typecheck, tests, and production build. This workflow does **not** run the entire backend test directory.

**Attribution:** these commits include a Co-Authored-By trailer naming Claude Opus 5.5. They are evidence of work recorded in this repository, not a claim of sole human authorship. AutoClip remains an adaptation/working copy of the upstream project, and the upstream authors retain their credit. The CI result verifies that the recorded workflow passed; it does not prove that every product feature is complete or independently audited.

A fuller evidence index, including the scope and limits of each item, is in [EVIDENCE-REGISTER.md](./EVIDENCE-REGISTER.md). The underlying [facecam-motion tests](https://github.com/HusseinAI26/autoclip-desktop/blob/main/backend/tests/test_170_facecam_motion.py), [commentary-plan tests](https://github.com/HusseinAI26/autoclip-desktop/blob/main/backend/tests/test_170_commentary_plan.py), and [render-cache version test](https://github.com/HusseinAI26/autoclip-desktop/blob/main/backend/tests/test_170_render_reuse.py) are directly inspectable. Sanitised public-facing descriptions of the private projects, with explicit evidence boundaries, are in [PRIVATE-PROJECT-SUMMARIES.md](./PRIVATE-PROJECT-SUMMARIES.md).

---

## 6. Insta360 Research Workspace

Repository: [HusseinAI26/Insta360](https://github.com/HusseinAI26/Insta360) · Private

This private workspace contains structured research records for understanding selected Insta360 application resources and their relationship to documented application functions. Recent commits through 5 December 2026 record:

- Reconciliation of selected APK resource identities and source-inventory paths.
- Updates to the D06 resource-to-consumer investigation, including a closed identity/path classification subtask while the broader task remains open.
- Correction of the D10 acceptance denominator: 11 accepted critical paths are kept separate from a broader 23-row evidence ledger.
- An explicit runtime-readiness blocker: the required canonical input had not yet been restored into the active execution workspace, so the related runtime check had not been performed.

These are bounded research and evidence-management records. They do not establish complete application reconstruction, full runtime compatibility, or a finished recovery. The repository, binaries, detailed paths, hashes, and raw research artefacts remain private.

---

## Engineering and development approach

Across these projects, the recurring approach is:

- Break large goals into documented tasks and phases.
- Keep implementation notes and evidence close to the code.
- Use automated tests and repeatable checks where practical.
- Record limitations instead of presenting assumptions as verified results.
- Separate original observations from reconstructed behaviour and hypotheses.
- Keep private binaries, credentials, and sensitive research material out of public repositories.
- Track third-party licences, attribution, and consent requirements.

AI coding tools are part of the development workflow, but generated output is not treated as verified simply because an AI tool produced it. Test results, source inspection, and recorded evidence are used to assess whether a task is actually complete.

## Transparency

This page is a project overview, not a claim that every listed project is finished or publicly reproducible. Some work is ongoing, some repositories are private, and some projects depend on external hardware or assets. The status and limitations above are included so reviewers can distinguish implemented foundations from planned or unverified work.

---

*Evidence refresh: 5 December 2026. This is the prepared submission candidate; it has not yet replaced the main-branch README.*
