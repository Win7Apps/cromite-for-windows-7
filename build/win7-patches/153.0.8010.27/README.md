# Windows 7 compat patches (base 153.0.8010.27)

Imported from <https://github.com/e3kskoy7wqk/Chromium-for-windows-7-REWORK>
(directory `chromium-153.0.8010.27`, imported 2026-10-20).

- 335 `.diff` files (`<order>-<subject-slug>.diff`, renamed 2026-12-15 from
  `<upstream-hash>.diff`; full hash mapping in `INDEX.md`/`INDEX.tsv`, original
  order preserved in the untouched `commit_hashes.txt`) +
  `<order>-<subject-slug>.commit.txt` messages.
- Apply order: `build/win7_patches_list.txt` (= reverse of `commit_hashes.txt`:
  newest upstream removal reverted first, oldest last, then `334-rust01.diff`,
  `335-rust02.diff`). The leading number is the apply order.
- `cdm_module.cc_corrected.diff` was intentionally **skipped** (cromite does not
  ship Widevine, the patch would be inert).
- Applied by `scripts/04b-apply-win7-patches.sh` after the cromite patchset
  (`04-apply-patches.sh`), before `gn gen`. Enabled with `WITH_WIN7=1`.
- `overrides/skip/<stem>` (empty file, same stem as the `.diff`) drops it from
  all phases:
  XP/Vista-only code, dead WP-capable paths and revert entries made obsolete by
  cromite's newer libraries. Full list + rationale in `overrides/skip/README.md`.
- `overrides/base27/<stem>.patch` / `overrides/deps/<stem>.patch` replaces
  `<stem>.diff` when the original does not apply on 153.0.8010.37 (context
  drift + cromite conflicts); the replacement is applied by the same phase as
  the original.
- Expected run summary (2026-10-20 optimization): 335/335 performed, 50 skipped,
  35 `[WIN7]` commits.
- `installer/chrome-win7.nsi` (+ `chrome.ico` extracted from `chrome.exe`) builds
  the per-machine NSIS setup `artifacts/chrome-win7-setup.exe` via
  `scripts/10-installer.sh`; it installs the `artifacts/chrome-win/` payload
  (output of `09-package.sh`).

## Applying after the rename (04b)

`scripts/04b-apply-win7-patches.sh` (build machine, not in this repo) must key
off the new names: iterate `build/win7_patches_list.txt` entries as literal
filenames, look up `overrides/skip/<stem>`, `overrides/{base27,deps}/<stem>.patch`
and `<stem>.commit.txt` by stem (filename without `.diff`), instead of
constructing `<upstream-hash>.diff`. `INDEX.tsv` columns
`order/file/upstream_commit/status/subject` give the old-hash mapping when
migrating the script.
