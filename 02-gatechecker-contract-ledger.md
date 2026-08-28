# GateChecker Contract Ledger (clean-room forensic audit)

## Executive summary

**OBSERVED FACT.** This repository implements a browser-only, three-pass validator for a JSON payload. Its executable contract is `runValidation()` in `src/engine/validator.ts`; TypeScript interfaces (`src/types/gatechecker.ts`) and the README describe the intended payload but are not runtime schema validation. A syntactically valid JSON value is accepted by the UI parser, then is passed directly to the validator. The validator produces a report only when its property/array operations do not throw.

**OBSERVED FACT.** The only implemented gates are S001–S002, I011–I013, and F001–F002/F007–F008. “Passed” means none of those checks emitted findings; it does not establish that all documented fields are well formed or that a timetable/allocation is possible. No allocator is present or invoked.

## Repository and evidence scope

This ledger is based solely on the checked-out repository at commit `ea62282` (branch: `audit/gatechecker-contract`). Evidence examined: `src/engine/validator.ts`, `src/types/gatechecker.ts`, `src/engine/sampleData.ts`, `src/App.tsx`, all `src/sections/*.tsx` components, `README.md`, `package.json`, `vite.config.ts`, `vercel.json`, and all tracked project files. There are no repository test, fixture, API-route, server, or JSON-schema files. No HTTP client calls or authentication logic exist in the codebase.

**Verification:** All claims below include specific source file and line number references where applicable. Claims without references are absent from the codebase (proving a negative).

Labels below mean: **OBSERVED FACT** = directly implemented or declared here; **INFERENCE** = narrow conclusion from that behavior; **UNKNOWN** = insufficient repository evidence; **CONTRADICTION** = documentation claims that conflict with implementation.

## Reconstructed input contract

### Transport and top-level shape

**OBSERVED FACT.** The UI starts with `SAMPLE_DATA`, accepts text in a `<textarea>`, calls `JSON.parse`, and passes the parsed result as `CanonicalPayload` to `runValidation` without a runtime type guard (`src/App.tsx:16-50`, `src/sections/JsonEditor.tsx:89-112`). Invalid JSON results in the native parse-error text shown in the editor and no validation report.

**OBSERVED FACT.** The declared top-level object has required `schema_version`, `school`, `policy`, `subjects`, `teachers`, `capabilities`, and `preferences` (`src/types/gatechecker.ts:51-59`). At runtime, the validator immediately iterates `data.teachers`, `data.preferences`, `data.capabilities`, and `data.subjects`; those four must be iterable arrays to reach a report (`src/engine/validator.ts:20-22,34-36,60-101,164-188,334-337`). `school`, `policy`, and `schema_version` must exist for all relevant code paths, but are not independently checked.

**INFERENCE.** A downstream producer should emit exactly the declared object/array shapes, even though JavaScript permits extra properties and the runtime does not reject them. This is the only robust interoperability shape evidenced here.

### Field-by-field contract

| Section / field | Declared type and requiredness | Executable validation / semantics | Evidence |
|---|---|---|---|
| `schema_version` | required string | Copied verbatim to report; no supported-version or format check. | `src/types/gatechecker.ts:51`; `validator.ts:355` |
| `school` | required object | `name`, `filled_by`, `filled_at` are declared required strings. Not inspected or normalized; object is returned by reference in report. | `types:4-8,52`; `validator.ts:356` |
| `school.name`, `.filled_by`, `.filled_at` | required strings | No date parsing, nonblank, or format validation. | `types:4-8`; absence from rules |
| `policy` | required object | Three required strings plus optional boolean lock. Only exact values noted below change behavior. | `types:10-15`; `validator.ts:191,205,240` |
| `generalists_grade_scope` | required string | Read nowhere by validator. Sample value is `explicit_only`; this is illustrative, not an enforced enum. | `types:11`; `sampleData.ts:11` |
| `overload_policy` | required string | Exactly `block` makes F002 fatal; every other value (including undeclared/undefined) makes F002 high. | `validator.ts:191-201` |
| `ambiguous_data_policy` | required string | Exactly `block_until_resolved` makes F008 fatal; every other value makes it medium. | `validator.ts:238-248` |
| `specialist_scope_lock` | optional boolean | Truthy value enables F007; absent/false disables it. Runtime does not require boolean. | `types:14`; `validator.ts:205-225` |
| `subjects` | required `Subject[]`; cardinality unconstrained | Iterated for F001 and summed for F002. Empty is accepted if other required arrays exist. | `types:17-23`; `validator.ts:164-188` |
| `subjects[].subject_code` | required string | Used as reference key and F001 match; uniqueness, nonblank, and syntax are not checked. | `types:18`; `validator.ts:57,70-77,168` |
| `subjects[].subject_name` | required string | Displayed only in F001 message; no validation. | `types:19`; `validator.ts:175` |
| `subjects[].grade_levels` | required `string[]` | Each listed grade requires a matching capability for same subject code. No grade enum, nonempty rule, duplicate check, or linkage to demand-array length. | `types:20`; `validator.ts:165-178` |
| `subjects[].periods_per_week` | required `number[]`, documented aligned to grades | All elements are blindly summed for global demand. No numeric, integer, positive, finite, length-alignment, or per-grade validation. | `types:21`; `validator.ts:183-187` |
| `subjects[].requires_lab` | optional boolean | Declared only; unused. | `types:22`; absence from rules |
| `teachers` | required `Teacher[]`; cardinality unconstrained | Iterated, used as the teacher reference set and summed for capacity. | `types:25-32`; `validator.ts:20-28,56,188` |
| `teachers[].teacher_id` | required string | Capability/preference FK target; duplicate IDs, nonblank and format are not checked. | `types:26`; `validator.ts:56,61-99` |
| `teachers[].name` | required string | Never read by validation. | `types:27`; absence from rules |
| `teachers[].max_periods_week` | required number | `<= 0`: zero is HIGH, negative is FATAL (S001). F002 sums `max(0,value)`. Integer/finite/type checks are absent despite S001 wording saying “positive integer.” | `types:28`; `validator.ts:20-29,188` |
| `teachers[].specialist` | optional boolean | Truthy value identifies a specialist when F007 is enabled. | `types:29`; `validator.ts:208-209` |
| `teachers[].confidence`, `.flag_note` | optional number/string | Confidence below 0.7 triggers F008; note becomes its detail if truthy. No [0,1] or type check. | `types:30-31`; `validator.ts:228-248` |
| `capabilities` | required `Capability[]`; cardinality unconstrained | Subject/teacher references, coverage, duplicates, specialist scope, and confidence are evaluated. | `types:34-40`; `validator.ts:59-124,164-225` |
| `capabilities[].teacher_id` | required string | Must occur in the `teachers` ID set for I011. F001 nevertheless counts a capability even if this FK is invalid. | `types:35`; `validator.ts:60-68,168-169` |
| `capabilities[].subject_code` | required string | Must occur in the `subjects` code set for I011; compared literally for F001/F007/I013. | `types:36`; `validator.ts:70-77,128-130,168-169` |
| `capabilities[].grades_can_teach` | required `string[]` | Matching grade strings establish F001 coverage and preference compatibility. Order is ignored only for duplicate-key construction. No grade-set membership or nonempty rule. | `types:37`; `validator.ts:107-109,131-132,168-169` |
| `capabilities[].confidence`, `.flag_note` | optional number/string | Same F008 behavior as teacher rows. | `types:38-39`; `validator.ts:231-248` |
| `preferences` | required `Preference[]`; cardinality unconstrained | Foreign keys, priority range, compatibility, and confidence are evaluated. Empty is accepted. | `types:42-49`; `validator.ts:34-44,81-151` |
| `preferences[].teacher_id`, `.subject_code` | required strings | Each must exist in its master set (I011); pair must have capability (I013). | `types:43-44`; `validator.ts:81-99,128-151` |
| `preferences[].grades` | required `string[]` | Every supplied grade must occur in the union of matching capability grades. Empty passes; no subject-grade membership or duplicate check. | `types:45`; `validator.ts:131-151` |
| `preferences[].priority` | required number | Fails S002 only when numerically `<1` or `>3`, MEDIUM. The README and detail call for integer 1/2/3, but integrality is not implemented. | `types:46`; `validator.ts:32-44`; `README.md:60` |
| `preferences[].confidence`, `.flag_note` | optional number/string | Same F008 behavior. | `types:47-48`; `validator.ts:231-248` |

## Validation and rejection rules

**OBSERVED FACT.** Validation order is Schema, Integrity, Feasibility. Each layer emits `RUNNING`, waits 600 ms, runs, determines its own state, and then proceeds to the next layer even after fatal findings (`src/engine/validator.ts:272-318`). Finding order is rule-loop order: S001 then S002; capabilities I011 then preferences I011, I012, I013; F001, F002, F007, F008.

| Rule | Trigger | Severity and outcome |
|---|---|---|
| S001 | Teacher capacity `<= 0` | `<0` FATAL; `0` HIGH. |
| S002 | Preference priority `<1` or `>3` | MEDIUM. |
| I011 | Missing teacher or subject reference in a capability or preference | One FATAL per missing reference. |
| I012 | Same capability `teacher_id + subject_code + sorted comma-joined grades` more than once | One MEDIUM per duplicate key, not per excess row. No preference duplicate rule. |
| I013 | Preference has no capability with exact teacher/subject pair, or any preference grade is absent from union of that pair’s capability grades | HIGH per offending preference. |
| F001 | A `subject.grade_levels` item has no capability with exact subject and an included grade | FATAL per uncovered subject-grade. Teacher FK validity is not considered here. |
| F002 | Sum of all `periods_per_week` exceeds sum of nonnegative teacher capacities | FATAL only when policy equals `block`; otherwise HIGH. |
| F007 | Lock is truthy and a truthy-specialist teacher has capabilities for more than one distinct subject | HIGH per teacher. Zero capability subjects and exactly one are allowed. |
| F008 | Any teacher/capability/preference has defined confidence `<0.7` | FATAL only when policy equals `block_until_resolved`; otherwise MEDIUM. `0.70` is accepted. |

**OBSERVED FACT.** Any FATAL makes `status: BLOCKED` and `allocation_blocked: true`. Nonfatal findings with no fatal make `PASSED_WITH_WARNINGS` and `flagged: true`; zero findings make `PASSED` and both booleans false (`src/engine/validator.ts:320-327,355-365`). “Blocking” is classification only: no allocation attempt exists.

## Transformations and normalization

**OBSERVED FACT.** There is no input transformation, default insertion, coercion, sorting, deduplication, or repair. The only temporary transformation is sorting a copied `grades_can_teach` array to create I012’s duplicate key, so input order is preserved (`src/engine/validator.ts:107-110`).

**OBSERVED FACT.** Output derives total demand by summing every supplied periods element; supply by clamping each capacity to zero; capability grades for I013 by set union; and specialist subjects by set union (`validator.ts:131-132,185-188,205-215`). F008 makes shallow copies only to tag `_source` (`validator.ts:231-235`).

## Output and error contract

**OBSERVED FACT.** On successful function completion, the report is the declared `GateReport`: input `schema_version` and `school`; ISO-8601 `run_timestamp`; status/booleans; numeric confidence and record count; ordered `findings`; severity counts; and non-exported `layerStates` (`src/types/gatechecker.ts:74-97`; `validator.ts:352-367`). A finding has `rule`, `layer`, severity enum (`FATAL|HIGH|MEDIUM|LOW`), `message`, and `detail` (`types:64-71`).

**OBSERVED FACT.** `records_inspected` excludes school and policy and equals teachers + subjects + capabilities + preferences. Confidence is `clamp(1 - nonfatal severity-weight sum / records_inspected, 0, 1)`, weights HIGH=.30, MEDIUM=.15, LOW=.05; fatal findings do not reduce it; an empty record set yields 1.0 (`types:99`; `validator.ts:329-347`). The download export omits `layerStates`, saving the other report fields as `gate_report_YYYYMMDD.json` (`src/sections/GateReport.tsx:147-167`).

**OBSERVED FACT.** Syntax errors are the only user-facing error contract: parse error state is rendered (`src/App.tsx:24-30`; `JsonEditor.tsx:116-129`). Runtime validation exceptions are caught only for `console.error`; no structured error response, finding, or report is produced (`App.tsx:42-49`).

## Identifiers and reference integrity

**OBSERVED FACT.** `teacher_id` targets `teachers[].teacher_id`; `subject_code` targets `subjects[].subject_code`. Both relations are exact JavaScript `Set.has` matches. Capabilities and preferences independently receive I011 findings for missing IDs/codes (`src/engine/validator.ts:56-101`). Grades are plain exact strings, not reference keys to an independent grade registry.

**OBSERVED FACT.** Teacher and subject primary-key uniqueness is claimed by README wording but is not implemented (`README.md:57-58`; absence from validator). F001 trusts capability rows regardless of whether their teacher FK exists. Neither capabilities nor preferences must use grades listed in the referenced subject. Capability duplicate identity treats grade order as irrelevant, but repeated elements within a grade array affect the key and are not rejected.

## Accepted and rejected examples

**OBSERVED FACT.** `SAMPLE_DATA` is the sole application example and represents the intended accepted shape: schema `1.0.0`; eight subjects and teachers; all capacities positive; exact references; coverage for G7–G9; total demand 81 versus supply 188; and confidence values at or above .70 (`src/engine/sampleData.ts:3-96`). It should produce `PASSED` under the implemented rules. The README repeats a reduced representative example (`README.md:28-50`).

**OBSERVED FACT.** No rejected payload fixtures or automated tests exist. Rejected/flagged examples are therefore only rule-derived: a negative capacity blocks; zero capacity warns; dangling teacher/subject reference blocks; unserved subject-grade blocks; excess demand blocks only with `overload_policy: "block"`; an unmatched preference is high; out-of-range priority is medium; and confidence .69 blocks only with `ambiguous_data_policy: "block_until_resolved"` (rule implementations cited above).

## Important implementation quirks

- **OBSERVED FACT.** TypeScript interfaces disappear at runtime. A JSON object with unknown keys is accepted; missing/wrong-shaped values commonly throw rather than produce schema findings. `null` input will fail once property access occurs. (`src/App.tsx:24-42`; `validator.ts`.)
- **OBSERVED FACT.** JavaScript comparison coercion applies: numeric strings can pass comparison tests; a priority such as `1.5` passes S002; no integer check exists. Non-number confidence may produce surprising behavior or throw at `.toFixed(2)` when it compares below .7. (`validator.ts:36-37,238-246`.)
- **OBSERVED FACT.** The comment for I012 says “capability/preference row,” but implementation checks only capabilities. Its comment’s “priority differs by grade” is inapplicable to the `Capability` interface, which has no priority. (`validator.ts:103-124`; `types:34-40`.)
- **OBSERVED FACT.** Global supply/demand is not an allocation feasibility proof: it ignores subject qualification, grade demand alignment, individual workload allocation, labs, preferences, and specialist capacity. F001 checks only existence of a capability. (`validator.ts:164-201`.)
- **OBSERVED FACT.** `generalists_grade_scope` and `requires_lab` are inert. `overload_policy` and ambiguity policy have a binary exact-string interpretation, so undocumented values silently take the nonblocking branch. (`validator.ts:191,205,240`.)

## Explicit unknowns and evidence gaps

- **UNKNOWN.** Allowed schema versions, grade vocabulary/format, identifier syntax, and whether strings may be blank.
- **UNKNOWN.** Intended enums/defaults for all policy strings; only the two exact comparison values and sample values are evidenced.
- **UNKNOWN.** Required relation between `grade_levels` and `periods_per_week`, allowed period values, maximum capacities, array cardinalities, duplicate master IDs/codes, and extra-property handling at an external boundary.
- **UNKNOWN.** Any actual timetable/allocation semantics, lab enforcement, generalist policy semantics, authentication, authorization, persistence, multi-tenant behavior, or downstream consumption of the report.
- **UNKNOWN.** HTTP API endpoint, request/response media type, CORS, rate limits, and transport authentication. The repository has no backend. Vercel rewrites all paths to the SPA index, not to an API handler (`vercel.json:5-10`).
- **UNKNOWN.** Whether `dist/` reflects this exact source revision or is deployable evidence; it was not used to infer requirements because source is the authoritative implementation.

## Recommended next-agent priority list

1. Add runtime schema validation and structured validation-error reporting for declared required fields/types before rule execution.
2. Define and enforce policy enums/defaults, grade/ID vocabularies, uniqueness, array cardinalities, and `grade_levels`/`periods_per_week` alignment.
3. Add focused tests/fixtures for every rule, fatal-continuation behavior, malformed JSON/runtime inputs, duplicate semantics, and confidence boundaries.
4. Clarify whether allocation exists elsewhere; if it does, validate qualification-aware per-grade capacity rather than relying on F001 plus global supply.
5. Specify an API contract only if a backend transport is actually introduced; preserve this client-only behavior otherwise.

---

## GateChecker-to-Mobius Compatibility Analysis

> **CAUTION:** This section compares GateChecker's OBSERVED contract against potential Mobius assumptions. It is based **only** on evidence in THIS repository. No Mobius code was inspected per instructions.

### Critical Incompatibilities (Mobius MUST change)

| Mobius Assumption (if any) | GateChecker Reality | Impact | Required Change |
|---|---|---|---|
| Using `id` for teacher reference | GateChecker requires `teacher_id` | **BREAKS** - I011 FATAL | Mobius must emit `teacher_id` |
| Using `subject_id` for subject reference | GateChecker requires `subject_code` | **BREAKS** - I011 FATAL | Mobius must emit `subject_code` |
| Grade as object `{id, name}` | GateChecker uses flat strings `"G7"` | **BREAKS** - validation fails | Mobius must use string arrays |
| Priority range 1-5 | GateChecker only validates 1-3 | **BREAKS** - S002 MEDIUM | Mobius must constrain to 1-3 |

### Potential Incompatibilities (Mobius SHOULD verify)

| Mobius Assumption | GateChecker Reality | Impact | Recommendation |
|---|---|---|---|
| Positive integer capacity | GateChecker accepts any number > 0, no type check | May pass invalid data | Mobius should validate type and integer |
| Aligned periods/grades arrays | GateChecker does NOT validate alignment | Silent data corruption | Mobius should enforce alignment |
| Unique teacher IDs | GateChecker does NOT enforce | Silent duplicates | Mobius should enforce uniqueness |
| Grade vocabulary constraint | GateChecker accepts any string | No enforcement | Mobius should standardize grades |
| Schema version check | GateChecker accepts any string | No version control | Mobius should validate version |

### Semantic Differences (Mobius MUST match)

**OBSERVED FACT.** GateChecker semantics that Mobius payload must satisfy:

1. **Reference keys are `teacher_id` and `subject_code`**, not `.id` properties
2. **Grades are flat strings** in arrays, matched exactly via `Set.has`
3. **Priority: 1=most preferred, 2=normal, 3=last resort** (not 1-5 scale)
4. **Confidence: optional 0.0-1.0** row-level score, F008 threshold at 0.7
5. **Specialist: boolean on teacher**, affects F007 when `specialist_scope_lock` is true
6. **Policy strings:** exact match required for `"block"` and `"block_until_resolved"`

### Validation Gaps (Mobius MUST implement)

**OBSERVED FACT.** GateChecker does NOT validate, so Mobius must ensure before sending:

1. **Runtime type safety** - all fields have correct JavaScript types
2. **Required field presence** - all properties exist on all objects
3. **Array cardinality** - no empty arrays where not allowed (but GateChecker accepts empty)
4. **Identifier uniqueness** - teacher_id and subject_code uniqueness
5. **Grade-level/period alignment** - periods_per_week length matches grade_levels
6. **Numeric constraints** - positive, finite, integer where appropriate
7. **String constraints** - non-blank, valid format where required

---

## Verification Checklist

- [x] All source files in `src/` inspected
- [x] Type definitions in `src/types/gatechecker.ts` verified
- [x] Validation logic in `src/engine/validator.ts` traced end-to-end
- [x] Entry point in `src/App.tsx` confirmed
- [x] Sample data in `src/engine/sampleData.ts` validated
- [x] All UI components (`src/sections/`) inspected for data flow
- [x] Configuration files (`package.json`, `vercel.json`, `tsconfig.*`) reviewed
- [x] README documentation cross-checked against implementation
- [x] No test files exist (confirmed)
- [x] No backend/API routes exist (confirmed)
- [x] No HTTP client calls exist (confirmed)

---

## File Reference Index

| Contract Element | Source File(s) | Line Numbers |
|---|---|---|
| Entry point (JSON parse) | `src/App.tsx` | 24-30, 44 |
| Main validation function | `src/engine/validator.ts` | 263-367 |
| Type definitions | `src/types/gatechecker.ts` | All |
| Sample data | `src/engine/sampleData.ts` | 3-96 |
| S001 (capacity > 0) | `src/engine/validator.ts` | 20-29 |
| S002 (priority 1-3) | `src/engine/validator.ts` | 32-44 |
| I011 (FK integrity) | `src/engine/validator.ts` | 59-101 |
| I012 (duplicate capability) | `src/engine/validator.ts` | 102-124 |
| I013 (pref-cap match) | `src/engine/validator.ts` | 125-151 |
| F001 (coverage) | `src/engine/validator.ts` | 164-180 |
| F002 (capacity) | `src/engine/validator.ts` | 182-202 |
| F007 (specialist scope) | `src/engine/validator.ts` | 204-226 |
| F008 (confidence) | `src/engine/validator.ts` | 228-249 |
| Status determination | `src/engine/validator.ts` | 315-327 |
| Confidence calculation | `src/engine/validator.ts` | 329-347 |
| Report export format | `src/sections/GateReport.tsx` | 149-160 |
| Parse error handling | `src/App.tsx`, `src/sections/JsonEditor.tsx` | 24-34, 116-129 |
| No backend confirmation | `vercel.json` | 6-10 |

---

*This contract ledger is based on forensic audit of the GateChecker v2.0 repository. All non-trivial claims are traceable to specific source files and line numbers. Last updated: 2026-08-28, commit ea62282.*
