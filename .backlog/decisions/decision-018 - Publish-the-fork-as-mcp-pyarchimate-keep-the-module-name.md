---
updated_date: '2026-12-07T16:53:34Z'
id: decision-018
title: Publish the fork as mcp-pyarchimate, keep the module name
date: '2026-12-07T16:52:39Z'
status: accepted
---
## Context

<!-- SECTION:CONTEXT:BEGIN -->
This repository forked byrondelgado/mcp-archimate on 2026-12-02, from upstream main at version 0.8.0 (commit 6849b90), to upgrade it to pyArchimate 2.3 and later. Those changes were offered upstream as pull requests (#8, #9, #10) and have not been merged. Upstream owns the PyPI project `mcp-archimate`, which stays at 0.8.0, and this repository cannot and must not publish to it. 0.9.0 was prepared here but never published.

The project is GPL-3.0-or-later, so a modified version may be redistributed, on conditions: the license and the original copyright stay, the modified work carries prominent notice that it was modified and when (GPL-3.0 section 5a), and the source remains available. Beyond the license, the fork must not be presentable as the original or as endorsed by its author.
<!-- SECTION:CONTEXT:END -->

## Decision

<!-- SECTION:DECISION:BEGIN -->
Publish to PyPI as **`mcp-pyarchimate`**, starting at **0.10.0** (above upstream's 0.8.0 and the unpublished 0.9.0).

- The distribution, the console script (`uvx mcp-pyarchimate`) and the name the server reports in MCP initialization are all `mcp-pyarchimate`, so a client never shows the fork under upstream's name.
- The import module stays **`pyarchimate_mcp_server`**. Renaming it would touch every file and make upstream changes hard to apply if upstream becomes active again. The cost is that the two distributions cannot share one Python environment; `uvx` isolates each tool, and the README and USER_GUIDE say so.
- The GitHub repository keeps its name, `pyArchimate/mcp-archimate`; GitHub URLs and checkout paths are not renamed.
- Fairness and license: LICENSE unchanged; NOTICE keeps Byron Delgado's copyright, adds the fork maintainer's copyright for modifications since 2026-12-02, and states what was forked, from where and when; `pyproject.toml` keeps Byron Delgado as the sole author and lists the fork maintainer under `maintainers` only (a name-only entry in `authors` would land in the core-metadata `Author` field and PyPI would show the maintainer as the author); the README opens with the fork statement (also the PyPI page), says the package is not endorsed by the original author, and credits him; the CHANGELOG records every change since the fork.
<!-- SECTION:DECISION:END -->

## Consequences

<!-- SECTION:CONSEQUENCES:BEGIN -->
- Users of `mcp-archimate` must change one word in their client configuration to switch. Nothing switches them silently.
- Publishing needs new Trusted Publishers on PyPI and TestPyPI for project `mcp-pyarchimate` (repo `mcp-archimate`, workflow `release.yml`); see CONTRIBUTING. A pending publisher does not reserve the name; the first upload does.
- If upstream later merges the fork's pull requests, the two packages can be reconciled; the shared module name keeps that cheap.
- Installing both distributions into one environment makes them overwrite each other's module files. This is documented, not prevented.
<!-- SECTION:CONSEQUENCES:END -->

## Alternatives

<!-- SECTION:ALTERNATIVES:BEGIN -->
- **Keep publishing as `mcp-archimate`.** Impossible without upstream's PyPI rights, and would present the fork as the original.
- **Also rename the module (e.g. `mcp_pyarchimate`).** Removes the one-environment clash, at the cost of a repository-wide rename and of easy exchange with upstream. Rejected for now; revisit if the fork diverges for good.
- **`pyarchimate-mcp`.** Free on PyPI too, but `mcp-pyarchimate` keeps the `mcp-` prefix of the original, so users can still find it next to it.
<!-- SECTION:ALTERNATIVES:END -->

