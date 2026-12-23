# scripts

Python utilities for looking after many local repositories. The README has the command list.

## Boundaries

- Python standard library only.
- `bin/*` are thin launchers. The code is in `repo_ops*.py`: `base` for repository discovery and shared helpers, `checks`, `analysis`, `mutation` for local changes, `remote` for GitHub.
- Every command uses the same discovery and `--scope`, `--root`, `--include` and `--exclude` options.
- Anything that changes files, branches or GitHub previews by default and needs `--apply`. Uncommitted work is never touched.
- Missing evidence is not green: no required checks or a different head blocks `pr-accept` and `merge-green`.
- Analysis and policy belong to `coding-tooling` and `coding-agent-conventions`. Call them, do not copy them.

## Checks

`python -m unittest discover -s tests -v`. The workflow also compiles every module; add a new one to its list.
