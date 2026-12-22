# 05 Build plan

Small steps. Each has a "done when" check. Order follows the schema-first approach.
All information about the MVP is kept in this file, because it is temporary (D-057).

## MVP

### Scope
- Browse and read passages
- Explore passages by theme, motif or emotion (attributes of a passage)
- Browse passages by tag: readers pick a Tag and see its Passages through PassageTag. This is the MVP's replacement for connections (D-015).
- Authors and Works attached to passages
- The MVP ships the backend and the Android client first. The iOS client follows after validation and is based on the Android version (D-001, D-005).

TODO: confirm and trim this list.

### Left out
- Customisable view. The MVP has one fixed design (D-003).
- Connections between passages. They are a planned system (D-015, D-016).

TODO: accounts, favourites, search, offline, social features, per-user personalisation. Decide in or out (D-006).

### Content
MVP content is entered by hand in a seed file and loaded through the backend. After that, the database is the sole source of truth, and the seed file is not kept in parallel with a live database (D-059).

### Temporary arrangements
| Temporary arrangement | Replaced by | Ends when |
|---|---|---|
| MVP content written in a seed file and loaded through the backend | The editorial dashboard, editing production through the backend (D-062, D-063) | Launch, or when a second catalogue editor joins |

### Schema
The MVP schema will be derived from the current revision in `02-data-model.md` (D-026).

### Open questions
- Which parts of the schema are in the MVP? (D-026)
- Which marks and blocks do the MVP apps draw? Everything not drawn shows as plain text. The proposal is to draw what the MVP content needs: stanzas, paragraphs, line breaks, indentation, italic, `lang`, the staggered layout of split lines, and speakers and stage directions if drama passages are seeded. (D-037)

## Step 1: Data model
- Do: finish `02-data-model.md` for Person, PersonNameVariant, Language, Work, WorkContributor, Passage, PassageText, Tag, TagNameVariant and PassageTag. Connections are a planned system and not part of this step (D-015, D-016).
- Done when: every field and relationship is written down with no `TODO` left.

## Step 2: Passage text format
- Do: settle the draft in `08-passage-text-format.md` (D-034) and which marks the MVP draws (D-037). Then update `PassageText.Content` in `02-data-model.md` to match.
- Done when: D-034 and D-037 are DECIDED, `08` is no longer a draft, and `02` shows `Content` as `jsonb` with its structural CHECK.

## Step 3: Database schema
- Do: create the schema from the data model.
- Done when: schema creates cleanly from scratch and sample passages can be inserted and queried. A PassageText with the example from `08` as `Content` passes the structural and NFC CHECKs.

## Step 4: API contract
- Do: define endpoints in `03-api-contract.md` from the schema.
- Done when: each screen in the MVP has the endpoints it needs.

## Step 5: Passage text validation
- Do: write the v1 JSON Schema from `08` and the backend validator for it. The validator checks the schema, NFC, and that every `lang` exists in Language (backend rule 5).
- Done when: the example from `08` passes, and samples with an empty run text, a missing `v` or a `lang` that isn't in Language are rejected.

## Step 6: Source converters
- Do: one converter per source chosen in `07-content-sourcing.md`. Each produces documents in the `08` format.
- Done when: sample texts from each source convert to documents that pass the Step 5 validator, and converting the same input twice gives identical output.

## Step 7: Android passage text rendering
- Do: draw passage text in the Android client as decided in D-037.
- Done when: the example from `08` renders correctly, and an unknown block type or mark shows as plain text without an error.

TODO: backend implementation, Android client, iOS client, content loading.
Add each step in the same format.
