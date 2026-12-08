---
autonomy: auto
ci: wait
---

# Agenda rtk

Let the weekly drafts run accept the `rtk`-prefixed form of the three `linkedin` commands
its tool grant allows, so the run stops being denied when the model follows the global
instruction to prefix every command with `rtk`.

## Why

The global `~/CLAUDE.md` tells every session to prefix shell commands with `rtk`. The
weekly run (`claude -p /linkedin-rascunhos --permission-mode dontAsk`) allows only the bare
`uv run linkedin coletar|fila|checar` forms, so when the model obeys the prefix rule the
Bash call is denied and the run ends with no drafts — intermittently, and with exit 0.
Done means the installed unit allows both forms and a run writes drafts.

## Paths

- `scripts/instalar-agenda.sh`
- `specs/post-drafts/design.md`

## References

- `specs/post-drafts/` — the weekly run's tool grant is described in its design
- `docs/adr/0002-claude-code-headless-as-the-writer.md` — the headless run being fixed

## Out of scope

- Making the service fail when the run writes no drafts; it still exits 0.
- Filling `termos_proibidos` and `dominios_internos` in the personal `config.toml`.

## Tasks

- [x] 1.1 (Unit) Allow the `rtk`-prefixed forms of the three `linkedin` commands in the weekly run's tool grant
- [x] 1.2 (Unit) Note in the post-drafts design why the grant carries both forms
  _Depends 1.1_

## Done when

- `uv run pytest` and `uv run ruff check . && uv run ruff format --check .` pass.
- `scc validate` exits 0.
- The reinstalled `linkedin-rascunhos.service` lists both forms, and a manual run writes at least one draft or states why no draft was written for a reason other than a denied Bash call.
