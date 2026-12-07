---
id: ARC-068
title: Refresh uv.lock to clear open Dependabot alerts
status: Done
assignee:
  - '@claude'
created_date: '2026-12-07T16:40:23Z'
updated_date: '2026-12-07T16:40:49Z'
labels: []
dependencies: []
priority: high
type: task
ordinal: 57000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
GitHub reports open Dependabot alerts on the default branch (1 critical, 9 high, 9 moderate advisories), all in uv.lock: PyJWT, virtualenv, urllib3, filelock, cryptography, certifi, mcp and black. Every fix lies inside the existing pyproject ranges, so a lockfile refresh (`uv lock --upgrade`) clears them without changing any pin.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 uv.lock is refreshed with uv lock --upgrade and pyproject.toml is unchanged
- [x] #2 Every open Dependabot alert's vulnerable range excludes the newly locked version of its package
- [x] #3 ruff check/format, the full suite on Python 3.11-3.13 (DeprecationWarnings as errors) and the stdio smoke test pass
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-07: uv lock --upgrade moved 42 packages, pyproject.toml untouched (pyArchimate stays 2.5.0). Security-relevant: pyjwt 2.13.0->2.15.1, virtualenv 21.7.0->21.16.0, urllib3 2.7.0->2.8.0, filelock 3.32.0->4.3.3, cryptography 49.0.0->51.0.1, certifi ->2026.11.20, mcp 1.28.1->1.30.0, black 26.5.1->26.12.0. Also ruff 0.16.0->0.17.6, pydantic 2.13.4->2.14.4, starlette 1.3.1->1.10.0.
Checked all 84 open alerts from the Dependabot API (uv.lock only) against the new versions with packaging.SpecifierSet: none still in range. GHSA-gvp8-978c-rx2q (PyJWT, no patched version listed) covers <=2.13.0 only.
ruff 0.17.6 check + format clean with no config change. 237/237 on 3.11, 3.12, 3.13 with -W error::DeprecationWarning; stdio smoke test passes (46 tools).
No CHANGELOG entry: no pin changed, and uvx installs resolve fresh versions anyway.

Committed 3f33797 on branch deps/lock-refresh-2026-12; PR #4 (base main).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Refreshed uv.lock (uv lock --upgrade, pyproject unchanged) to clear every open Dependabot alert: PyJWT 2.15.1, virtualenv 21.16.0, urllib3 2.8.0, filelock 4.3.3, cryptography 51.0.1, mcp 1.30.0, black 26.12.0 and others. Verified each of the 84 open alerts now falls outside its vulnerable range; ruff 0.17.6 clean; 237/237 on Python 3.11-3.13 with DeprecationWarnings as errors; stdio smoke test passes. Upstream Dependabot PRs #4-#6 on byrondelgado/mcp-archimate are subsumed by this refresh.
<!-- SECTION:FINAL_SUMMARY:END -->
