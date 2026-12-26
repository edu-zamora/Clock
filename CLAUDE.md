# Time

Time is Edu's fork of BlackyHawky's Clock (the `upstream` remote), built to replace the other
time apps on Edu's phone. It stays a fork kept close to Clock;
[docs/adr/0001-stay-a-fork-of-clock.md](docs/adr/0001-stay-a-fork-of-clock.md) says why, and when
that changes.

## Working with Clock

- Merge `upstream/main` into `main` before starting a feature, and at least every two weeks.
  `main` is published, so it takes merges; feature branches rebase onto `main`.
- Each new feature lives in a package of its own (`com.best.deskclock.<feature>`). Its edits to
  Clock's own files are the few lines that hook it in: the tab list, a settings entry, the
  manifest.
- A feature is **upstreamable** when it is general (useful to Clock's users, not only Edu) and it
  touches code Clock changes often; the single-timer screen is one. Every other feature is
  **fork-only**, Tempo and Countdowns among them, and is built for Edu alone: English only, no
  setting for each choice.
- Before building an upstreamable feature, ask Edu whether to open an issue on Clock, so the
  maintainer can agree first. Opening it is Edu's call.
- An upstream pull request starts from a branch cut from `upstream/main`, so it carries only the
  feature, none of Time's own commits (the rename, this file, `docs/adr/`).
