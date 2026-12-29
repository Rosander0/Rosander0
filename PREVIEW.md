# Profile README Redesign — Preview

> **Preview only.** `README.md` has not been edited yet.

## Suggested style and why

Keep the **CovScout-style coverage report** framing, using CovScout's plain Markdown metadata header, understated diagnostic voice, and radar-scan SVG palette without fake scores or wide tables.
It fits your actual repositories — both `CovScout` and `oss-onboarding-desk` emphasize deterministic, source-cited reporting over inflated grades, and `TheAlgorithms/Java` even appears as a fixture in CovScout itself.
Dropping CovScout's numeric score columns and 7-column report table keeps the metaphor honest and prevents horizontal scrolling on a 400px phone.

---

## Full README mockup

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="CovScout scan of Rosander0 resolving to Vraj Prajapati: B.Tech Computer Engineering, DJSCE Mumbai, class of 2029. AI, computer vision, developer tooling, systems." src="assets/header-light.svg" width="600">
</picture>

# covscout report: Vraj Prajapati

- Target: `github.com/Rosander0`
- Degree: B.Tech Computer Engineering, DJSCE Mumbai, class of 2029
- Focus: AI, computer vision, developer tooling, systems

## Covered

- **[TheAlgorithms/Java](https://github.com/TheAlgorithms/Java/pulls?q=is%3Apr+is%3Amerged+author%3ARosander0)** — 10 merged pull requests implementing machine learning, sorting, string, and number-sequence algorithms with Javadoc and JUnit tests.

  <details>
  <summary>Verified merged PRs (10)</summary>

  - [#7532](https://github.com/TheAlgorithms/Java/pull/7532) — `Add MultinomialNaiveBayesClassifier Implementation`
  - [#7520](https://github.com/TheAlgorithms/Java/pull/7520) — `Add LinearRegression Implementation`
  - [#7481](https://github.com/TheAlgorithms/Java/pull/7481) — `Add LibrarySort Implementation`
  - [#7479](https://github.com/TheAlgorithms/Java/pull/7479) — `Add JacobsthalNumber Implementation`
  - [#7478](https://github.com/TheAlgorithms/Java/pull/7478) — `Add PerrinNumber Implementation`
  - [#7477](https://github.com/TheAlgorithms/Java/pull/7477) — `Add PadovanSequence Implementation`
  - [#7475](https://github.com/TheAlgorithms/Java/pull/7475) — `Add SociableNumber Implementation`
  - [#7474](https://github.com/TheAlgorithms/Java/pull/7474) — `Add FriendlyNumber Implementation`
  - [#7473](https://github.com/TheAlgorithms/Java/pull/7473) — `Add TitleCase Implementation`
  - [#7464](https://github.com/TheAlgorithms/Java/pull/7464) — `Add LongestCommonSubstring Implementation`

  </details>

- **[CovScout](https://github.com/Rosander0/CovScout)** *(solo · TypeScript / Node.js)* — Deterministic CLI that runs JaCoCo coverage and Git churn analysis on Java repos (Maven/Gradle) to rank test gaps via `(1 - lineCoverage) * ln(1 + commits)`. Outputs `REPORT.md`, compiling `@Disabled` JUnit 5 test stubs, and an installable Agent Skill (`skills/covscout/SKILL.md`).

## Other projects

- **[oss-onboarding-desk](https://github.com/Rosander0/oss-onboarding-desk)** *(solo · JavaScript · Open Agentic Web)*  
  Static pre-PR repository intelligence site (zero npm dependencies) extracting eight deterministic, source-cited signals from public GitHub repos for developers and peer AI agents.  
  Live at [oss-onboarding-desk.vercel.app](https://oss-onboarding-desk.vercel.app/); accompanied by open upstream PR [cognizant-ai-labs/agentic-web#368](https://github.com/cognizant-ai-labs/agentic-web/pull/368).

- **[UniSwap](https://github.com/Rosander0/UniSwap)** *(solo · Python / Django)*  
  Campus-only peer-to-peer student marketplace with Google OAuth, server-enforced profile gating, mutual buyer/seller handoff confirmation, and participant-scoped privacy.  
  Deployed on [Render](https://uniswap-iog8.onrender.com/) with Supabase Postgres/Storage and a no-login interactive deal sandbox on the home screen.

- **[SANKET (`AI_EXAM`)](https://github.com/Rosander0/AI_EXAM)** *(team project — DEXIT Global Hackathon · Python / MediaPipe / YOLO)*  
  Real-time exam invigilation engine using per-seat baseline self-calibration, suspicion score decay, and MediaPipe hand-grip recognition to detect prohibited handheld devices and posture anomalies.  
  Role: core detection pipeline, repository restructure, and documentation *(teammate `debugvivaanbhimani` fixed server session conflict handling — confirm role)*.

- **[DRISHTI (`AI-Powered_Exam_Procturing`)](https://github.com/Rosander0/AI-Powered_Exam_Procturing)** *(solo · Python / YOLO11-pose)*  
  Standalone computer vision prototype combining YOLO11 pose estimation with a custom seat-anchor ID stabilizer (`id_stabilizer.py`) and rule-based suspicion scoring over video feeds.  
  Earlier single-script predecessor to SANKET built to eliminate student tracking ID drift across frames.

- **[Personal File Toolkit (`toolkit`)](https://github.com/Rosander0/toolkit)** *(solo · TypeScript / WebAssembly / FastAPI)*  
  Privacy-first personal file utility running batch image conversion (with a custom 32-bit BMP encoder) and visual PDF page manipulation 100% client-side via WebAssembly and Web Workers.  
  Pairs the static frontend with a containerized Gotenberg office-document converter behind a hardened FastAPI gateway.

- **[ClearScope](https://github.com/Rosander0/clearscope-2)** *(fork of [Rohit-Pandey10/clearscope](https://github.com/Rohit-Pandey10/clearscope) · team project · JavaScript / React)*  
  Analyses raw client briefs into confirmed requirements, vague wording, and missing details with verbatim citations instead of silent assumptions.  
  Role: built multi-turn client-reply re-scan with provenance citations and clarity diff, mobile/tablet responsive layouts, HUD polish, and documentation.

- **[BrandLoom](https://github.com/Rosander0/BrandLoom)** *(fork of [Rohit-Pandey10/BrandLoom](https://github.com/Rohit-Pandey10/BrandLoom) · team project · JavaScript / React)*  
  Adaptive Socratic brand discovery studio turning founder inputs into design tokens and brand monographs via Groq and Google Gemini.  
  Role: co-author on the repository MIT license; visible upstream PRs (`#4`, `#5`) cover licensing and README documentation *(confirm actual role or whether to omit)*.

- **[Heirloom (`WalterSafed_maharashtra_round`)](https://github.com/Rosander0/WalterSafed_maharashtra_round)** *(team project — BitNBuild Hackathon · TypeScript / React / IPFS)*  
  Threshold-based digital inheritance and dead-man's-switch recovery protocol built for the BitNBuild Maharashtra round.  
  Role: team repository host and documentation *(git log shows 1 README commit by `Rosander0` and 3 protocol/client commits by `Rohit-Pandey10` — confirm actual role or whether to omit)*.

- **[Pearson-Regression](https://github.com/Rosander0/Pearson-Regression)** *(solo · JavaScript / React)*  
  Interactive statistical web app computing means, standard deviations, Pearson correlation, and regression trend lines from scratch in pure JavaScript.  
  Supports manual coordinate entry and client-side CSV uploads with live scatter plot visualization.

## Uncovered (next up)

> Stubs are scaffolding: each is `@Disabled` until the maintainer fills in the goals below.

- `TODO(Rosander0): [Goal 1 — waiting on your input]`
- `TODO(Rosander0): [Goal 2 — waiting on your input]`
- `TODO(Rosander0): [Goal 3 — waiting on your input]`

## Contact

- Email: [vrajpdev01@gmail.com](mailto:vrajpdev01@gmail.com)

---

## Draft SVG preview (both themes)

The mockup above uses `<picture>` so GitHub renders whichever theme you have active. Both draft SVGs are shown below so you can inspect light and dark together:

**Light (`assets/header-light.svg`)**

<img alt="Light theme draft of CovScout scan header for Vraj Prajapati (Rosander0)" src="assets/header-light.svg" width="600">

**Dark (`assets/header-dark.svg`)**

<img alt="Dark theme draft of CovScout scan header for Vraj Prajapati (Rosander0)" src="assets/header-dark.svg" width="600">

---

## Main weakness of this style

The coverage-report metaphor adds a small mental hop for fast-skimming or non-technical recruiters: seeing `# covscout report` and `Covered` / `Uncovered` can momentarily look like a CLI tool's README rather than a personal profile, and listing nine projects under `Other projects` may dilute focus on your strongest work unless pruned.

---

## What I could not verify & questions for you

1. **Goals for `Uncovered (next up)`:** What 2–4 concrete goals should replace the `TODO(Rosander0)` placeholders?
2. **Actual roles in team projects (git commits don't always show off-branch / pair-programmed work):**
   - **SANKET (`AI_EXAM`):** Git history shows 5 commits by you (`initial commit`, `detection system`, `restructure`, `readme`) and 1 server-fix commit by `debugvivaanbhimani`. How should your role be stated, and do you want **DRISHTI (`AI-Powered_Exam_Procturing`)** listed separately alongside SANKET or merged/dropped?
   - **Heirloom (`WalterSafed_maharashtra_round`):** The repo is on your account, with 3 commits by `Rohit-Pandey10` and 1 (`add readme`) by you. What was your actual role on the team, and should it stay in the README?
   - **BrandLoom (`Rosander0/BrandLoom`, fork of `Rohit-Pandey10/BrandLoom`):** You are listed as a co-author in `LICENSE`, while your 2 upstream PRs (`#4`, `#5`) are license/README changes. Did you contribute elsewhere on the project, or should BrandLoom be omitted in favor of ClearScope (where you have 13 upstream feature/UX commits)?
   - **ClearScope (`Rosander0/clearscope-2`, fork of `Rohit-Pandey10/clearscope`):** Does the role summary above (*multi-turn client-reply re-scan with provenance citations & clarity diff, responsive layouts, HUD polish, docs*) accurately reflect your contribution?
3. **Unverified forks / excluded repos:**
   - **`inkloom`** (fork of `Inkloom-art/inkloom`): Your fork is 0 commits ahead and upstream commits are authored under the generic name `Inkloom`, so I could not verify whether you are a contributor to Inkloom or just forked it. Should it stay excluded?
   - **Excluded by default:** Pure/upstream forks with no merged PRs (`CPP-Algorithms`, `DSA-Bootcamp-Java`, `EduFusionAI-AI-Powered-Offline-Exam-Surveillance-System`, `agentic-web`), coursework/template repos (`HTML-CSS-JavaScript-Coursera`, `Restaurant_Website`, `Portfolio`), and all private repositories. Should any of these change?
   - **Project count:** Would you prefer to prune `Other projects` down to your top 4–5 strongest repos (e.g., `oss-onboarding-desk`, `UniSwap`, `SANKET`, `toolkit`, `ClearScope`) for tighter scanability?
4. **Contact links:** Your current `README.md` also links LinkedIn (`linkedin.com/in/vrajprajapati01`) and a portfolio (`rosander.runs-on.dev`). Should `Contact` stay strictly `vrajpdev01@gmail.com` as specified, or keep those links too?
5. **Header heading wording:** In the mockup, the Markdown H1 below the SVG is `# covscout report: Vraj Prajapati` to mirror `CovScout`'s `# covscout report` while keeping your name immediately scannable. Do you like that, or prefer plain `# Vraj Prajapati`?
