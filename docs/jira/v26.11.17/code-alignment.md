# code-alignment — mfact v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/mfact`
- Branch at generation: main
- HEAD: ed81f3c341c46eb6f7e9b131af418d2e20ba775c
- Tracked files: 9337
- Tracked docs markdown: 8

## Build manifests (tracked at the commit above)
- `justfile`
- `ggen.toml`
- `CLAUDE.md`
- `AGENTS.md`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 31
- `.chatmangpt`: 1
- `.devcontainer`: 2
- `.docker`: 3
- `.ggen-v2`: 2
- `.github`: 65
- `.mfact`: 2
- `.tactic-search`: 1
- `.vscode`: 5
- `Archive`: 87
- `Cache`: 7
- `Counterexamples`: 29
- `DownstreamTest`: 4
- `Mathlib`: 8179
- `MathlibTest`: 382
- `dist`: 5
- `docs`: 15
- `mfact`: 13
- `ontology`: 1
- `packs`: 63
- `paper`: 32
- `papers`: 11
- `procint`: 160
- `pylab`: 59
- `release`: 18
- `research`: 3
- `research-papers`: 17
- `rslab`: 24
- `scripts`: 89
- `templates`: 1
- `thesis`: 12
- `verification`: 6
- `widget`: 8

## Prior doc waves
- none

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/mfact
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
