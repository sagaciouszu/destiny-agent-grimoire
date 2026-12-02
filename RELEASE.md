# v0.42.7 - Wiki single source and agent CI parity gates

**2026-12-02**

The grimoire wiki moved to a single authored source in docs/wiki/, generated to
the GitHub wiki clone and the site /wiki/ section. The phantom sync-agents.sh
command in build docs was replaced with the real clone loop. Agent CI now runs
the per-repo shared-helpers parity guard instead of the workspace-wide sync
script, turning all 12 agent repos green.

## What's Changed

- Wiki single source: docs/wiki/ is now the one authored home for the 14-page
  grimoire wiki; GitHub wiki and site wiki-src are generated from it via
  sync-wiki.sh and site sync-wiki.py.
- Docs fix: the phantom `bash scripts/sync-agents.sh --clone` command in
  Easy.md, Expert.md, and the site build page was replaced with a real clone
  loop over series/agents.json.
- Agent CI fix: the Shared test sync step in all 12 agent CI configs was
  corrected from a missing file to the per-repo guard
  `bash tests/shared-helpers-test.sh` (shared-helpers-test.sh already a
  master-audit suite). The canonical CI template in tests/agent-helpers/ci.yml
  and its README document the split between the workspace pusher
  (scripts/sync-shared-tests.sh) and the per-repo guard.
- All agent repos now pass CI; site check passes 85 pages with wiki sync.

## Verification

- Master audit 19/19 suites pass (0 failed, 0 skipped)
- docs-consistency 11/11
- readme-quality 12/12 agent READMEs
- docs-audit 736 commands resolve
- conformance 634 files
- wiki sync 14 pages OK
- agent CI 12/12 green
- site check 85 pages pass

## Asset

grimoire.db (schema 1.13.0) and SHA256SUMS published via release-assets workflow.