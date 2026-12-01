---
project_id: MIA-P-004
project_name: GateChecker v2
source_repository: Sami-rixx/gatechecker-v2
inspection_date: 2026-11-30
inspected_by: Arena
provenance_summary: "codebase, build artifacts, and 12-commit history VERIFIED FROM REPOSITORY; ecosystem links, ChatGPT/Mistral Vibe tooling, and itel RS4 (Android 13) Browser + Termux workflow FOUNDER-CONFIRMED; curriculum synthesis marked TECHNICAL INFERENCE"
teaching_readiness: candidate
status: approved
reviewed_by: ["Samuel Mungai Kariuki (FOUNDER)"]
approved_by: "Samuel Mungai Kariuki (FOUNDER)"
---

# GateChecker v2 — case study

## 1. Project purpose

- **DOCUMENTED BY FOUNDER:** This case study covers permanent curriculum project `MIA-PROJECT-004` (`MIA-P-004`), named `GateChecker v2`, hosted at `Sami-rixx/gatechecker-v2`.
- **VERIFIED FROM REPOSITORY:** `Sami-rixx/gatechecker-v2` implements "Blueprint Gatechecker v2," a browser-only React 18 and TypeScript rules engine that validates school timetable planning payloads (teachers, subjects, capabilities, and preferences) through three sequential filtration layers (`Schema` → `Integrity` → `Feasibility`) prior to timetable allocation (`README.md:1-25`, `src/engine/validator.ts:15-367`).
- **VERIFIED FROM REPOSITORY:** Users paste or edit a `"schema_version": "1.0.0"` JSON payload in an in-browser editor, run nine deterministic checks (`S001`, `S002`, `I011`, `I012`, `I013`, `F001`, `F002`, `F007`, `F008`), inspect layer-filtered findings alongside a weighted `run_confidence` gauge and gate verdict (`PASSED`, `PASSED_WITH_WARNINGS`, or `BLOCKED`), and export `gate_report_YYYYMMDD.json` (`src/App.tsx:26-61`, `src/engine/validator.ts:263-367`, `src/sections/GateReport.tsx:146-168`).
- **FOUNDER-CONFIRMED:** GateChecker v2 was built as a standalone client-side pre-processor for the downstream school-timetable allocator repository `Sami-rixx/mobius-timetable-instructions` (`MIA-PROJECT-003`).
- **VERIFIED FROM REPOSITORY:** On the repository-identity audit (`Sami-rixx/gatechecker-v2` vs. `Sami-rixx/mobius-ledger-v2-`), `git remote -v` points solely to `https://github.com/Sami-rixx/gatechecker-v2.git`, GitHub metadata records `fork: false`, `parent: null`, `source: null`, `created_at: "2026-07-08T16:15:15Z"`, and `homepage: "https://gatechecker-v2.vercel.app"`, commit `820e1aeb` initialized `# gatechecker-v2` one second after repository creation, and zero financial-ledger code or references exist anywhere in the repository.
- **FOUNDER-CONFIRMED:** `Sami-rixx/mobius-ledger-v2-` (`MIA-PROJECT-007`) is a separate repository, and the Express, SQLite, 566-backend/56-frontend test, and October 2026 Claude security-review verification prompts in the initial brief belonged to `mobius-ledger-v2-` rather than GateChecker v2.

## 2. Original problem

- **VERIFIED FROM REPOSITORY:** `README.md:3-7` frames the core problem: school timetable planning datasets contain structural errors, broken cross-references, and capacity/coverage shortfalls that must be caught deterministically *before* invoking a timetable allocation solver.
- **FOUNDER-CONFIRMED:** GateChecker v1 was an earlier, simpler script, and GateChecker v2 was developed to supersede it with an interactive pre-processing gate feeding validated payloads to `Sami-rixx/mobius-timetable-instructions` (`MIA-PROJECT-003`).
- **VERIFIED FROM REPOSITORY:** Inline comments in `src/engine/validator.ts:32-33` (`// S002: Valid priority tiers [1, 3] per the reconciled registry // (canonical payload uses 1/2/3, not 1-5)`) and `src/engine/validator.ts:55` (`// FIX: canonical payload uses teacher_id / subject_code, not .id`) show specific field-contract discrepancies (`.id` vs. `teacher_id`/`subject_code` and `1–5` vs. `1–3` priority ranges) that GateChecker v2 was written to reconcile.
- **VERIFIED FROM REPOSITORY:** `src/engine/sampleData.ts:3-97` models `"Dexter Junior Academy"` across Grades `G7`, `G8`, and `G9` with eight Kenyan Competency-Based Curriculum (CBC) Junior School subjects (`MATH`, `ENG`, `KIS` Kiswahili, `SCI` Integrated Science, `SOC` Social Studies, `CRE`, `AGR` Agriculture, and `PE` Physical Education) and eight teachers (`Mr. Otieno`, `Ms. Wanjiku`, `Mr. Kamau`, `Ms. Achieng`, `Mr. Kimani`, `Ms. Njeri`, `Mr. Mwangi`, `Ms. Cherono`).

## 3. Documented requirements

- **VERIFIED FROM REPOSITORY:** `README.md:27-65` and `src/types/gatechecker.ts:4-59` define the `CanonicalPayload` (`schema_version: "1.0.0"`) input structure comprising `school` (`name`, `filled_by`, `filled_at`), `policy` (`generalists_grade_scope`, `overload_policy`, `ambiguous_data_policy`, optional `specialist_scope_lock`), `subjects[]`, `teachers[]`, `capabilities[]`, and `preferences[]`.
- **VERIFIED FROM REPOSITORY:** `README.md:11-25` and `src/engine/validator.ts:15-253` implement nine validation rules across the three layers:
  1. `S001` (`Schema`): Every teacher's `max_periods_week` must exceed `0` (`< 0` emits `FATAL`; `=== 0` emits `HIGH`).
  2. `S002` (`Schema`): Every preference `priority` must fall within `[1, 3]` (outside `[1, 3]` emits `MEDIUM`).
  3. `I011` (`Integrity`): Every `teacher_id` and `subject_code` referenced in `capabilities` and `preferences` must exist in `teachers` and `subjects` (`FATAL`).
  4. `I012` (`Integrity`): Duplicate `capabilities` rows sharing the same `teacher_id`, `subject_code`, and sorted `grades_can_teach` emit `MEDIUM`.
  5. `I013` (`Integrity`): Every `preferences` row must have a matching `capabilities` row for the same `teacher_id` and `subject_code` covering all requested `grades` (`HIGH`).
  6. `F001` (`Feasibility`): Every `(subject_code, grade)` pair in `subjects[].grade_levels` must have at least one capable teacher (`FATAL`).
  7. `F002` (`Feasibility`): Total weekly demand (`sum(subjects[].periods_per_week)`) must not exceed total supply (`sum(max(0, teachers[].max_periods_week))`), emitting `FATAL` when `policy.overload_policy === "block"` and `HIGH` otherwise.
  8. `F007` (`Feasibility`): When `policy.specialist_scope_lock` is truthy, any teacher with `specialist: true` listed across multiple `subject_code` capabilities emits `HIGH`.
  9. `F008` (`Feasibility`): Any `capabilities`, `preferences`, or `teachers` row with `confidence < 0.7` emits `FATAL` when `policy.ambiguous_data_policy === "block_until_resolved"` and `MEDIUM` otherwise.
- **FOUNDER-CONFIRMED:** Omitted rule numbers (`S003`+, `I001`–`I010`, `F003`–`F006`) were intentional placeholder gaps reserved for future rule expansion.
- **VERIFIED FROM REPOSITORY:** `src/types/gatechecker.ts:71-99` and `src/engine/validator.ts:315-367` specify the output `GateReport` contract: any `FATAL` finding sets `status = "BLOCKED"` and `allocation_blocked = true`, non-fatal findings set `status = "PASSED_WITH_WARNINGS"`, and `run_confidence` equals `clamp(0, 1, 1 - sum(non_fatal_severity_weights) / records_inspected)` with weights `HIGH = 0.30`, `MEDIUM = 0.15`, and `LOW = 0.05`.
- **VERIFIED FROM REPOSITORY:** On unmerged branch `contract-audit/final` (`b74c779`), `02-gatechecker-contract-ledger.md` audits the exact delta between declared TypeScript/README expectations and runtime enforcement, including inert fields (`generalists_grade_scope`, `requires_lab`, `school.*`, `schema_version`), unchecked primary-key uniqueness, unchecked `grade_levels`/`periods_per_week` array-length alignment, and missing runtime type guards.

## 4. Verified smartphone development environment

- **FOUNDER-CONFIRMED:** GateChecker v2 was built and verified entirely on an **itel RS4** smartphone running **Android 13**.
- **FOUNDER-CONFIRMED:** The founder used a two-environment mobile workflow on the itel RS4: the phone's mobile web browser (**GitHub Mobile Web UI**) produced the `144765944+Sami-rixx@users.noreply.github.com` commits, while **Termux** (`samimungai001@gmail.com`) ran `npm install` and the Vite production build (`npm run build`), where forgetting `.gitignore` caused `node_modules/` to be committed.
- **VERIFIED FROM REPOSITORY:** Commit `28298f9d46129cd3c856ffe2655b67532c0bb875` (`2026-07-13T14:37:27+03:00`, author `Sami-rixx <samimungai001@gmail.com>`) tracks 10,263+ files inside `node_modules/`, where the *only* platform-specific native optional packages installed by `npm` are `node_modules/@esbuild/android-arm64` (`v0.25.12`, blob `d2ee285db45909d23f260ecdbf4f8c9c3420b197`) and `node_modules/@rollup/rollup-android-arm64` (`v4.62.2`, blob `a0535d23719dde601526dc4417eb55468f28ff0d`), with zero Linux, macOS, or Windows native binaries present.
- **VERIFIED FROM REPOSITORY:** ELF header inspection of the tracked binary `node_modules/@esbuild/android-arm64/bin/esbuild` confirms 64-bit ELF format (`\x7fELF`) dynamically linked against Android Bionic (`/system/bin/linker64`).
- **VERIFIED FROM REPOSITORY:** Commit `28298f9d46129cd3c856ffe2655b67532c0bb875` also preserves incremental TypeScript build caches (`node_modules/.tmp/tsconfig.app.tsbuildinfo` and `tsconfig.node.tsbuildinfo`, recording compiler `"version": "5.6.3"`), compiled Vite assets (`dist/index.html`, `dist/assets/index-KHrkwKB6.js`, `dist/assets/index-Dbu2kin_.css`), and `+0300` (East Africa Time) timestamps across all 12 repository commits.

## 5. Architecture

- **VERIFIED FROM REPOSITORY:** GateChecker v2 is a purely client-side Single-Page Application (SPA) built with React `^18.3.1`, TypeScript `~5.6.2`, Vite `^6.0.5`, Tailwind CSS `^3.4.17`, and `lucide-react` `^1.24.0` (`package.json:12-33`).
- **VERIFIED FROM REPOSITORY:** Although `README.md:69` lists `"OR-Tools CP-SAT (for the allocation phase, not gatechecking)"` under Tech Stack, no solver package, Python code, WebAssembly module, or backend service exists inside `Sami-rixx/gatechecker-v2`.
- **FOUNDER-CONFIRMED:** Architectural separation is intentional: `Sami-rixx/gatechecker-v2` handles client-side pre-processing, while downstream timetable allocation lives in `Sami-rixx/mobius-timetable-instructions` (`MIA-PROJECT-003`).
- **VERIFIED FROM REPOSITORY:** Application source totals 1,758 lines across 11 files in `src/` organized into four clean client-side responsibilities:
  - Domain contract & severity weights: `src/types/gatechecker.ts` (100 lines).
  - Deterministic rules engine & sample fixture: `src/engine/validator.ts` (368 lines, orchestrating `runSchemaRules`, `runIntegrityRules`, and `runFeasibilityRules` with 600 ms visual transition delays per gate) and `src/engine/sampleData.ts` (98 lines).
  - Root state & design tokens: `src/App.tsx` (207 lines), `src/main.tsx` (6 lines), and `src/index.css` (243 lines), holding all application state in React `useState` memory.
  - Interactive UI panels: `src/sections/JsonEditor.tsx` (189 lines), `src/sections/ValidationPipeline.tsx` (234 lines), `src/sections/FindingsPanel.tsx` (240 lines), and `src/sections/GateReport.tsx` (282 lines).
- **VERIFIED FROM REPOSITORY:** On the deployment-persistence audit, `Sami-rixx/gatechecker-v2` uses **neither persistent nor ephemeral SQLite**: it contains zero database packages, zero server routes, zero container/volume configs, and zero browser storage APIs (`localStorage`, `sessionStorage`, `indexedDB`, `fetch`, `XMLHttpRequest`), deploying strictly as static `dist/` assets on Vercel (`vercel.json:1-23`) with client-side JSON file export via `Blob` (`src/sections/GateReport.tsx:159-167`).
- **VERIFIED FROM REPOSITORY:** On the security-review audit, `Sami-rixx/gatechecker-v2` contains **zero** cookies (`HttpOnly` or otherwise), **zero** authentication or permission middleware, and **zero** maker-checker workflows.

## 6. Development sequence where recoverable

- **VERIFIED FROM REPOSITORY:** Although the inspection sandbox checked out `main` (`28298f9`) at shallow depth 1, querying `Sami-rixx/gatechecker-v2` commit objects and branches recovers the complete, **unsquashed** 12-commit history across three branches (`main` with 10 commits, `audit/gatechecker-contract` with 1 commit, and `contract-audit/final` with 1 commit; 0 pull requests, 0 tags):
  1. `820e1aeb56a9a5d7db2109c2aa6286cf45170f13` (`2026-07-08T19:15:16+03:00`, committer `GitHub`, GPG-verified): Initial repository creation commit adding a 2-line `README.md` (`# gatechecker-v2`).
  2. `5f2e63ca165d376925324afe05f0130f98e043a2` (`2026-07-08T19:35:28+03:00`, `144765944+Sami-rixx@users.noreply.github.com`): `"Initial commit: Blueprint Gatechecker v2"` — added `README.md` and 10 `src/` files (1,695 insertions) implementing the 3-layer validator and `"Dark blueprint workshop"` UI, without `package.json`, `index.html`, TypeScript/Vite configs, or `.gitignore`.
  3. `a051796d1202e183caaebd249a4c9a829b993fc2` (`2026-07-13T13:34:45+03:00`, `noreply` email): `"Add Vercel deployment configuration files (package.json, Vite, TypeScript, Tailwind, Vercel)"` — added 10 root build/deployment files (160 insertions), omitting `.gitignore`, `eslint.config.js`, `lucide-react`, and `@types/node`.
  4. `eaaf9e7326f7b4171f8b30b585f603fc8e5a8bfe` (`2026-07-13T13:44:46+03:00`, `noreply` email): `"Redesign: Apply Möbius Muse brand design system"` — updated `src/index.css` (`#0A2463` Deep Muse Blue, `#C9A96E` brushed brass, `Fraunces` / `Inter` / `JetBrains Mono` typography).
  5. `cf77ba42741766f96dc4049c4c3c54d25458082e` (`2026-07-13T13:45:47+03:00`, `noreply` email): `"Redesign: App layout with Möbius Muse brand, responsive design"` — updated `src/App.tsx` and connected `setActiveLayer` click-to-filter state.
  6. `7db8fc670ecb0e0e2f77aabe7a16c33aceff9190` (`2026-07-13T13:46:53+03:00`, `noreply` email): `"Redesign: JsonEditor with Möbius Muse styling, mobile responsive"` — updated `src/sections/JsonEditor.tsx`.
  7. `3e106d8e4eb7f6d494043d364afe6be94c0ea3b7` (`2026-07-13T13:48:13+03:00`, `noreply` email): `"Redesign: ValidationPipeline with Möbius loop motif, click-to-filter"` — updated `src/sections/ValidationPipeline.tsx`.
  8. `9ef657c738806c3a2f9713806214fb3934b6e6ad` (`2026-07-13T13:49:33+03:00`, `noreply` email): `"Redesign: FindingsPanel with narrative language, rule browser, mobile cards"` — updated `src/sections/FindingsPanel.tsx`.
  9. `be4aa7868c24342a8197ad6297bc72614caac88c` (`2026-07-13T13:51:00+03:00`, `noreply` email): `"Redesign: GateReport with ring confidence gauge, brass accents, narrative design"` — updated `src/sections/GateReport.tsx` and introduced a missing-parenthesis syntax error on line 161.
  10. `28298f9d46129cd3c856ffe2655b67532c0bb875` (`2026-07-13T14:37:27+03:00`, `samimungai001@gmail.com`, HEAD of `main`): `"add missing lucide-react and @types/node dependencies, fix build config"` — fixed `package.json`, `vite.config.ts`, and `src/sections/GateReport.tsx:161`, compiled `dist/`, and committed `package-lock.json`, `dist/`, and `node_modules/`.
  11. `ea622827f3eb58b65a7352bd0b178eb8b5632d12` (`2026-08-12T05:13:14+03:00`, `samimungai001@gmail.com`, branch `audit/gatechecker-contract`): `"audit: add gatechecker contract ledger"` — added `02-gatechecker-contract-ledger.md` (127 lines).
  12. `b74c779779f34aff25030626e454001727f4b5c3` (`2026-08-28T09:01:33+03:00`, `samimungai001@gmail.com`, branch `contract-audit/final`): `"docs: enhance GateChecker contract ledger with Mobius compatibility analysis"` — expanded `02-gatechecker-contract-ledger.md` (+97/-2 lines) with `Co-Authored-By: Mistral Vibe <vibe@mistral.ai>`.
- **VERIFIED FROM REPOSITORY:** Git blob hashes for `src/engine/validator.ts` (`430ffcfa...`), `src/types/gatechecker.ts` (`54cdcfd1...`), `src/engine/sampleData.ts` (`c3d1aeb1...`), and `README.md` (`bd1708a3...`) are identical between commit `5f2e63c` (`2026-07-08`) and `main` HEAD `28298f9` (`2026-07-13`), proving that all post-initial commits on `main` modified only build configuration and UI presentation.
- **FOUNDER-CONFIRMED:** The chronological split between `users.noreply.github.com` and `samimungai001@gmail.com` reflects the founder first creating and editing files through the GitHub Mobile Web UI on the itel RS4 browser (`820e1aeb`–`be4aa78`), then pulling the repo into Termux to install dependencies and fix the Vite build (`28298f9`, feature-freezing `main`), and returning in August 2026 in Termux with Mistral Vibe for exploratory contract auditing (`ea62282`, `b74c779`).

## 7. AI collaboration evidence

- **FOUNDER-CONFIRMED:** **ChatGPT** generated the bulk of the initial validator/UI codebase (`5f2e63c`) and the Vercel/Vite configuration files (`a051796`), which the founder copied into the repository, while the July 13 `noreply` commits were manual edits performed in the GitHub Mobile Web UI on the phone's browser.
- **VERIFIED FROM REPOSITORY:** Across all 12 commits, the sole explicit AI attribution trailer in Git metadata is on branch `contract-audit/final` commit `b74c779779f34aff25030626e454001727f4b5c3` (`2026-08-28T06:01:33Z`), whose commit message ends with `"Generated by Mistral Vibe."` and `"Co-Authored-By: Mistral Vibe <vibe@mistral.ai>"`.
- **FOUNDER-CONFIRMED:** **Mistral Vibe** was used in August 2026 for the exploratory contract-audit branch workflow (`audit/gatechecker-contract` / `contract-audit/final`), whereas the October 2026 Claude security review referenced in the initial prompt belonged to `mobius-ledger-v2-` (`MIA-PROJECT-007`), not GateChecker v2.
- **VERIFIED FROM REPOSITORY:** `02-gatechecker-contract-ledger.md` on `audit/gatechecker-contract` (`ea62282`) and `contract-audit/final` (`b74c779`) uses structured epistemic labels (`OBSERVED FACT`, `INFERENCE`, `UNKNOWN`, `CONTRADICTION`), explicit file-and-line citations, and a `"Recommended next-agent priority list"` section designed for multi-agent handoffs.
- **TECHNICAL INFERENCE:** GateChecker v2 illustrates an important provenance lesson for MIA case studies: AI code copied via a mobile browser into GitHub's Web UI (`5f2e63c`, `a051796`) leaves zero `Co-Authored-By` markers in Git history and bypasses local compiler checks until pulled into Termux (`28298f9`), whereas CLI-integrated agents like Mistral Vibe (`b74c779`) leave explicit commit trailers.

## 8. Founder decisions

- **FOUNDER-CONFIRMED:** Building GateChecker v2 as a zero-backend client-side SPA separated fast, interactive payload pre-validation from the heavier timetable solver workflow in `Sami-rixx/mobius-timetable-instructions` (`MIA-PROJECT-003`).
- **VERIFIED FROM REPOSITORY:** Executing all three layers (`Schema` → `Integrity` → `Feasibility`) sequentially without early exit on `FATAL` (`src/engine/validator.ts:275-313`) ensures school timetable planners receive a complete list of schema, integrity, and feasibility defects from a single validation pass.
- **VERIFIED FROM REPOSITORY:** Separating `FATAL` blocking status (`status = "BLOCKED"`, `allocation_blocked = true`) from the `run_confidence` deduction calculation (`src/engine/validator.ts:329-348`) prevented fatal structural errors from double-counting against data-quality warning weights.
- **VERIFIED FROM REPOSITORY:** Redesigning all five UI views under the Möbius Muse brand system on July 13, 2026 (`eaaf9e7`–`be4aa78`) prioritized plain-language findings (`FindingsPanel.tsx:12-40`), interactive layer filtering (`ValidationPipeline.tsx:148-205`), 44×44 px smartphone touch targets (`src/index.css:225-228`), and `prefers-reduced-motion` support (`src/index.css:76-84`).
- **FOUNDER-CONFIRMED:** Reserving non-contiguous rule IDs (`S003`+, `I001`–`I010`, `F003`–`F006`) left room for future validation rules, while keeping `audit/gatechecker-contract` and `contract-audit/final` unmerged reflected a deliberate choice to leave `main` feature-frozen after the exploratory August compatibility audit.

## 9. Technical challenges

- **VERIFIED FROM REPOSITORY:** Commit `5f2e63c` (`2026-07-08`) contained `README.md` and `src/` without `package.json`, `index.html`, `tsconfig*.json`, `vite.config.ts`, or `vercel.json`, leaving the repository unbuildable until July 13, 2026 (`a051796`).
- **VERIFIED FROM REPOSITORY:** Three distinct build errors prevented `npm run build` (`tsc -b && vite build`) from compiling after the July 13 GitHub Mobile Web UI commits (`a051796`–`be4aa78`):
  1. Missing runtime dependency: `package.json` (`a051796`) omitted `lucide-react` despite icon imports across `JsonEditor.tsx`, `FindingsPanel.tsx`, and `GateReport.tsx`.
  2. ESM / TypeScript Node configuration mismatch: `vite.config.ts` (`a051796`) imported `'path'` and called `path.resolve(__dirname, './src')` inside an `"type": "module"` package without `@types/node` installed or CommonJS `__dirname` defined.
  3. Uncompiled syntax typo: `src/sections/GateReport.tsx:161` (`be4aa78`) omitted a closing parenthesis in `new Blob([JSON.stringify(exportData, null, 2)], { type: 'application/json' };`.
- **VERIFIED FROM REPOSITORY:** Running `git add` / `git commit` in Termux without a `.gitignore` file in commit `28298f9` accidentally committed 10,263+ `node_modules/` files (including Android ARM64 native binaries) and `dist/` (+1,880,467 lines) to `main`.
- **VERIFIED FROM REPOSITORY:** `npm run lint` (`eslint .`) fails immediately under ESLint `9.39.5` (`ESLint couldn't find an eslint.config.(js|mjs|cjs) file`) because no ESLint v9 flat configuration file exists in the repository.
- **VERIFIED FROM REPOSITORY:** Because `JSON.parse(jsonValue)` is cast directly to `CanonicalPayload` without runtime schema validation (`src/App.tsx:29-44`), valid JSON inputs missing top-level arrays (such as `{}`) throw `TypeError: data.teachers is not iterable` at `src/engine/validator.ts:19`.

## 10. Debugging

- **VERIFIED FROM REPOSITORY:** Forty-six minutes after the final GitHub Mobile Web UI edit (`be4aa78` at `13:51:00+03:00`), Termux commit `28298f9` (`14:37:27+03:00`) resolved every build-time error so `tsc -b && vite build` succeeded cleanly:
  1. Added `"lucide-react": "^1.24.0"` to `dependencies` and `"@types/node": "^26.1.1"` to `devDependencies` in `package.json`.
  2. Replaced `path.resolve(__dirname, './src')` with ESM-valid `path.resolve(process.cwd(), './src')` in `vite.config.ts:10`.
  3. Restored the missing `)` on `src/sections/GateReport.tsx:161`.
- **VERIFIED FROM REPOSITORY:** Source comments in `src/engine/validator.ts` record two domain-logic fixes incorporated into the v2 validator: switching foreign-key lookups from `.id` to `teacher_id`/`subject_code` (`validator.ts:55`) and keying `I012` capability duplicate checks on sorted `grades_can_teach` (`validator.ts:103-109`).
- **VERIFIED FROM REPOSITORY:** Three client-side UI/runtime bugs remain present in the frozen `main` codebase (`28298f9`):
  - **Reset → Run Gatecheck false-pass crash:** `handleReset` sets `jsonValue` to `'{}'` (`src/App.tsx:69`); clicking **Run Gatecheck** sets `hasRun = true` and `layerStates.Schema = 'RUNNING'`, throws `TypeError: data.teachers is not iterable` in `runSchemaRules`, logs only to `console.error` (`src/App.tsx:55-57`), leaves `Schema` spinning in `RUNNING`, and triggers `FindingsPanel.tsx:132-149` (`hasRun && findings.length === 0`) to falsely render `"All checks passed"`.
  - **Premature pass state during animation:** Setting `hasRun = true` and `report = null` before `await runValidation()` completes (`src/App.tsx:37-38`) causes `FindingsPanel` to display `"All checks passed"` throughout the 1,800 ms (`3 × 600 ms`) gate animation before actual findings arrive.
  - **Stale line-number gutter:** `JsonEditor.tsx:24` initializes `lineCount` to `useState(1)` and recalculates it only inside `handleChange`, displaying `"1 lines"` on initial load and after clicking **Load Sample** or **Reset** until the textarea is edited.

## 11. Testing

- **VERIFIED FROM REPOSITORY:** Zero automated backend or frontend test files (`*.test.*`, `*.spec.*`, `__tests__`) and zero test frameworks (Vitest, Jest, Playwright, Cypress) exist on any branch of `Sami-rixx/gatechecker-v2`.
- **VERIFIED FROM REPOSITORY:** `package.json:6-11` defines only `dev`, `build`, `lint`, and `preview`; executing `npm test` exits with `npm error Missing script: "test"`.
- **FOUNDER-CONFIRMED:** The `"566 backend tests and 56 frontend tests"` milestone from the initial prompt belonged to `Sami-rixx/mobius-ledger-v2-` (`MIA-PROJECT-007`), not GateChecker v2.
- **VERIFIED FROM REPOSITORY:** Built-in functional verification in `Sami-rixx/gatechecker-v2` relies solely on manual execution against `SAMPLE_DATA` (`src/engine/sampleData.ts:3-97`, inspecting 32 records with 81 weekly periods demanded vs. 188 supplied to yield `PASSED` at `100%` confidence), as independently noted in `02-gatechecker-contract-ledger.md` (`"[x] No test files exist (confirmed)"`).

## 12. Final status

- **VERIFIED FROM REPOSITORY:** `main` stands at commit `28298f9d46129cd3c856ffe2655b67532c0bb875` (`2026-07-13T14:37:27+03:00`) with a working TypeScript + Vite production build (`dist/`) and Vercel SPA routing configuration (`vercel.json`) linked to `https://gatechecker-v2.vercel.app`.
- **VERIFIED FROM REPOSITORY:** Two subsequent branches — `audit/gatechecker-contract` (`ea62282`, `2026-08-12`) and `contract-audit/final` (`b74c779`, `2026-08-28`) — contain `02-gatechecker-contract-ledger.md` and remain unmerged with zero open or closed pull requests.
- **FOUNDER-CONFIRMED:** GateChecker v2 is effectively feature-frozen at `main` (`28298f9`), and the August 2026 contract-audit branches were exploratory analyses never intended to be merged into `main`.

## 13. Limitations

- **VERIFIED FROM REPOSITORY:** Compile-time TypeScript interfaces (`src/types/gatechecker.ts`) are not backed by runtime schema validation, so malformed JSON objects lacking `teachers`, `preferences`, `capabilities`, or `subjects` arrays throw runtime `TypeError` exceptions, non-integer numbers (`1.5`) satisfy `S001`/`S002` range checks, and `subjects[].periods_per_week.length` is not checked against `subjects[].grade_levels.length` (`src/engine/validator.ts:19-44,183-187`).
- **VERIFIED FROM REPOSITORY:** Declared fields `policy.generalists_grade_scope`, `subjects[].requires_lab`, `school.*`, and `schema_version` have zero runtime enforcement in `src/engine/validator.ts`, and duplicate `teacher_id` or `subject_code` master keys are not rejected despite `README.md:57-58` documenting them as unique identifiers.
- **VERIFIED FROM REPOSITORY:** `F001` (`src/engine/validator.ts:165-179`) credits subject-grade coverage even when the capability references a nonexistent `teacher_id` flagged by `I011`, and `F002` compares only aggregate school-wide periods rather than per-subject/per-grade qualified teacher capacity.
- **VERIFIED FROM REPOSITORY:** Repository tooling and hygiene limitations include the missing `.gitignore`, 10,263+ tracked `node_modules/` files with `android-arm64` binaries on `main`, missing `eslint.config.js` breaking `npm run lint`, a broken `/vite.svg` favicon link (`index.html:5`), external Google Fonts network dependency (`src/index.css:1`), and zero automated tests.
- **VERIFIED FROM REPOSITORY:** Because state exists solely in React `useState` memory without `localStorage` or a backend, edits are lost on page refresh unless manually exported via **Export Report**.

## 14. MIA learning outcomes

- **TECHNICAL INFERENCE:** Learners master the distinction between **static TypeScript interfaces** (`src/types/gatechecker.ts`) and **executable runtime contracts** (`src/engine/validator.ts`), seeing firsthand why `JSON.parse()` requires runtime structural guards before domain rules run.
- **TECHNICAL INFERENCE:** Learners study a real smartphone-native hybrid workflow on an **itel RS4 (Android 13)** — pairing **ChatGPT** + **GitHub Mobile Web UI** for rapid prototyping with **Termux** (`tsc -b && vite build`) for compiler verification and **Mistral Vibe** for clean-room contract auditing — and learn why AI/web-UI edits must always be validated by a local terminal build.
- **TECHNICAL INFERENCE:** Learners see how pre-solver data pipelines decompose validation into orthogonal gates (`Schema` → `Integrity` → `Feasibility`), separate blocking errors (`FATAL`) from weighted confidence penalties (`HIGH`, `MEDIUM`, `LOW`), and document upstream/downstream payload contracts across multi-repo systems (`MIA-PROJECT-004` → `MIA-PROJECT-003`).
- **TECHNICAL INFERENCE:** Learners internalize essential mobile Git hygiene from the Termux `node_modules/` commit (`28298f9`), understanding why `.gitignore` must precede `npm install` to avoid polluting repositories with megabytes of OS/architecture-specific native binaries (`@esbuild/android-arm64`, `@rollup/rollup-android-arm64`).

## 15. Beginner teaching opportunities

- **TECHNICAL INFERENCE:** Because the entire rules engine resides in one self-contained, zero-dependency 368-line file (`src/engine/validator.ts`) using basic loops, `Set`, and `Map`, beginners can read and modify real validation logic on a smartphone screen without backend, database, or auth boilerplate.
- **TECHNICAL INFERENCE:** Reproducing commit `28298f9`'s three build fixes (`lucide-react` missing from `package.json`, `__dirname` vs. `process.cwd()` in ESM `vite.config.ts`, and the missing parenthesis in `GateReport.tsx:161`) gives beginners an authentic, confidence-building exercise in reading Termux `npm run build` compiler errors after copying AI-generated code.
- **TECHNICAL INFERENCE:** Tracing the **Reset → Run Gatecheck** bug (`App.tsx:37,55,69` + `FindingsPanel.tsx:132`) teaches beginners how UI state flags (`hasRun`, `isRunning`, `report`) and silent `catch` blocks can create dangerous false-positive UI states (`"All checks passed"`).
- **TECHNICAL INFERENCE:** Using Kenyan CBC Junior School (`G7`–`G9`) subjects (`MATH`, `ENG`, `KIS`, `SCI`, `SOC`, `CRE`, `AGR`, `PE`) in `SAMPLE_DATA` makes foreign-key integrity (`I011`) and supply-vs-demand checks (`F002`) immediately intuitive to learners familiar with local school timetabling.

## 16. Possible exercises

- **TECHNICAL INFERENCE:** **Exercise 1 — Add Runtime Structural Guards & Fix False-Pass UI State:** Reproduce the `{}` crash after clicking **Reset → Run Gatecheck** (`src/App.tsx:69`, `src/engine/validator.ts:19`), implement a `S000` top-level guard checking required objects/arrays before `S001` executes, and update `FindingsPanel.tsx` so `"All checks passed"` renders only when `!isRunning && report?.status === 'PASSED'`.
- **TECHNICAL INFERENCE:** **Exercise 2 — Fill Reserved Rule Slots from the Contract Ledger:** Using the placeholder rule numbering gaps (`S003`, `I001`, `F003`) and `02-gatechecker-contract-ledger.md` (`b74c779`), implement `S003` (`grade_levels.length === periods_per_week.length` and positive integer periods), `I001` (unique `teacher_id` and `subject_code` primary keys), and `Number.isInteger` enforcement in `S001`/`S002`.
- **TECHNICAL INFERENCE:** **Exercise 3 — Create a Vitest Suite in Termux:** Add `vitest` and `"test": "vitest run"` to `package.json`, then write unit tests for `runValidation()` covering `SAMPLE_DATA` (`PASSED`) plus synthetic payloads triggering each of the nine rules (`S001`, `S002`, `I011`, `I012`, `I013`, `F001`, `F002`, `F007`, `F008`) across blocking and non-blocking policy settings.
- **TECHNICAL INFERENCE:** **Exercise 4 — Clean Up Mobile Git & Lint Tooling:** Derive line numbers directly from `value.split('\n').length` in `src/sections/JsonEditor.tsx` so **Load Sample** displays accurate line counts immediately, add `.gitignore` (`node_modules/`, `dist/`) while untrack-cleaning `node_modules/`, and add `eslint.config.js` so `npm run lint` succeeds.

## 17. Source references

- **VERIFIED FROM REPOSITORY:** Root configuration and documentation files on `main` (`28298f9d46129cd3c856ffe2655b67532c0bb875`): `README.md`, `package.json`, `package-lock.json`, `vite.config.ts`, `vercel.json`, `index.html`, `tailwind.config.js`, `postcss.config.js`, `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json`.
- **VERIFIED FROM REPOSITORY:** Application and validator source files on `main` (`28298f9d46129cd3c856ffe2655b67532c0bb875`): `src/main.tsx`, `src/vite-env.d.ts`, `src/index.css`, `src/App.tsx`, `src/types/gatechecker.ts`, `src/engine/validator.ts`, `src/engine/sampleData.ts`, `src/sections/JsonEditor.tsx`, `src/sections/ValidationPipeline.tsx`, `src/sections/FindingsPanel.tsx`, `src/sections/GateReport.tsx`.
- **VERIFIED FROM REPOSITORY:** On-device Android ARM64 build artifacts in commit `28298f9d46129cd3c856ffe2655b67532c0bb875`: `node_modules/@esbuild/android-arm64/bin/esbuild` (ELF64 `/system/bin/linker64`), `node_modules/@rollup/rollup-android-arm64/rollup.android-arm64.node`, `node_modules/.tmp/tsconfig.app.tsbuildinfo`, `node_modules/.tmp/tsconfig.node.tsbuildinfo`, and `dist/index.html`.
- **VERIFIED FROM REPOSITORY:** Complete `main` commit chain (`Sami-rixx/gatechecker-v2`): `820e1aeb56a9a5d7db2109c2aa6286cf45170f13` (`2026-07-08`), `5f2e63ca165d376925324afe05f0130f98e043a2` (`2026-07-08`), `a051796d1202e183caaebd249a4c9a829b993fc2` (`2026-07-13`), `eaaf9e7326f7b4171f8b30b585f603fc8e5a8bfe` (`2026-07-13`), `cf77ba42741766f96dc4049c4c3c54d25458082e` (`2026-07-13`), `7db8fc670ecb0e0e2f77aabe7a16c33aceff9190` (`2026-07-13`), `3e106d8e4eb7f6d494043d364afe6be94c0ea3b7` (`2026-07-13`), `9ef657c738806c3a2f9713806214fb3934b6e6ad` (`2026-07-13`), `be4aa7868c24342a8197ad6297bc72614caac88c` (`2026-07-13`), and `28298f9d46129cd3c856ffe2655b67532c0bb875` (`2026-07-13`).
- **VERIFIED FROM REPOSITORY:** Exploratory contract-audit branches in `Sami-rixx/gatechecker-v2`: branch `audit/gatechecker-contract` (`ea622827f3eb58b65a7352bd0b178eb8b5632d12`, `2026-08-12`, adding `02-gatechecker-contract-ledger.md`) and branch `contract-audit/final` (`b74c779779f34aff25030626e454001727f4b5c3`, `2026-08-28`, updating `02-gatechecker-contract-ledger.md` with `Co-Authored-By: Mistral Vibe <vibe@mistral.ai>`).

## 18. Open questions for the founder

- **FOUNDER-CONFIRMED:** **Resolved — Context Note & Verification Checklist Mismatch:** All Express, SQLite, 566-backend/56-frontend test, and October 2026 Claude security-review references in the initial prompt belonged to `Sami-rixx/mobius-ledger-v2-` (`MIA-PROJECT-007`), whereas `GateChecker v2` (`MIA-PROJECT-004`) is confirmed as the standalone client-side SPA inspected in `Sami-rixx/gatechecker-v2`.
- **FOUNDER-CONFIRMED:** **Resolved — GateChecker v1 & Downstream Allocator Lineage:** GateChecker v1 was an earlier, simpler script, and GateChecker v2 was built as the upstream validation pre-processor for `Sami-rixx/mobius-timetable-instructions` (`MIA-PROJECT-003`).
- **FOUNDER-CONFIRMED:** **Resolved — AI Tool Attribution & Mobile Commit Channels:** ChatGPT generated the initial validator/UI code and Vercel configuration files copied into the repo, the July 13 `users.noreply.github.com` commits were manual edits made through the GitHub Mobile Web UI, and Mistral Vibe was used in August 2026 for the contract-audit branch.
- **FOUNDER-CONFIRMED:** **Resolved — Smartphone Device & Termux Build Environment:** Development ran on an **itel RS4** with **Android 13**, using the mobile browser for GitHub Web UI commits (`noreply`) and **Termux** for `npm install` and Vite builds (`samimungai001@gmail.com`), where omitting `.gitignore` resulted in `node_modules/` being committed in `28298f9`.
- **FOUNDER-CONFIRMED:** **Resolved — Rule Numbering Gaps & Branch Freeze Status:** Omitted rule numbers (`S003`+, `I001`–`I010`, `F003`–`F006`) were intentional placeholders for future expansion, `audit/gatechecker-contract` and `contract-audit/final` were exploratory and never meant to merge, and `main` (`28298f9`) is feature-frozen with zero remaining open provenance questions.
