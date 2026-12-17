# Cromite patches

328 patch files, applied in the order given by
[`../cromite_patches_list.txt`](../cromite_patches_list.txt) (the filename
alphabetical order is **not** the apply order). Apply with
`tools/apply-all-patch.sh` (protocol details in
[`../../docs/HOW_TO_BUILD.md`](../../docs/HOW_TO_BUILD.md)).

## Naming convention

Upstream Cromite style: hyphen-separated, first word capitalised, proper
nouns and acronyms kept capitalised (`API`, `URL`, `NTP`, `DNS`, `WebRTC`,
`JavaScript`, `DoH`, ...), remaining words lowercase — e.g.
`Disable-NTP-remote-suggestions-by-default.patch`. Prefixes mark scope:

- `Windows-` — Windows-only behaviour changes
- `Temporary-` — temporary/WIP workarounds (remove once upstream fixes land)
- `Ungoogled-Chromium-`, `Eyeo-133.0.6943.49-` — imported patchsets (origin
  and upstream version kept in the name for rebase traceability)
- `Disable-`/`Add-`/`Remove-`/`Enable-`/... — the patch's main action

## Renaming a patch

1. `git mv build/patches/<old> build/patches/<new>` (content unchanged).
2. Update the entry in `../cromite_patches_list.txt` (keep its position —
   apply order must not change) and any references in `docs/`, `.github/`,
   `tools/`.
3. Regenerate the patch list doc:
   `bash tools/extract-all-patch-data.sh build/patches`
   (writes `docs/PATCHES.md`).

The `FILE:<name>` trailer is generated from the filename at apply time
(`tools/create-from-patch.sh`) and stripped on export
(`tools/export-single-patch.sh`), so no in-file edit is needed.
