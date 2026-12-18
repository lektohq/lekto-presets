# Lekto presets

Ready-made setup for [Lekto](https://github.com/lektohq/lekto), the self-hosted document
management system: document types with their fields and type groups, tags, rules, lenses and
webhook templates, as YAML.

Lekto lists the presets of this repository when you import. You see what a preset would make and
what it would change, assign what it names, and import a copy. Nothing stays linked: a preset is
a copy, not a plugin. You can also paste a preset of your own.

## Layout

Each preset is a file `<kind>/<language>/<name>.yaml`:

| Folder | A preset about |
| --- | --- |
| `document-types` | a document type, with its type groups and fields |
| `fields` | a field |
| `tags` | a document tag, a contact group, a type group or a topic |
| `rules` | a rule |
| `lenses` | a lens, a saved view of the documents |
| `webhooks` | a webhook template: no URL, no secret |

- **Language**: `de` or `en`, as the web UI. Names and descriptions are in that language.
- **Name**: the name of the thing in lower case, words joined by hyphens (`rechnung.yaml`,
  `open-invoices.yaml`).
- A file is about the first thing of its folder's kind in it. It holds everything that thing
  names that a preset can hold: the type of a lens, the tags of a rule. Two presets may both hold
  a thing; an import takes it once and joins its sets of names (the types, required types and
  choices of a field, the groups of a type, the headers of a webhook). Hold it the same otherwise:
  where two differ in another setting, the first is taken. A field that several types bring along
  lists only its own type in each file.

## Format

A preset has up to six sections, `tags`, `document_types`, `fields`, `webhooks`, `rules` and
`lenses`, each a list. Every entry has a `name` and the settings of Lekto's REST API, with names
instead of ids: `groups` for `group_ids`, `document_types` for `document_type_ids`, `tags` for
`tag_ids`, `space` for `space_id`, and in a rule's condition `field_name` for `field_id`. A tag
names its `scope` unless it is a document tag. Settings left out take Lekto's defaults.

Every entry may have a `description`: the list of presets shows that of the thing a file is
about. Document types and fields keep theirs; tags, rules, lenses and webhooks keep none, so
there it only tells what the thing is for.

```yaml
tags:
  - name: Finances
    scope: document_type
document_types:
  - name: Invoice
    description: Invoices and receipts for goods and services.
    groups: [Finances]
    icon: receipt
fields:
  - name: Due date
    data_type: date
    document_types: [Invoice]
```

Contacts, spaces, users, mailboxes and intake folders stand by name only, as placeholders: the
import assigns each to one of yours and never creates them. A rule that names a contact
`Tax office` is imported once you say which of your contacts that is.

A field that a template writes, as `field.<key>` in a title pattern or a rule's action, counts
as named: the key is the field's name in lower case, umlauts as `ae`, `oe`, `ue`, other
characters as `_` (`Fällig am` → `faellig_am`).

An export from Lekto writes this format. Lekto reads it leniently: a setting it does not know or a
value that does not fit is left out with the reason, and the rest is imported.

**Never in a preset:** ids, URLs, secrets, personal data, the names of real people or of the
companies and offices you deal with. Use generic names, such as `Tax office` or `Finanzamt`.

## Contributing

1. Set the thing up in Lekto and export it: the export in its dialog, or
   `GET /api/v1/<kind>/{id}/export` (`document-types`, `tags`, `fields`, `rules`, `webhooks`,
   `lenses`).
2. Save it under its path. Replace real names with generic ones, give the thing a short
   `description`, and read it through.
3. Check it with Lekto's command `lekto presets check <folder>`: in Lekto's image
   `lekto-run lekto presets check <folder>`, from a clone of Lekto
   `uv run --project backend lekto presets check <folder>`. It names each problem with its file
   and line.
4. Open a pull request. The CI runs the same check with Lekto's `main`, and every preset is read
   before it is merged.

By contributing a preset you release it under CC0 1.0, as everything here.

## Licence

[CC0 1.0](LICENSE): no rights reserved. Use, change and share the presets as you like.
