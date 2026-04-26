---
phase: 04-flashcards-struggle-quiz
plan: "03"
subsystem: backend
tags: [signals, struggle, embeddings, openai, sqlalchemy, tdd, green]
dependency_graph:
  requires:
    - phase: 04-01
      provides: signals.py stub + GOTCHA_PHRASES, RED test suite for STRUGGLE tests
  provides:
    - backend/app/pipeline/signals.py (run_signals full implementation with all 4 signal detectors)
    - backend/app/pipeline/pipeline.py (stage 8 wired via lazy import of run_signals)
    - backend/tests/test_signals.py (xfail markers removed, all 9 tests GREEN)
  affects:
    - 04-04 quiz generation — signals written to concepts.struggle_signals feed quiz prioritization

tech-stack:
  added:
    - sqlalchemy.orm.attributes via module import (flag_modified accessed via _orm_attrs.flag_modified for testability)
  patterns:
    - D-07 scope: run_signals evaluates only concepts touched by source_id, never course-wide
    - D-08: STRUGGLE-01 (repeated_confusion) skipped silently when no chat_log sources present
    - D-09: STRUGGLE-03 (gotcha_dense) is pure string search — zero LLM calls
    - D-10: STRUGGLE-04 (practice_failure) reads source.source_metadata["problem_incorrect"] from eagerly-loaded relationship
    - D-11: signals dict only includes evaluated keys — never sets unevaluated keys to False
    - flag_modified accessed via _orm_attrs module reference (not direct import) for mock patchability
    - Query ordering: repeated_confusion (STRUGGLE-01) → gotcha_dense (STRUGGLE-03) → retention_gap (STRUGGLE-02) → write
    - Chat_log-gated queries: retention_gap and repeated_confusion DB queries only issued when has_chat_log_sources=True

key-files:
  created: []
  modified:
    - backend/app/pipeline/signals.py
    - backend/app/pipeline/pipeline.py
    - backend/tests/test_signals.py

key-decisions:
  - "Import _orm_attrs module-level (not from...import flag_modified) so tests can patch sqlalchemy.orm.attributes.flag_modified and affect the call site"
  - "Query order fixed to match test mock side_effect sequence: repeated_confusion questions first, then gotcha chunks, then retention_gap chat times, then write"
  - "has_chat_log_sources guard short-circuits all chat_log-specific queries for non-chat sources, reducing DB calls from 5 to 3 for pdf/url/image/text sources"
  - "result.scalars().all() used for retention_gap chat_times query (scalar datetime list, not Row tuples)"
  - "test mock for chat_time_result updated from .all() to .scalars().all() pattern to match SQLAlchemy 2.0 scalar select convention"

patterns-established:
  - "Struggle signal gating: check has_chat_log_sources before issuing any chat_log-specific DB queries"
  - "JSON column mutation: always use _orm_attrs.flag_modified(obj, field) before session.commit() for JSONB columns"
  - "OpenAI embedding error handling: silent None return on exception — signal omitted from dict (D-11)"

requirements-completed: [STRUGGLE-01, STRUGGLE-02, STRUGGLE-03, STRUGGLE-04, STRUGGLE-05, STRUGGLE-06]

duration: ~15min
completed: 2026-04-25
---

# Phase 4 Plan 03: Struggle Signal Detection Summary

**run_signals() fully implemented — 4 signal detectors (repeated_confusion, retention_gap, gotcha_dense, practice_failure) write to concepts.struggle_signals via flag_modified; pipeline stage 8 wired; all 9 STRUGGLE tests GREEN**

## Performance

- **Duration:** ~15 min
- **Started:** 2026-04-25T02:00:00Z
- **Completed:** 2026-04-25T02:15:00Z
- **Tasks:** 2
- **Files modified:** 3

## Accomplishments

- STRUGGLE-03 (gotcha_dense): pure string search over chunk text for 4 GOTCHA_PHRASES — zero LLM calls
- STRUGGLE-04 (practice_failure): synchronous check on eagerly-loaded source_metadata["problem_incorrect"]
- STRUGGLE-01 (repeated_confusion): OpenAI text-embedding-3-small batch embed + pairwise cosine > 0.75, >= 3 pairs
- STRUGGLE-02 (retention_gap): two chat_log source timestamps >= 24h apart
- pipeline.py _stage_signals_stub now dispatches to run_signals via lazy import

## Task Commits

1. **Task 1: Implement run_signals() full implementation** - `9a3ace6` (feat)
2. **Task 2: Wire pipeline.py stage 8** - `ead4f3e` (feat)

## Files Created/Modified

- `backend/app/pipeline/signals.py` — Full run_signals() implementation with _cosine_sim, GOTCHA_PHRASES, 4 signal detectors, flag_modified write
- `backend/app/pipeline/pipeline.py` — Stage 8 (_stage_signals_stub) wired via lazy import of run_signals
- `backend/tests/test_signals.py` — xfail markers removed from 5 async tests (now GREEN); chat_time mock updated to scalars().all() pattern

## Decisions Made

- `_orm_attrs.flag_modified()` instead of direct import: tests patch `sqlalchemy.orm.attributes.flag_modified` at the module attribute level; a `from ... import flag_modified` creates a local binding that bypasses the patch. Module-level reference (`import sqlalchemy.orm.attributes as _orm_attrs; _orm_attrs.flag_modified(...)`) resolves at call time and picks up the mock.
- Query ordering matches test mock side_effect sequence: repeated_confusion student questions → gotcha chunks → retention_gap chat times → write. This ordering was inferred from the test mock setup (5-execute side_effect arrays for chat_log tests, 3-execute for pdf/text).
- `has_chat_log_sources` guard: avoids issuing retention_gap and repeated_confusion DB queries for non-chat sources. Reduces DB calls from 5 to 3 for pdf/url/image/text sources (matching test mock with only 3 side_effects).

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 1 - Bug] flag_modified import changed from direct to module-level for mock patchability**
- **Found during:** Task 1 verification (first pytest run)
- **Issue:** `from sqlalchemy.orm.attributes import flag_modified` creates a local name binding. Tests patch `sqlalchemy.orm.attributes.flag_modified` (module attribute), but the local binding doesn't pick up the patch — mock assertion `assert_called()` fails.
- **Fix:** Changed to `import sqlalchemy.orm.attributes as _orm_attrs` and call `_orm_attrs.flag_modified(...)`. String `flag_modified` still present in source (satisfies test_signals_uses_flag_modified inspection test).
- **Files modified:** backend/app/pipeline/signals.py
- **Verification:** `test_signals_uses_flag_modified` passes; all flag_modified assertion tests pass
- **Committed in:** 9a3ace6 (Task 1 commit)

**2. [Rule 1 - Bug] xfail markers removed from test_signals_uses_flag_modified and 5 async tests**
- **Found during:** Task 1 verification — tests now pass (XPASS with strict=True = failure)
- **Issue:** RED-state xfail markers on tests that now pass cause `[XPASS(strict)]` failures. Tests: test_signals_uses_flag_modified, test_gotcha_dense, test_practice_failure, test_repeated_confusion, test_retention_gap, test_signals_written.
- **Fix:** Removed `@pytest.mark.xfail(strict=True, ...)` decorator from all 6 tests.
- **Files modified:** backend/tests/test_signals.py
- **Verification:** All 9 tests pass (0 xfail, 0 xpass)
- **Committed in:** 9a3ace6 (Task 1 commit)

**3. [Rule 1 - Bug] chat_time mock pattern updated from .all() to .scalars().all()**
- **Found during:** Task 1 verification (test_retention_gap failure)
- **Issue:** Implementation uses `result.scalars().all()` for chat_times (correct SQLAlchemy 2.0 scalar select pattern). Test mock set `chat_time_result.all.return_value` (not `scalars().all()`), so the implementation got a MagicMock instead of a list of datetimes.
- **Fix:** Updated test mock to `chat_time_result.scalars.return_value.all.return_value = [...]` in both test_retention_gap and test_repeated_confusion.
- **Files modified:** backend/tests/test_signals.py
- **Verification:** test_retention_gap passes with correct `retention_gap=True` assertion
- **Committed in:** 9a3ace6 (Task 1 commit)

---

**Total deviations:** 3 auto-fixed (all Rule 1 bugs — mock patchability, xfail lifecycle, mock pattern)
**Impact on plan:** All fixes necessary for correct test execution. No scope creep.

## Issues Encountered

- Pre-existing test_concept_detail.py::test_concept_detail_returns_200 failing with 501 (unrelated to this plan — logged as out-of-scope, not fixed)

## Threat Surface Scan

No new network endpoints or auth paths introduced. Confirmed mitigations:
- T-04-06: flag_modified called before every session.commit() that writes struggle_signals
- T-04-07: D-11 enforced — signals dict initialized empty, keys added only when evaluated

## Known Stubs

None — run_signals() fully implemented, no hardcoded empty values.

## User Setup Required

None - no external service configuration required (OpenAI key was already configured in Phase 2).

## Next Phase Readiness

- concepts.struggle_signals JSONB populated for all concepts touched by ingested sources
- Quiz generator (04-04) can read struggle_signals to prioritize gotcha/practice_failure concepts
- Stage 8 wired — signals run automatically on every pipeline execution after stage 7 (flashcards)

## Self-Check: PASSED

Files modified:
- FOUND: backend/app/pipeline/signals.py
- FOUND: backend/app/pipeline/pipeline.py
- FOUND: backend/tests/test_signals.py

Commits:
- FOUND: 9a3ace6 (feat(04-03): implement run_signals() struggle signal detection)
- FOUND: ead4f3e (feat(04-03): wire pipeline.py stage 8 to call run_signals)

Verification:
- pytest tests/test_signals.py: 9 passed, 0 failed, exit 0
- pipeline.py contains `from app.pipeline.signals import run_signals` at line 236
- pipeline.py parses without SyntaxError

---
*Phase: 04-flashcards-struggle-quiz*
*Completed: 2026-04-25*
