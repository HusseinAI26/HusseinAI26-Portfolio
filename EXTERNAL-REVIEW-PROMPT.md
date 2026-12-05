# Independent Portfolio Review Prompt

Use this prompt with an independent AI reviewer or a human engineering reviewer.

---

You are an independent reviewer assessing a software/engineering portfolio for technical credibility, clarity, evidence quality, attribution, and professional presentation. Be sceptical and evidence-led. Do not reward confident wording when the linked evidence does not support it. Do not invent facts or assume that private repositories are accessible.

## Materials to review

- Portfolio README: https://github.com/HusseinAI26/HusseinAI26-Portfolio/blob/review/evidence-refresh-2026-12-05/README.md
- Evidence register: https://github.com/HusseinAI26/HusseinAI26-Portfolio/blob/review/evidence-refresh-2026-12-05/EVIDENCE-REGISTER.md
- Sanitised private-project summaries: https://github.com/HusseinAI26/HusseinAI26-Portfolio/blob/review/evidence-refresh-2026-12-05/PRIVATE-PROJECT-SUMMARIES.md
- Public AutoClip repository: https://github.com/HusseinAI26/autoclip-desktop
- Upstream project: https://github.com/zhouxiaoka/autoclip
- Implementation commit: https://github.com/HusseinAI26/autoclip-desktop/commit/dfa966a5c7110094eeed6892bcd3770d0a48da66
- QA commit: https://github.com/HusseinAI26/autoclip-desktop/commit/a8f48d17376f68b8fb75ff7cc1d2d998bde4d5e4
- CI run: https://github.com/HusseinAI26/autoclip-desktop/actions/runs/46624294228
- CI workflow definition: https://github.com/HusseinAI26/autoclip-desktop/blob/main/.github/workflows/ci.yml
- Facecam-motion tests: https://github.com/HusseinAI26/autoclip-desktop/blob/main/backend/tests/test_170_facecam_motion.py
- Commentary-plan tests: https://github.com/HusseinAI26/autoclip-desktop/blob/main/backend/tests/test_170_commentary_plan.py
- Render-cache test: https://github.com/HusseinAI26/autoclip-desktop/blob/main/backend/tests/test_170_render_reuse.py

## Important constraints

1. Treat private repositories as unverified by you. Their summaries are contextual claims, not public proof.
2. AutoClip Desktop is an adaptation/working copy of an upstream open-source project, not a new product created from scratch. Preserve upstream attribution.
3. The inspected implementation/QA commits include a Co-Authored-By trailer for Claude Opus 5.5. Do not assume sole human authorship.
4. The cited CI run passed, but the backend workflow runs a red-line quality gate, wheel build/install, and six specified pytest modules. It does not run the entire backend test directory.
5. Do not infer production readiness, security assurance, user adoption, or device compatibility from a successful CI run.
6. Do not request that private repositories, APKs, credentials, raw logs, or personal data be made public.

## Scoring rubric (100 points)

- Project selection and positioning: 15
- Technical substance and engineering depth: 20
- Public evidence quality and reproducibility: 25
- Attribution, provenance, and transparency: 15
- Demonstration and reviewer experience: 10
- Writing, navigation, and visual presentation: 10
- Professional readiness and next-step clarity: 5

## Required response format

1. **Score:** an integer from 0 to 100, with a short explanation. Do not award 100 unless every category is genuinely supported by evidence.
2. **Category scores:** show points earned and available in every rubric category.
3. **Verified strengths:** cite exact links and say what each link proves.
4. **Evidence gaps:** rank the five most important gaps by impact.
5. **Accuracy audit:** identify any portfolio wording that overstates or blurs what is actually proven.
6. **Specific revisions:** give concrete text or evidence changes, not generic advice.
7. **Must-fix before main-branch replacement:** list only issues that materially affect credibility, privacy, attribution, or correctness.
8. **Confidence:** high, medium, or low, and explain what you could not inspect.

Be candid. A lower defensible score is more useful than an inflated score. Distinguish factual defects from optional presentation preferences.
