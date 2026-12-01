# Issues & Prioritization

This review covers product behavior, backend implementation, and migration edge cases. Findings are labeled as experimentally reproduced or code-reviewed so evidence and limitations are clear.

## 1. Product Issues

### P1 — Problem statement HTML is rendered as literal text

**Problem:** HTML markup contained in the Polygon problem statement is displayed literally instead of being rendered as formatted content.

**Evidence — Experimentally observed**
- The fetched statement contains HTML markup.
- The application displays tags as text in the problem statement and related sections.
- The parser extracts HTML content, while the Django template applies `linebreaksbr`.

**Root cause:** `linebreaksbr` converts line breaks; it does not render embedded HTML as HTML. Content is therefore displayed as escaped text.

**Impact:** The statement is difficult to read and users see markup instead of intended formatting.

**Recommended improvement:** Sanitize fetched HTML using an allowlist-based sanitizer, then render the sanitized content appropriately. Do not mark untrusted Polygon content as safe without sanitization.

**Priority rationale:** This affects the core problem-viewing experience and was directly observed.

---

### P2 — Cloud-storage migration starts without confirmation

**Problem:** The migration action can be submitted without a confirmation dialog warning the user.

**Evidence — Code-reviewed**
- The form submits the `migrate_to_azure` action.
- The submit handler displays a loading state.
- No confirmation prompt appears before submission.

**Impact:** Users can unintentionally trigger a migration, an operation that may modify or replace stored testcase files.

**Recommended improvement:** Add a confirmation step explaining what will happen, which problem/storage location is affected, and whether existing files may be replaced. Require explicit confirmation.

**Priority rationale:** Confirmation reduces accidental execution of an operation with potentially destructive consequences.

---

### P2 — Copy-solution button can appear when a solution is unavailable

**Problem:** The copy-solution control is rendered independently of whether a main solution exists.

**Evidence — Code-reviewed**
- The copy button is outside the template condition checking `main_solution`.
- JavaScript accesses the solution element and reads its `innerText`.

**Root cause:** Rendering is not conditional on solution availability, and JavaScript does not adequately guard against a missing element.

**Impact:** Users may see a non-functional copy button. Interacting with it when the solution element is absent can produce a JavaScript error.

**Recommended improvement:** Render the button only when a solution exists and add a defensive null check before accessing or copying its content.

**Priority rationale:** A limited but visible functional issue affecting problems without a solution.

---

## 2. Backend Code Issues

# Issues Found During Manual Audit

This document records bugs reproduced during the manual audit, including evidence, impact, root cause, and proposed fixes.

---

## Issue 1: Redis Testcase Cache Invalidation Uses an Incorrect Key Prefix

**Status:** Reproduced 
**Severity:** Medium 
**Area:** Redis caching / testcase cache invalidation

### Description

The cache invalidation logic searches for a Redis key prefix that does not match the prefix used when testcase cache keys are created. Consequently, invalidation fails to remove testcase cache entries and stale data may remain available.

### Evidence

Actual keys used this prefix:

```text
polygon_migration_test_cases_639063_...
```

The invalidation logic searched for:

```text
oj_dev_with_redis_storage_test_cases_639063*
```

Using the correct prefix manually removed the six matching keys.

### Impact

- Cache invalidation may silently fail.
- Stale testcase data may continue to be served.
- Later retrieval or migration operations may use outdated cached data.
- Operators may believe the cache has been cleared when it has not.

### Root Cause

Redis key construction is not centralized and is inconsistent between cache creation/retrieval and invalidation.

### Proposed Fix

- Centralize Redis key construction in one helper.
- Use the helper for cache writes, reads, and invalidation.
- Ensure invalidation removes all keys for the requested Polygon problem.
- Add a regression test that creates cache keys, invokes invalidation, and verifies matching keys are deleted.

---

## Issue 2: Cloud Migration Can Delete Existing Testcases and Complete With Missing Testcases

**Status:** Reproduced — Fix Pending 
**Severity:** High 
**Area:** Cloud storage migration / testcase integrity

### Description

Migration deletes existing cloud testcase objects before validating the completeness of newly fetched testcase data. If a testcase fetch fails, its input/output may be empty. The upload loop skips the incomplete testcase but migration still reports completion, leaving cloud storage incomplete.

### Reproduction

- Polygon problem ID: `620749`
- Database problem ID: `1`
- Original testcase count: `13`
- Original S3 object count: `26` (input/output pairs)

A controlled failure was injected for testcase #3 by setting its input and output to empty strings. The other 12 testcases remained valid.

### Observed Evidence

The migration deleted the original objects:

```text
Deleted 26 objects for problem 1 in bucket testcase
```

It skipped testcase #3:

```text
Skipping test case #3: missing input or output. input: '', output: ''
```

It then continued and reported:

```text
Uploaded 12 test cases to cloud storage
Completed migrate_to_cloud_storage for problem 620749
```

The resulting cloud listing contained **24 objects instead of 26**, meaning testcase #3's input and output objects were missing.

### Impact

- Previously valid cloud testcase data can be deleted.
- Failed testcase retrieval can produce an incomplete migration.
- Migration reports success despite missing testcases.
- Downstream testing/judging may use incomplete testcase coverage.
- Operators may not notice the data loss.

### Root Cause

Existing cloud data is deleted before the newly retrieved testcase data is validated. Incomplete testcase entries are skipped instead of aborting migration.

### Intended Fix

**Validate all testcase data before deleting any existing cloud data.**

1. Validate every testcase has non-empty input and output.
2. Collect the indices of invalid testcases.
3. If any are invalid, log a clear error with the problem ID and testcase indices, then abort by raising an exception.
4. Do not delete or modify existing cloud data if validation fails.
5. Only delete and upload after validation succeeds.

Validation should be placed **before**:

```python
storage.empty_blob(container_name, problem_id_for_naming)
```

Suggested validation:

```python
invalid_test_cases = []

for idx, test in enumerate(test_cases, start=1):
    input_data = test.get("input")
    output_data = test.get("output")

    if not input_data or not output_data:
        invalid_test_cases.append(idx)

if invalid_test_cases:
    error_message = (
        f"Migration aborted for problem {problem_id}: "
        f"invalid test cases {invalid_test_cases}. "
        "Existing cloud data was preserved."
    )

    logger.error(error_message)
    raise ValueError(error_message)
```

### Regression Tests Required

For a simulated testcase with missing input/output, verify:

- Migration aborts with a clear error.
- Existing cloud objects are not deleted.
- Existing cloud testcase data remains unchanged.
- Migration does not report successful completion.

Also verify that migration succeeds with valid testcase data.

---

## Audit Summary

| # | Issue | Status | Severity |
|---|---|---|---|
| 1 | Redis cache invalidation uses incorrect key prefix | Reproduced | Medium |
| 2 | Migration deletes existing data and silently skips failed testcases | Reproduced — Fix Pending | High |

**Note:** Issue #2 has been reproduced with a controlled failure. The intended validation-before-deletion fix has been identified but not yet implemented or regression-tested.---

### P2 — Polygon API requests do not specify explicit timeouts

**Problem:** HTTP requests to Polygon are made without explicit connection and read timeouts.

**Evidence — Code-reviewed:** The API client uses `requests.post(...)` for Polygon operations without passing a `timeout` argument. The package-download request follows the same pattern.

**Root cause:** The client relies on default HTTP behavior rather than enforcing an application-level timeout policy.

**Impact:** If Polygon or the network becomes unresponsive, a request may remain blocked for an extended period, delaying the user request and occupying server resources.

**Recommended improvement:** Specify explicit connection and read timeouts for every external HTTP request. Handle timeout exceptions separately and provide meaningful user-facing errors. Retry only operations for which retrying is safe.

Example:

```python
response = requests.post(
    url,
    data=post_params,
    timeout=(5, 15),
)
```

**Priority rationale:** Reliability issue involving an external dependency; timeouts make request behavior more predictable.

---

## 3. Edge Case Analysis

The following are code-reviewed conclusions unless explicitly noted as experimentally tested.

### 3.1 A Polygon problem has zero sample cases and 15 regular test cases

**Action:** Click **Migrate Test Cases to DB**.

**Expected behavior — Code-reviewed**
- The sample-test list is created by filtering fetched testcases for sample cases.
- With zero samples, the sample migration loop has no records to process.
- The regular testcase migration loop still processes the 15 fetched test cases.
- Those cases are persisted as regular `ProblemTestCase` records.
- The migration can still reach its success-message path.

**Why:** Sample and regular testcase handling are separate. An empty sample list does not prevent the regular testcase loop from executing.

**Caveat:** If sample rows already existed from an earlier migration, the reviewed implementation does not appear to remove those old rows simply because the new source has zero samples.

**Verification status:** Code-reviewed; not independently reproduced as a dedicated runtime test.

---

### 3.2 A problem previously had 20 test cases, but Polygon now has 12

**Action:** Run **Migrate Test Cases to DB** again for the same Polygon problem.

**Expected behavior — Code-reviewed**
- The migration obtains the current 12 testcase records.
- It loads the existing database records.
- It updates the records corresponding to the first 12 incoming cases.
- The migration loop does not clean up the remaining existing records.
- The eight records no longer present in Polygon may remain in the database.
- The migration may still report success.

**Why:** The implementation updates or creates incoming rows but does not reconcile the persisted set against the incoming source list.

**Potential database state:** The database may still contain 20 rows: 12 updated rows and eight stale records from the previous migration.

**Recommended improvement:** Reconcile using stable testcase identifiers. Remove or mark records no longer present after a successful fetch and validation.

**Verification status:** Code-reviewed. The attempted runtime experiment was inconclusive; this should not be presented as experimentally confirmed.

---

### 3.3 Two different Polygon problems have the same title: “Two Sum”

**Action:** Migrate the first problem to the database, then fetch a second problem with the same title but a different Polygon ID and attempt to migrate it.

**Expected behavior — Code-reviewed, with model-constraint caveat**
- Existing-problem lookup is based on Polygon ID, so a different Polygon ID is treated as a different source problem.
- The slug is generated from the title using slugification.
- Both titles can therefore produce the same slug, such as `two-sum`.
- The reviewed view does not appear to add a collision-safe suffix.

**Possible outcomes**
- If the model enforces unique slugs, the second creation may fail with a uniqueness error.
- If slugs are not unique, both records may be created with the same slug, potentially causing ambiguous URL resolution or navigation.

The exact outcome depends on the `Problem` model's slug constraints and URL lookup logic.

**Recommended improvement:** Use Polygon ID as the unique source identity and enforce uniqueness at the database level. Generate collision-safe slugs and ensure URL resolution uses a unique identifier.

**Verification status:** Code-reviewed. The exact database outcome requires checking model constraints and reproducing the scenario.

---

### 3.4 What data is intentionally discarded during “Migrate Test Cases to DB,” and why can it cause problems?

**Action:** Click **Migrate Test Cases to DB**.

**Data discarded or not persisted — Code-reviewed**
1. **Input content after 260 characters:** Input is truncated before persistence.
2. **Output content after 260 characters:** Output is truncated before persistence.
3. **Trailing whitespace:** Input and output are passed through `rstrip()` before storage.
4. **Original Polygon testcase index:** The source index is available in fetched data but is not persisted as a stable identity field in the reviewed path.
5. **Additional testcase metadata:** Fields such as `manual` are not persisted in the reviewed database migration path.

Full testcase content is handled separately through cache/object-storage migration, so database records should not be treated as authoritative complete testcase files.

**Why this can cause problems**
- Consumers of the database may receive incomplete inputs and outputs.
- The database alone cannot reconstruct testcase contents after truncation.
- Losing the original source index makes it harder to identify cases after insertion, deletion, or reordering.
- Removing trailing whitespace can alter content where exact whitespace is meaningful.
- Omitted metadata reduces traceability and the ability to distinguish testcase types or source characteristics.

**Recommended improvement:** Persist a stable source testcase identifier and relevant metadata. If the database intentionally stores previews, make truncation explicit using fields such as `is_truncated`, original length, and source identifier. If full content is required from the database, store complete content or maintain a reliable reference to the full object-storage file.

**Verification status:** Code-reviewed.

---

## 4. Recommended Engineering Order

| Rank | Finding | Priority | Recommended action |
|---|---|---|---|
| 1 | Cloud migration deletes old files before replacement uploads succeed | P1 | Stage new files, validate, switch, then clean up old files |
| 2 | Problem statement HTML renders literally | P1 | Sanitize and safely render supported HTML |
| 3 | Testcase migration leaves stale records | P2 | Reconcile by stable source identifiers |
| 4 | Polygon API requests lack explicit timeouts | P2 | Add connection/read timeouts and timeout handling |
| 5 | Cloud migration has no confirmation | P2 | Add explicit warning and confirmation |
| 6 | Copy-solution button may appear without a solution | P2 | Conditionally render and add defensive JS checks |

## 5. Scope and Verification Notes

- The cloud-storage data-loss issue was experimentally reproduced using a controlled failure after existing files were deleted and before replacement uploads began.
- Literal HTML rendering was observed in the application.
- Missing migration confirmation, copy-button condition, testcase reconciliation behavior, and missing API timeouts were identified through code review.
- The stale testcase runtime experiment was inconclusive; that finding is presented as a code-reviewed conclusion rather than a reproduced result.
- The edge cases are primarily code-reading conclusions. Exact behavior may depend on model constraints, existing database state, and the runtime migration path.
- The duplicate-slug scenario requires verification of the `Problem` model's slug uniqueness constraint and URL lookup behavior before asserting the exact outcome.
