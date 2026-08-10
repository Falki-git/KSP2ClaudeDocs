# Per-repo branch models

Exact branch names for each repo under `E:\GitHub\KSP2\`. `CLAUDE.md` carries the general rule —
consult this only when you need the literal names, and **always confirm against `git branch -a`**,
which is authoritative if the two disagree.

| Repo | Released | Development | Frozen pre-Redux archive |
|------|----------|-------------|--------------------------|
| `CustomizableUIRedux` | `redux/master` | `redux/development` | `master` ⚠ also the GitHub default branch |
| `KerbalkindRedux` | `redux/master` | `redux/development` | `master` |
| `MicroEngineerRedux` | `redux/master` | `redux/development` | `master` |
| `OrbitalSurveyRedux` | `redux/master` | `redux/development` | `master` |
| `SkipSplashScreenRedux` | `redux/master` | `redux/development` | `master` |
| `SASExtendedRedux` | `main` | `development` | `pre-redux` |
| `ShowKSP2EventsRedux` | *not a git repository* | — | — |
| `WASDForVABRedux` | *not a git repository* | — | — |

Notes:

- **`CustomizableUIRedux`**: `master` — the frozen archive — is the repo's GitHub default branch,
  so `gh pr create` and `git push` defaults point at the wrong place. Always name the base branch
  explicitly there.
- `MicroEngineerRedux` also has an `upstream` remote (`upstream/main`) separate from `origin`.
- A folder ending `- CopyYYYYMMDD…` is a frozen pre-upgrade snapshot the user took by hand. Treat
  it as read-only reference; it inherits its parent repo's row.
- Last verified 2026-08-10.
