# Agent conventions

- DSH plugin facts come from the installed version, not memory: load the
  `dsh-doc` skill before authoring, reviewing, or debugging bundles. Confirm
  Service methods and Events through `cordis_inspect`.
- Bundles stay dependency-free unless a dependency is unavoidable; configuration
  is validated inline in `apply` when no `Config` schema is declared.
- Tool names follow the fleet dialect already owned elsewhere (e.g. Hermes'
  `a2a_*` verbs); do not invent parallel vocabularies for the same concern.
- `node test.mjs` runs the protocol self-checks; run it before pushing. Node
  20+.
- Commits: plain-English imperative title, `Signed-off-by`, Automata co-author
  per org convention; land via PR, never direct to main.
