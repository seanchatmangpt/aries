# code-alignment — aries v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/aries`
- Branch at generation: master
- HEAD: 556d95274d2aca757c96ab660fe379ed497e3be0
- Tracked files: 1773
- Tracked docs markdown: 5

## Build manifests (tracked at the commit above)
- `Cargo.toml`
- `pyproject.toml`
- `justfile`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 13
- `.github`: 2
- `aries_fzn`: 244
- `bench`: 13
- `ci`: 9
- `doc`: 16
- `docs`: 5
- `examples`: 683
- `paas`: 11
- `planning`: 638
- `solver`: 125
- `utils`: 14

## Prior doc waves
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/aries
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
