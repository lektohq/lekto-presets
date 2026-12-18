# CLAUDE.md

lekto-presets holds the presets of Lekto DMS (`lektohq/lekto`): ready-made setup as YAML, under
CC0 1.0. Lekto lists them when one imports; nothing here is code.

## Knowledge

The knowledge lives in the private vault `lektohq/lekto-knowledge`, checked out beside this
repository at `../lekto-knowledge` and linked as `.knowledge/` (lekto's
`.devcontainer/siblings.sh` clones and links it; by hand: clone it there and
`ln -s ../lekto-knowledge .knowledge`). Read `.knowledge/INDEX.md` first, then the notes the task
needs and the `process/` notes it touches; the plan is `.knowledge/plans/presets.md`. Commit and
push every change to the vault straight to its `main`.

Each piece of knowledge has one home (`.knowledge/process/one-home-per-knowledge.md`):

| Where | For | Content |
| --- | --- | --- |
| `README.md` | users and contributors | what a preset is; its layout, format and how to contribute |
| `docs/` of `lektohq/lekto` | users of Lekto | how the import and the export work |
| `.knowledge/` | the maintainer and Claude | why, who and when: decisions, plans, open points, process, history |

Why, who and when stand in the vault only, nowhere in this repository.

## Rules

- Plan first and wait for approval, then build in the chat; ask when a decision is missing
  (`.knowledge/process/plan-first.md`, `.knowledge/process/build-in-chat.md`).
- Push, open a pull request or merge only when asked; merge as a squash with green CI
  (`.knowledge/process/push-and-merge.md`). Every preset is read before it is merged.
- This repository is public: no real data, only generic names
  (`.knowledge/process/public-repo-hygiene.md`); `README.md` says what never goes into a preset.
- A preset follows `README.md`: its path, its format, a short `description`. A change to the
  format starts in Lekto, whose `lekto presets check` decides what is valid.
- Chat in German; a preset in the language of its folder; commits, pull requests and `README.md`
  in English (`.knowledge/process/language.md`).
- Small, separate commits. Keep answers short.

## Checks

Before every commit, from this folder, with Lekto checked out beside it (the CI runs the same
with Lekto's `main`):

```sh
uv run --project ../lekto/backend lekto presets check .
```

## Layout

| Path | Content |
| --- | --- |
| `document-types/`, `fields/`, `tags/`, `rules/`, `lenses/`, `webhooks/` | the presets, `<kind>/<language>/<name>.yaml` ([README.md](README.md)) |
| `.github/` | the workflow of the check |
