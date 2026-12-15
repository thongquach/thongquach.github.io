<!-- Single source for the CV PDF (scripts/build_cv.py) and the portfolio page (docs/index.md includes the marked sections). -->

<!-- --8<-- [start:about] -->
## About me

- Software Engineer with 7 years of experience across mobile, web, design systems, and UI/UX.
- A versatile teammate with clear communication, documentation and low-bug deliveries.
- Design system maintainer at Employment Hero — Atomic Design, accessibility and UI/UX review.
- Uses Claude Code daily for implementation, testing, CI/CD, debugging, docs, PRs and deployment.
<!-- --8<-- [end:about] -->

<!-- --8<-- [start:skills] -->
## Skills summary

- ReactJS, React Native, TypeScript, NodeJS, Zustand, Redux (saga, observable), TanStack Query.
- styled-components, Tailwind, Jest, i18n, Atomic Design, Datadog.
<!-- --8<-- [end:skills] -->

<!-- --8<-- [start:education] -->
## Education

<p class="role"><strong>Bachelor of Computer Science</strong><span class="date">2016 - 2020</span></p>

- *Vietnamese-German University - Frankfurt University of Applied Sciences*
- GPA: **8.7 (Excellent)** - Rank 2nd

## Achievements

- English: **IELTS band 7.5.**
- 100% tuition fee Scholarship at Vietnamese-German University for 3 years.
- DAAD Scholarship for study-stay in Germany for 1 semester.
<!-- --8<-- [end:education] -->

<!-- --8<-- [start:experience] -->
## Work experience

<p class="role"><strong>Momos</strong> - Software Engineer<span class="date">8/2024 - Present</span></p>

- American startup - all-in-one engagement platform for restaurants.
- Web & Platform:
    - Implemented the first feature in the new FEv2 codebase, embedded into the host FEv1 via iFrame, and cut its P95 load time **60%** (10s → 4s) and payload **6.6MB → 1.5MB** with a CDN, pre-compressed assets and immutable cache headers.
    - Led i18n migration from POC to GA as **FE Lead** — **12 languages, 30 modules** across FE and backend notifications, with hooks, glossary, key generation and Claude skills. Zero regressions.
    - Owned FE CI/CD: moved checks to self-hosted runners, wired the FEv2 unit test suite into CI, and cut test time **~50%** (E2E 15 → 8 min, unit 11–17 → ~5 min).
    - Built the company-wide **type-safe feature flag system**, deprecating legacy hooks, unifying v1/v2 behavior, and driving post-GA flag cleanup.
    - Cut Form Permissions load time from **~1m → 10-25s** and memory use **6.4GB → 0.43GB**, eliminating crashes, by paginating, cutting sequential API calls, and optimizing FE calculations and BE queries (CTEs).
    - Improved P75 load time of Analytics by **13%** by eliminating **41-97%** of unnecessary API calls on key pages (verified on Datadog); optimized Assigning & Mentioning to serve **20k+ users**.
    - Built the FE for flagship launches: **Operator Report, User Roles (enterprise RBAC), Incident Analytics, and Cases-as-Feedback.**
    - Cut a scheduled SLA job from **~11 min** with recurring timeouts to **~3 min** with none (**3.5× US, 5× SG**).
    - Led the migration from Redux to Zustand, reducing boilerplate and improving TypeScript.
    - Added credential redaction to all outbound request logs.
- Automation (Workflows):
    - Owned the legacy → **Automation 3.0** migration: 42-behaviour audit, **~30 parity fixes**, retry-safe run starts (**0 duplicate or failed runs**), first merchant waves live on US prod.
    - Built a self-service migration tool for Support with dry run and **one-click undo**.
    - Extended workflows to Surveys, Reviews and Messages, with AI-tag triggers.
    - Cut false failure alerts and added auto-retry for stuck workflows.
- Mobile (React Native):
    - Implemented 2FA on mobile with backward compatibility and no bugs.
    - Introduced Developer Mode on mobile, enabling instant endpoint switch (previously 20-min build).
- *ReactJS, React Native, NodeJS, Zustand, iFrame, Ant Design, Chart.js*

<p class="role"><strong>Yojee</strong> - Frontend Developer (web &amp; mobile)<span class="date">1/2023 - 8/2024</span></p>

- Singaporean startup - transport management system for contracted road carrier networks.
- Mobile:
    - Sole mobile maintainer — owned the React Native app end to end, from features and library upgrades to releases, debugging on devices and simulators with Flipper and Reactotron.
    - Updated React Native from **0.67 → 0.73** along with XCode, Android SDK, and related libraries, improving startup time by **20%**.
    - Reduced CircleCI mobile deployment time by **40%** by removing redundant steps.
    - Simplified driver workflows using text recognition, autocomplete, and barcode scanning.
    - Introduced a semantic theming system, enabling global color changes from a single source.
    - Implemented smart task suggestions for drivers based on real-time location.
    - Identified and fixed security issues related to tokens being sent to Google Analytics/DataDog.
    - Built a TS-safe i18n utility that detects missing/invalid translation keys at compile time.
- Web:
    - Implemented a flexible date-time range picker where users can pick & type in different formats.
    - Added TypeScript validation to Nx monorepos to ensure type safety and prevent runtime errors.
- *ReactJS, React Native, redux-saga, react-sweet-state, RN Vision Camera, Flipper, Reactotron, CircleCI, Fastlane, MUI, Nx*

<p class="role"><strong>Employment Hero</strong> - Frontend developer (web &amp; mobile)<span class="date">4/2021 - 12/2022</span></p>

- Australian unicorn - top cloud-based HR, payroll, benefits platform for employers & employees.
- Design System (Component Library):
    - Developed and enhanced reusable components following Atomic Design principles; reviewed UI/UX and proposed improvements.
    - Implemented an sx style-extension prop, improving developer experience, reducing code duplication, and enforcing consistent component APIs.
    - Wrote custom ESLint rules to deprecate legacy components and props.
    - Managed breaking changes and version upgrades for the design system.
    - Configured visual pixel testing, Babel, and Rollup.
    - Conducted research and knowledge sharing on mobile scaling, debugging strategies, accessibility.
- Frontend (Web & Mobile):
    - Implemented a super-app feature flag, enabling partial rollout and instant reversal.
    - Drove TypeScript adoption — delivered the company’s first TS feature and migrated Flow/JavaScript/ReasonML code.
    - Added MixPanel/Google Analytics trackings; implemented mobile E2E tests using Detox.
- *ReactJS, React Native, Redux Toolkit, redux-saga, redux-observable, styled-components, Emotion, Jest, Detox, Docz, Docusaurus, ESLint.*

<p class="role"><strong>Netcompany</strong> - Developer<span class="date">2/2020 - 3/2021</span></p>

<p class="org">One of Northern Europe's most successful IT outsourcing companies.</p>

- TopDanmark - Danish agriculture insurance website: implemented Jutro-based UIs and APIs. (ReactJS, Gosu, Jutro, Guidewire)
- SDS-CRM2 - Danish Health Authority website: customized CRM UI, implemented plugins, workflows, business rules, and SQL procedures. (Microsoft Dynamics CRM, .NET, SQL, TypeScript)

<p class="role"><strong>COVID-19 CT Images Segmentation</strong> - bachelor thesis<span class="date">6/2020 - 10/2020</span></p>

- Built deep neural networks to segment CT images of COVID-19 patients. (Python, Keras, UNet, Convolutional Neural Networks)
<!-- --8<-- [end:experience] -->
