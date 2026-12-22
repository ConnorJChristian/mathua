@AGENTS.md

## Fork rules
- Work on `ma-econ`. AGENTS.md and `data/` belong to upstream: don't edit them. Fork rules go here.
- Original content goes in `modules/`. Anything from my books, notes or Anki goes in `modules-local/`; never commit it.
- Keep one concept graph: link prerequisites across modules, don't wall them off.
- After `make local`, run `go run ./scripts/merge_concepts` and restore the generated graph files before committing.
- See FORK.md for modules, imports and courses.

## Testing
- Run tests for what you changed once, then `go test ./...` and `npm test` (in `web/next-app`) once at the end.
- Run `go run scripts/validate_graph.go` after concept or course edits.
- Run `make e2e` only if a route, button label or component location changed.
- No benchmarks or repeat runs of passing tests unless asked.
- Upstream merges and migrations: check as much as needed.

## Scope
- Do what I asked. List other problems at the end.
