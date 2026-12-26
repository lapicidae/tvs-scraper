# AGENTS.md

Repository guidelines, invariants, and pitfalls for `lapicidae/tvs-scraper`.

## Core Rules

- **KISS & DRY:** Keep changes minimal, idiomatic, and free of duplication. Edit existing files directly; do not introduce unnecessary helper scripts or wrappers.
- **Stay in scope:** Only read and modify files inside this repository, and restrict edits strictly to what was requested. Do not refactor, reformat, clean up, delete, or revert unrelated files, untracked files (e.g. local `test.sh`, `*.bak`), or untouched lines unless explicitly asked.
- **Decision making:** Prioritize consistency with the existing architecture. If a change deviates significantly or requires adjustments beyond the original scope, ask for clarification and approval first.
- **Workflow:** For non-trivial or multi-file changes, present a short plan for review and wait for approval before modifying files.
- **Language & commits:** Write code, comments, PyDoc docstrings, `README.md`, and single-line commit messages (Conventional Commits, imperative mood, <= 72 chars, no trailing period) in English. Keep German documentation (`README.de.md`, `contrib/vdr-epg-daemon/README.de.md`) in sync when English docs change.
- **Verify changes:** Always run the relevant checks from _Validation & Local Testing_ after modifying Python, Bash, XML/XSLT, or workflow files.

## Repository Layout & Sync

- **Layout:** `tvs-scraper` (standalone extensionless Python 3.11+ CLI scraper), `ruff.toml` (Ruff target-version config), `README.md` / `README.de.md` (main documentation), `contrib/vdr-epg-daemon/run-tvs-scraper` (extensionless `epgd` wrapper script), `contrib/vdr-epg-daemon/config/` (`run-tvs-scraper.conf.example`, `xmltv.xsl`, `xmltv-category.xml`), `contrib/vdr-epg-daemon/README.md` / `README.de.md`, `.github/workflows/ci.yml` (validation workflow), `.github/workflows/release.yml` (versioning and release workflow).
- **Sync:** When adding, renaming, or changing CLI flags, defaults, config variables, or XMLTV/XSLT fields, keep `tvs-scraper`, `contrib/vdr-epg-daemon/run-tvs-scraper`, `contrib/vdr-epg-daemon/config/*`, and both English and German READMEs in sync.
- **Versioning & releases:** `__version__: str = "..."` in `tvs-scraper` is the single source of truth for releases (pre-releases include a `-` suffix, e.g. `1.6.0-rc.1`). Pushing a `__version__` change to `main` automatically triggers `.github/workflows/release.yml` to create the `v<version>` Git tag, release tarball, changelog, and GitHub Release.

## Python Style & PyDoc

File: `tvs-scraper` (`#!/usr/bin/env python3`, Python 3.11+ / Debian 12 LTS, standalone single-file script)

- **Consistent PyDoc (mandatory):** Document every module, class, method, and function (including private `_helper` functions) using triple-quoted docstrings in English following the existing reST/Sphinx PyDoc format:
  ```python
  """
  Short summary describing what the callable does.

  :param text: Description of the parameter.
  :type text: Optional[str]
  :returns: Description of the return value.
  :rtype: Optional[str]
  :raises ValueError: Condition under which the exception is raised.
  """
  ```
  Always update docstrings alongside signature or behavior changes; never leave undocumented or stale functions.
- **Type hints & constants:** Maintain Python 3.11+-compatible built-in type annotations (`list`, `dict`, `tuple`, `X | None`, `typing.Any`, `typing.ClassVar`) on function signatures and module-level `UPPER_SNAKE_CASE` constants.
- **XML safety & concurrency:** Sanitize all XMLTV text content via `_sanitize_xml_string` before emitting XML. Preserve `portalocker` file locking and thread-safe rate limiting/caching (`threading.Lock` / `threading.Semaphore`) in `TvsLeanScraper`.
- **Dependencies:** Stick to `requests`, `lxml`, `cssselect`, `portalocker`, `platformdirs`, and the Python 3.11+ standard library unless explicitly approved.

## XMLTV & XSLT Mapping

Files: `contrib/vdr-epg-daemon/config/xmltv.xsl`, `contrib/vdr-epg-daemon/config/xmltv-category.xml`

- **XSLT 1.0 compliance:** Keep `xmltv.xsl` strictly **XSLT 1.0** compliant (`libxslt` / `vdr-epg-daemon`); do not use XSLT 2.0/3.0 functions or features.
- **Category lookup & schema:** Preserve the `document('xmltv-category.xml')` lookup, valid XML syntax, and the `eventid` (`substring(@start, 1, 14)`) and XMLTV attribute conventions.

## Bash Script Style

Reference file: `contrib/vdr-epg-daemon/run-tvs-scraper`

- Follow the **Google Shell Style Guide** **without `main()`**, with all comments and docblocks in English.
- Keep `set -euo pipefail`, `[[ ... ]]`, `"${var}"` quoting, `local` variables, and Bash arrays (`extraArgs`, `extraScriptArgs`) instead of `eval` or unquoted strings.
- Prefer explicit `if ...; then ...; fi` over `&&`/`||` control-flow chaining under `set -e`.
- Indent with tabs and end files with the standard modelines:
  ```bash
  # vim: ts=4 sw=4 noet:
  # kate: space-indent off; indent-width 4; mixed-indent off;
  ```

## Validation & Local Testing

Run applicable checks before finishing:

```bash
# Python scraper syntax check and linting
python3 -m py_compile tvs-scraper
ruff check tvs-scraper

# Shell wrapper syntax and linting
bash -n contrib/vdr-epg-daemon/run-tvs-scraper
shellcheck -S warning contrib/vdr-epg-daemon/run-tvs-scraper

# XML / XSLT well-formedness (xmllint or Python lxml fallback)
xmllint --noout contrib/vdr-epg-daemon/config/xmltv-category.xml contrib/vdr-epg-daemon/config/xmltv.xsl
python3 -c "import lxml.etree as et; [et.parse(f) for f in ('contrib/vdr-epg-daemon/config/xmltv-category.xml', 'contrib/vdr-epg-daemon/config/xmltv.xsl')]"

# GitHub Workflows syntax
python3 -c "import glob, yaml; [yaml.safe_load(open(f)) for f in glob.glob('.github/workflows/*.yml')]"
```
