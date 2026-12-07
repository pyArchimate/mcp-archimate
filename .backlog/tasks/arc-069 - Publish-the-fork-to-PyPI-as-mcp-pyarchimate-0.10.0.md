---
id: ARC-069
title: Publish the fork to PyPI as mcp-pyarchimate 0.10.0
status: Done
assignee:
  - '@claude'
created_date: '2026-12-07T16:50:56Z'
updated_date: '2026-12-07T16:54:47Z'
labels: []
dependencies: []
priority: high
type: task
ordinal: 58000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Upstream byrondelgado/mcp-archimate does not merge PRs (#8-#10 open), and its PyPI package mcp-archimate stops at 0.8.0. Release this maintained fork under its own PyPI name, mcp-pyarchimate, as 0.10.0. GPL-3.0-or-later permits redistribution of a modified version; the release must keep the license and the original copyright, state prominently that it is a modified fork and of what (GPL-3.0 section 5a), keep the original author credited, and not present the package as upstream's. The import module pyarchimate_mcp_server keeps its name to stay diffable with upstream. The GitHub repository name is unchanged. Publishing itself (PyPI pending publishers, the tag) is a separate, owner-only step.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 pyproject.toml distribution name and console script are mcp-pyarchimate; the module stays pyarchimate_mcp_server
- [x] #2 The server advertises the name mcp-pyarchimate in its MCP initialization, covered by test_server_identity
- [x] #3 LICENSE is unchanged; NOTICE keeps Byron Delgado's copyright, adds the fork maintainer's copyright for modifications, and states the fork origin and date
- [x] #4 README states at the top that this is a maintained fork of byrondelgado/mcp-archimate under a new PyPI name, credits the original author, and every install/config snippet uses mcp-pyarchimate
- [x] #5 Release and CI workflows, the smoke test, CONTRIBUTING (trusted publisher setup), SECURITY, USER_GUIDE, CLAUDE.md and .codex/config.toml use the new package and command name
- [x] #6 __version__ is 0.10.0 and CHANGELOG has a dated 0.10.0 section covering the rename, the pyArchimate 2.5 upgrade and the lock refresh
- [x] #7 A decision record explains the fork and the naming choices
- [x] #8 ruff, the full suite on 3.11-3.13, sdist hygiene, and the smoke test against a freshly built wheel pass
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-07. Fork base verified: parent of the first fork commit (835f47d) is upstream main 6849b90, __version__ 0.8.0; no v0.9.0 tag exists, so 0.9.0 was never published.
Rename was mechanical except where `mcp-archimate` is the GitHub repo name (URLs, `cd mcp-archimate`, `/path/to/mcp-archimate`, CONTRIBUTING history and the trusted-publisher repo field), which stay.
Authorship: a name-only entry in `authors` lands in core-metadata `Author` while the emailed one goes to `Author-email`, so PyPI would have shown the maintainer as "Author". Byron Delgado stays sole author; Xavier Mayeur is listed only under `maintainers` (no email published). NOTICE carries both copyrights.
CONTRIBUTING one-time setup rewritten: it said "already done", which is false for the new project name. Note: a pending publisher does NOT reserve a PyPI name; the first upload does.
Verified: ruff clean; 237/237 on 3.11-3.13 (-W error::DeprecationWarning); uv build --no-sources gives mcp_pyarchimate-0.10.0 wheel+sdist, sdist hygiene clean (239 KB); wheel installs into a clean venv, exposes only `mcp-pyarchimate`, smoke test 46 tools; METADATA Name mcp-pyarchimate, Author-email Byron Delgado, Maintainer Xavier Mayeur, LICENSE and NOTICE shipped; check_release_version.py v0.10.0 passes.

Committed 2dc0bd9 on branch release/mcp-pyarchimate-0.10.0; PR #6 (base main).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Prepared the first PyPI release of this fork as mcp-pyarchimate 0.10.0: distribution, console script and MCP server name renamed; module pyarchimate_mcp_server and the GitHub repo name kept (decision-018). License and fairness: LICENSE unchanged, NOTICE keeps Byron Delgado's copyright and adds a dated fork statement plus the maintainer's copyright for modifications; Byron stays sole author in package metadata; README (also the PyPI page) opens with the fork notice, disclaims endorsement and credits him; CHANGELOG 0.10.0 explains the rename and that 0.9.0 was never published. Docs, workflows, smoke test and CONTRIBUTING trusted-publisher setup updated. Verified by tests, build, sdist hygiene and a smoke test of the built wheel. Not done here (owner-only): PyPI/TestPyPI pending publishers, the v0.10.0 tag.
<!-- SECTION:FINAL_SUMMARY:END -->
