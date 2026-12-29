# homebrew-pagola

Homebrew tap for [Pagola](https://github.com/maulanashalihin/pagola-pdf)
(HTML templates + JSON data → print-ready PDFs) and its pinned
[blood-browser](https://github.com/context-dot-dev/blood-browser) engine.

```bash
brew tap maulanashalihin/pagola
brew install pagola        # pulls in blood-browser 0.1.12 automatically
pagola doctor              # engine check + smoke render
brew upgrade pagola        # Homebrew manages updates (not `pagola update`)
```

Formulas install the official GitHub release artifacts (SHA-256 verified
by Homebrew against the digests in each formula):

- `pagola` — the native CLI plus `templates/`, `examples/`, `references/`
  and `gallery/` under `$(brew --prefix)/share/pagola`. macOS: Apple
  Silicon only (no darwin-x64 release asset yet); Linux: x64/arm64.
- `blood-browser` — the pinned 0.1.12 engine binary, a `pagola` dependency.
  Pagola finds it on `PATH`; override with `BLOOD_BROWSER_BIN` or `--engine`.

The canonical formula sources live in the pagola-pdf repo under
`homebrew/Formula/`; this tap carries copies for `brew tap`. To bump a
formula to a new upstream release: update `version`, every platform
`url`, and every `sha256` (release asset digests:
`gh release view <tag> --repo <owner/repo> --json assets --jq '.assets[] | "\(.name) \(.digest)"'`).

Notes:

- The `pagola` formula wraps the binary with `PAGOLA_TEMPLATES` pointing at
  the keg share because the 0.12.0 binary predates executable-relative
  template discovery. The wrapper is harmless for later releases and can
  be dropped once the formula tracks a release that includes it.
- For agents: after `brew install pagola`, register the skill from
  `$(brew --prefix)/share/pagola` (SKILL.md step 4 in the pagola-pdf repo).

License: MIT (both formulas install MIT-licensed upstream artifacts).
