# CLAUDE.md

This repository stores the latest count-of-record long conformance rerun outputs for `Conquest-of-AzerothCore/azerothcore-wotlk-coa` (`conformance.py rerun --records records.json`).

## Repository conventions

- Keep only the latest count-of-record compare output per `<class_name>/<generation>` under `records/<class_name>-<generation>/`.
- `records.json` must map `<class_name>/<generation>` keys to relative `records/<class_name>-<generation>` paths.
- Never edit `verdicts.json` files; copy compare outputs byte-for-byte.
- Forbidden files inside `records/`:
  - `.short-rerun` and `screen.md` (short-rerun outputs are refused by `rerun.check_records`)
  - anything from `confirm/compare/` (refused by `rerun.check_records`)
  - `impact.md` (diffs against a previous run, not part of the record itself)
- Preserve `* -text` and `records/** -text` in `.gitattributes` so binary files and copied compare outputs (including CR bytes in raw DBC tooltip text inside `alerts.tsv`) are never altered by EOL normalization.
- Write all repository files, docs, commits, and PR text in English. Use Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`). Never include `Claude-Session` trailers or session URLs in commit messages.

## Validation before committing

1. Validate `records.json` against CoA's `rerun.py`:

```sh
python3 -c '
import sys, pathlib
sys.path.insert(0, "/path/to/azerothcore-wotlk-coa/apps/coa-gameplay-test/conformance")
import rerun
checked = rerun.check_records(rerun.load_records(pathlib.Path("records.json")))
print("OK:", len(checked), sorted(checked))
'
```

2. Check that no forbidden files exist:

```sh
find records -type f \( -name 'impact.md' -o -name '.short-rerun' -o -name 'screen.md' \)
```

3. Regenerate and verify checksums:

```sh
LC_ALL=C find records.json records -type f | sort | xargs sha256sum > SHA256SUMS
sha256sum -c SHA256SUMS
```

4. Update `README.md` (coverage table and caveats) and `CHANGELOG.md` in the same commit.
