# Decisions

## D-001: MVP ships one client first
- **Date:** 2026-11-18
- **Status:** DECIDED
- **Decision:** The MVP ships the backend and one native client first, and the second client follows after validation. iOS is based on the Android version.
- **Why:** none stated
- **Rejected options:** Both clients at once – none stated
- **Updated:** `docs/01-product.md` (MVP scope), `docs/04-architecture.md` (How they fit together)
- **See also:** D-005 (which client), D-007 (backend stack)

## D-002: Connections derived from shared attributes
- **Date:** 2026-11-18
- **Status:** SUPERSEDED by D-015
- **Decision:** Connections between passages are derived from shared themes, motifs and emotions. In the MVP they are rudimentary, and a measure of overlap between passages is planned for later.
- **Why:** none stated
- **Rejected options:** Hand-curated links (optionally typed) – none stated
- **Updated:** `docs/01-product.md` (MVP scope, Left out of the MVP), `docs/02-data-model.md` (Connections, Relationships, Open questions)

## D-003: Customisable view out of the MVP
- **Date:** 2026-11-18
- **Status:** DECIDED
- **Decision:** The MVP has one fixed design and no customisable view.
- **Why:** none stated
- **Rejected options:** Basic options such as font size and theme – none stated
- **Updated:** `docs/01-product.md` (Left out of the MVP)

## D-004: Work is an entity in the MVP
- **Date:** 2026-11-18
- **Status:** DECIDED
- **Decision:** Work is a stored entity in the MVP, and authors and works are attached to passages.
- **Why:** none stated
- **Rejected options:** Source title as plain text on Passage – none stated
- **Updated:** `docs/02-data-model.md` (Entities, Relationships; removed "Deliberately left out"), `docs/01-product.md` (Left out of the MVP)
- **Note:** This reverses the earlier "deliberately left out" decision in `docs/02-data-model.md` and `docs/01-product.md`. That decision had no log entry.

## D-005: Android client ships first
- **Date:** 2026-11-18
- **Status:** DECIDED
- **Decision:** The Android client ships first, and the iOS client follows, based on the Android version.
- **Why:** iOS is too restrained in ease of use.
- **Rejected options:** iOS first – too restrained in ease of use
- **Updated:** `docs/01-product.md` (MVP scope, Open questions), `docs/04-architecture.md` (How they fit together)

## D-006: Accounts, favourites, search, offline, social and personalisation
- **Date:** 2026-11-18
- **Status:** OPEN
- **Decision:** In or out of the MVP is undecided for each of these.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** none (the TODO stays in `docs/01-product.md`)

## D-007: Backend stack
- **Date:** 2026-11-18
- **Status:** DECIDED
- **Decision:** The backend is a .NET Core API in C#, with EF Core as the ORM and PostgreSQL as the database.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/04-architecture.md` (Components, Open questions), `docs/03-api-contract.md` (header), `docs/02-data-model.md` (Status)

## D-008: Thin Work in the MVP
- **Date:** 2026-11-18
- **Status:** SUPERSEDED by D-026
- **Decision:** The MVP's Work has only ID, Name and AuthorID. The creation-year columns are added in v1.0. This refines D-004.
- **Why:** none stated
- **Rejected options:** Full Work in the MVP – none stated
- **Updated:** `docs/02-data-model.md` (Work, MVP schema), `docs/01-product.md` (Left out of the MVP)

## D-009: Text.Translator NULL means the original
- **Date:** 2026-11-18
- **Status:** SUPERSEDED by D-019
- **Decision:** A Text with Translator NULL is the original. A translation by an unknown translator stores `Unknown`. A Passage has at most one original.
- **Why:** none stated
- **Rejected options:** Original identified by language – none stated; IsOriginal flag column – none stated
- **Updated:** `docs/02-data-model.md` (Text)

## D-010: Anonymous works use an `Anonymous` Author
- **Date:** 2026-11-18
- **Status:** SUPERSEDED by D-027
- **Decision:** Work.AuthorID stays NOT NULL. Anonymous works point to a seeded Author row named `Anonymous`.
- **Why:** none stated
- **Rejected options:** Nullable Work.AuthorID – none stated
- **Updated:** `docs/02-data-model.md` (Author, Work)

## D-011: PassageTag.Strength is a decimal from 0 to 1
- **Date:** 2026-11-18
- **Status:** SUPERSEDED by D-020
- **Decision:** Strength is DECIMAL(3,2), with 0 < Strength <= 1.
- **Why:** none stated
- **Rejected options:** Integer 1–5 – none stated; integer 1–10 – none stated
- **Updated:** `docs/02-data-model.md` (PassageTag)

## D-012: Work creation date stored as a year range
- **Date:** 2026-11-18
- **Status:** DECIDED
- **Decision:** Work.DateOfOrigin is replaced by CreationYearStart and CreationYearEnd.
- **Why:** To support a range of possible years in which a work may have been created.
- **Rejected options:** Single DateOfOrigin column – cannot hold a range
- **Updated:** `docs/02-data-model.md` (Work)

## D-013: Work.OriginalLanguage removed
- **Date:** 2026-11-18
- **Status:** DECIDED
- **Decision:** Work has no OriginalLanguage column.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/02-data-model.md` (Work, Deliberately left out)

## D-014: Passage to Text is zero-or-many
- **Date:** 2026-11-18
- **Status:** SUPERSEDED by D-019
- **Decision:** A Passage has zero or many Texts.
- **Why:** none stated
- **Rejected options:** One-or-many – none stated
- **Updated:** `docs/02-data-model.md` (Text, Relationships)

## D-015: No passage-connection system in the MVP
- **Date:** 2026-11-18
- **Status:** DECIDED
- **Decision:** The MVP has no system for connecting passages. A simple tag browser is built instead. This supersedes D-002.
- **Why:** none stated
- **Rejected options:** Rudimentary derived connections in the MVP (D-002) – none stated
- **Updated:** `docs/01-product.md` (MVP scope, Left out of the MVP, Open questions), `docs/02-data-model.md` (Connections)

## D-016: How passage connections work
- **Date:** 2026-11-18
- **Status:** OPEN
- **Decision:** Connections between passages are a planned system. It is still undecided whether they are typed or plain links, and whether they are derived from tags or stored.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** none

## D-017: Final list of Passage.Form values
- **Date:** 2026-11-18
- **Status:** DECIDED (2026-12-22)
- **Decision:** `Passage.Form` is an enum with the values `poem`, `prose`, `verse_drama` and `song`.
- **Why:** none stated
- **Rejected options:** The starting set `verse`, `prose` and `drama` – none stated
- **Updated:** `docs/02-data-model.md` (Passage, Open questions)

## D-018: Database design source of truth
- **Date:** 2026-11-18
- **Status:** DECIDED
- **Decision:** The v1.0 and MVP schemas in `docs/02-data-model.md` are the source of truth for database design. They supersede all earlier data-model text.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/02-data-model.md` (rewritten in full)

## D-019: Schema revision 2 adopted
- **Date:** 2026-11-19
- **Status:** DECIDED
- **Decision:** The schema follows revision 2 of the ER diagram. Person replaces Author. PassageText (PassageID, WorkID, Content) replaces Text. Translations are stored as Works, with Language, TranslationOf and TranslatorID on Work.
- **Why:** none stated
- **Rejected options:** Revision 1 (Text with Translator and Language) – none stated
- **Updated:** `docs/02-data-model.md` (rewritten in full), `docs/05-build-plan.md` (Step 1)

## D-020: PassageTag.Strength dropped
- **Date:** 2026-11-19
- **Status:** DECIDED
- **Decision:** PassageTag is a plain link table with only PassageID and TagID.
- **Why:** none stated
- **Rejected options:** Decimal Strength in (0, 1] (D-011) – none stated
- **Updated:** `docs/02-data-model.md` (PassageTag)

## D-021: Person.Nationality removed
- **Date:** 2026-11-19
- **Status:** DECIDED
- **Decision:** Person has only PersonID, Name and Biography.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/02-data-model.md` (Person)

## D-022: Creation years are required
- **Date:** 2026-11-19
- **Status:** DECIDED
- **Decision:** CreationYearStart and CreationYearEnd are NOT NULL. A Work with an unknown date stores an estimated range.
- **Why:** none stated
- **Rejected options:** Nullable years meaning unknown – none stated
- **Updated:** `docs/02-data-model.md` (Conventions, Work)

## D-023: Relay translations allowed
- **Date:** 2026-11-19
- **Status:** DECIDED
- **Decision:** Work.TranslationOf may point to another translation, not only to an original.
- **Why:** none stated
- **Rejected options:** Translations of originals only – none stated
- **Updated:** `docs/02-data-model.md` (Work)

## D-024: Work.Language is the Work's own language
- **Date:** 2026-11-19
- **Status:** DECIDED
- **Decision:** Every Work, original or translation, stores its own language as an ISO 639 code. This is not the original-language column removed in D-013.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/02-data-model.md` (Work)

## D-025: Enumerations stored as PostgreSQL enums
- **Date:** 2026-11-19
- **Status:** DECIDED
- **Decision:** Passage.Form and Tag.Type are PostgreSQL enum types.
- **Why:** none stated
- **Rejected options:** CHECK IN lists – none stated
- **Updated:** `docs/02-data-model.md` (Conventions, Passage, Tag)

## D-026: MVP schema to be derived from revision 2
- **Date:** 2026-11-19
- **Status:** OPEN
- **Decision:** The old MVP schema (thin Work, D-008) is removed. A new MVP schema will be derived from revision 2.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/02-data-model.md` (MVP schema), `docs/01-product.md` (Left out of the MVP)

## D-027: `unknown` Person for unknown authors and translators
- **Date:** 2026-11-19
- **Status:** SUPERSEDED by D-041
- **Decision:** A sentinel Person row named `unknown` stands for an unknown author or translator. A translation always has a TranslatorID, and an original never has one.
- **Why:** none stated
- **Rejected options:** Seeded `Anonymous` author (D-010) – none stated; NULL TranslatorID for unknown translators – none stated
- **Updated:** `docs/02-data-model.md` (Person, Work)

## D-028: Passage.OriginalWorkID added
- **Date:** 2026-11-19
- **Status:** DECIDED
- **Decision:** Passage has a required OriginalWorkID that points to the original Work the passage comes from.
- **Why:** A cheaper way to check PassageTexts, and an easier starting point for querying Passages.
- **Rejected options:** Checking PassageTexts only through the TranslationOf chain – more expensive
- **Updated:** `docs/02-data-model.md` (Passage, Backend rules)

## D-029: Creation years of a translation
- **Date:** 2026-11-19
- **Status:** DECIDED
- **Decision:** A translation's CreationYearStart and CreationYearEnd are the years the translation was made.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/02-data-model.md` (Work)

## D-030: Passages without text allowed
- **Date:** 2026-11-19
- **Status:** DECIDED
- **Decision:** A Passage may have zero PassageText rows.
- **Why:** Cheap, and a passage without text fails the mandatory checks anyway.
- **Rejected options:** none stated
- **Updated:** `docs/02-data-model.md` (Passage, Relationships)

## D-031: GUID primary keys, fixed in seed files
- **Date:** 2026-11-20
- **Status:** SUPERSEDED by D-043
- **Decision:** Every table uses a UUID primary key, version 7 (`Guid.CreateVersion7()`). Catalog rows (Work, Passage, Person, Tag) get their GUIDs written into the seed files, and the database never creates them. The composite keys of PassageText and PassageTag are made of those GUIDs. A catalog row's GUID never changes once it has been seeded. A script may fill in missing GUIDs in the seed files once, and after that they are permanent.
- **Why:** The database is a read-mostly, seeded catalog, so the usual cost of GUIDs (index page splits on insert) doesn't apply; indexes can be rebuilt after a large seed if needed. Key size (16 bytes vs 4 or 8) is irrelevant at the expected scale. Seeded databases are rebuilt often, and GUIDs in the seed files keep each row's identity the same on every database. Seed files for different works can be prepared separately without coordinating ID ranges.
- **Rejected options:** Auto-increment IDs – they change when the seed order changes, which would break bookmarks, cached app data and shared links.
- **Trade-offs:** IDs are hard to read while debugging.
- **Updated:** `docs/02-data-model.md` (Conventions, Entities diagram, entity tables, Person seed), `docs/07-content-sourcing.md` (Loading)

## D-032: Language as a natural-key table
- **Date:** 2026-11-20
- **Status:** DECIDED (2026-11-23)
- **Decision:** Add a `Language` table keyed by a BCP 47 tag, with `Name` and `Direction` ('ltr'/'rtl'). `Work.Language` becomes a foreign key to `Language.Tag`. Every `lang` value in text JSON must exist in `Language` (checked by the backend). The tag format is defined in D-033.
- **Why:** Direction belongs to the script, not the language, so storing `Direction` once keeps backend, Android and iOS from deriving different answers. A table also stops well-formed but non-existent codes and gives the apps display names.
- **Rejected options:** Text column with a format check only (accepts non-existent codes; each platform derives direction on its own). Deriving direction from the language alone (fails for languages written in scripts with different directions).
- **Updated:** `docs/02-data-model.md` (Language table, Work.Language FK; remove from Open questions)

## D-033: Language tag format
- **Date:** 2026-11-23
- **Status:** DECIDED
- **Decision:** Language tags follow BCP 47: language (2–3 lowercase letters), optional script (4 letters, capitalised), optional region (2 uppercase letters or 3 digits), e.g. `en`, `grc`, `pt-BR`, `zh-Hant`. Tags use the shortest correct form; a script or region is added only when it changes something. Enforced by a format check on `Language.Tag`: `^[a-z]{2,3}(-[A-Z][a-z]{3})?(-([A-Z]{2}|[0-9]{3}))?$`
- **Why:** The previous check rejected region and script tags the data needs (`pt-BR`, `zh-Hant`). BCP 47 is what .NET, Android and iOS use, so tags pass through every layer unchanged. One canonical letter case stops `pt-BR` and `PT-br` from becoming two values.
- **Rejected options:** Bare ISO 639 codes only (can't express script or region).
- **Updated:** `docs/02-data-model.md` (Language.Tag constraint)

## D-034: Passage text format
- **Date:** 2026-11-22
- **Status:** OPEN
- **Decision:** Draft: `PassageText.Content` becomes a JSON document of blocks, lines and inline runs in Rites' own schema, based on TEI and stored in a `jsonb` column. It is versioned with `v`, verse is stored as lines and prose as paragraphs, and text is normalised to NFC. The draft is in `docs/08-passage-text-format.md`.
- **Why:** Other formats convert to it, so the database is source-agnostic. It keeps every detail the author used to convey meaning. Each verse line is a separate unit. It passes losslessly from PostgreSQL through the backend to both apps, because all three parse JSON natively. It supports as many languages as reasonable.
- **Rejected options:** XML or HTML – need extra parsers on mobile, and HTML also needs cleaning. Inline formatting as character positions – C#, Kotlin, Swift and PostgreSQL count characters differently, so positions disagree between platforms.
- **Updated:** `docs/08-passage-text-format.md` (new), `docs/02-data-model.md` (PassageText, Open questions), `CLAUDE.md` (Documentation layout), `.claude/skills/decision-log/SKILL.md` (Where decisions go)
- **Note:** This is the open decision on which JSON format to use. The chosen format has to meet D-066 (2026-12-26). The draft was written before that and has block types that name the kind of text, such as `speech` and `stage`, so it needs to be checked against it.

## D-035: Notes in a separate list
- **Date:** 2026-11-22
- **Status:** DECIDED
- **Decision:** Notes in the passage text format are stored in a separate `notes` list at the end of the document, each with an `id` and a `by` (author, translator or editor). Runs point to a note with `note`, and a phrase spanning several runs or lines gives each of its runs the same id.
- **Why:** none stated
- **Rejected options:** Notes inline in the runs – none stated
- **Updated:** `docs/08-passage-text-format.md` (Notes)

## D-036: Stable line ids and line alignment
- **Date:** 2026-11-22
- **Status:** REJECTED
- **Decision:** Lines have no ids of their own, and lines are not aligned between an original and its translations. `n` stays only as the source line number.
- **Why:** Irrelevant to Rites.
- **Rejected options:** none stated
- **Updated:** `docs/08-passage-text-format.md` (Lines)

## D-037: Which marks the MVP draws
- **Date:** 2026-11-22
- **Status:** OPEN
- **Decision:** Undecided. The format can hold everything from day one, and anything an app does not draw shows as plain text. The proposal is to draw what the MVP content needs: stanzas, paragraphs, line breaks, indentation, italic, `lang`, split lines, and speakers and stage directions if drama passages are seeded.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/08-passage-text-format.md` (Open questions)

## D-038: No unknown language
- **Date:** 2026-11-22
- **Status:** DECIDED
- **Decision:** Rites has no unknown-language value. There is no `und` row in Language, and every Work's language is a real tag in Language.
- **Why:** The concept is far outside the scope of the app.
- **Rejected options:** `und` sentinel Language row – far outside the scope of the app
- **Updated:** `docs/02-data-model.md` (Conventions, Language seed data)
- **Note:** The `und` convention was added to `docs/02-data-model.md` in commit 174ae8f without a log entry.

## D-039: Multiple authors and translators per Work
- **Date:** 2026-11-23
- **Status:** DECIDED (2026-11-23)
- **Decision:** A Work can have several authors and several translators, stored as WorkContributor rows (D-040).
- **Why:** none stated
- **Rejected options:** One `AuthorID` and at most one `TranslatorID` on Work (revision 2) – none stated
- **Updated:** `docs/02-data-model.md` (Open questions, WorkContributor)

## D-040: Schema revision 3 adopted
- **Date:** 2026-11-23
- **Status:** DECIDED
- **Decision:** The schema follows revision 3 of the ER diagram. WorkContributor (WorkID, PersonID, Role `author`/`translator`) replaces `Work.AuthorID` and `Work.TranslatorID`. Every Work has at least one author row, translator rows exist only on Works with `TranslationOf` set, and a translation's author rows are copied from the Work it was translated from (backend). Contributors are shown sorted by name. Languages are seed data, added through seed files like the rest of the catalog.
- **Why:** none stated
- **Rejected options:** Revision 2 (single `AuthorID` and `TranslatorID` on Work) – none stated
- **Updated:** `docs/02-data-model.md` (Status, Conventions, Entities diagram, Person, Language, Work, WorkContributor, Relationships, Backend rules), `docs/05-build-plan.md` (Step 1), `docs/07-content-sourcing.md` (Loading)
- **Note:** Languages are added by the seeding process, not from seed files (D-043).

## D-041: Translators and the `unknown` Person
- **Date:** 2026-11-23
- **Status:** DECIDED
- **Decision:** The sentinel Person row `unknown` stands for an unknown author or translator. Every translation has at least one translator row, and if the translator isn't known, the row points to `unknown`. A translation with no translator rows is an error, caught when the backend creates it and by the validation queries after seeding. This supersedes D-027.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/02-data-model.md` (Conventions, Person, Backend rules), `docs/07-content-sourcing.md` (Loading)

## D-042: Duplicate Works handled by seeding
- **Date:** 2026-11-23
- **Status:** DECIDED
- **Decision:** Work has no uniqueness rule. The seeding process handles possible duplicate Works.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/02-data-model.md` (Work), `docs/07-content-sourcing.md` (Loading)
- **Note:** The line `UNIQUE NULLS NOT DISTINCT (AuthorID, Name, Language, TranslatorID)` was added to `docs/02-data-model.md` in commit 9e00352 without a log entry. It was never a decision and is removed.

## D-043: Database is the source of truth, no seed files
- **Date:** 2026-11-23
- **Status:** DECIDED
- **Decision:** The database is the main source of truth for catalog data. A seeding process loads content into it and handles the checks, but it does not read from seed files, and no seed files are kept. The backend creates UUID v7 primary keys (`Guid.CreateVersion7()`) when it inserts a row; the database never generates them. A row's UUID never changes once it has been created. This supersedes D-031.
- **Why:** Seed files would not be kept up to date and would turn stale quickly.
- **Rejected options:** Seed files carrying fixed UUIDs for every catalog row (D-031) – they would go stale
- **Updated:** `docs/02-data-model.md` (Conventions, Person), `docs/07-content-sourcing.md` (Loading)
- **Note:** D-059 changes the part about seed files: one is used for the MVP, before the database is the sole source of truth. The rest of this entry stands.

## D-044: Hardcoded GUID for the `unknown` Person
- **Date:** 2026-11-24
- **Status:** DECIDED
- **Decision:** The sentinel Person row `unknown` has a GUID hardcoded in the backend. The seeding process inserts the row with that GUID, and the backend uses it for unknown authors and translators. This is the one exception to the backend creating a UUID v7 at insert (D-043).
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/02-data-model.md` (Conventions, Person)

## D-045: One source-of-truth database, others from dumps
- **Date:** 2026-11-24
- **Status:** DECIDED
- **Decision:** One database is the source of truth; after launch, that is production. Other databases are sourced from dumps of it, with sensitive data rows mocked instead of copied. New rows are created only in the source-of-truth database, and other databases only receive copies. UUIDs remain constant across databases unless exceptions apply.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/04-architecture.md` (Databases), `docs/02-data-model.md` (Conventions), `docs/07-content-sourcing.md` (Loading)

## D-046: Authority control as a database design principle
- **Date:** 2026-11-24
- **Status:** DECIDED
- **Decision:** Authority control is implemented in schema revision 4 and is a design principle for the database from now on.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/02-data-model.md` (Design principles)

## D-047: Schema revision 4 adopted
- **Date:** 2026-11-24
- **Status:** DECIDED
- **Decision:** The schema follows revision 4 of the ER diagram.
  - Person gains nullable `BirthYear`, `DeathYear` (negative for BCE) and `WikidataID` (UNIQUE). `Person.Name` is the default display name.
  - New table PersonNameVariant (PersonNameVariantID, PersonID, Name, NormalizedName, LanguageTag, IsPreferred), with UNIQUE (PersonID, NormalizedName, LanguageTag) and a partial UNIQUE (PersonID, LanguageTag) WHERE IsPreferred. `NormalizedName` is lowercase, NFC, accents removed, and filled in by the backend. `IsPreferred` is for localization, not for authority control.
  - `Work.Language` is renamed `Work.LanguageTag`.
  - PostgreSQL uses the `unaccent` and `pg_trgm` extensions.
  - Backend rules for people: search before creating (normalized and similarity search); a human confirms the match and the system never decides; works are attached by PersonID only, never find-or-create by name; new spellings of a confirmed person are recorded as variants; `Person.Name` always has a matching `en` preferred variant, kept in sync; duplicates are merged by moving WorkContributor and variant rows to the kept person and deleting the duplicate in one transaction.
  - The app shows the preferred variant in the reader's interface language, otherwise `Person.Name`.
- **Why:** Implements authority control (D-046).
- **Rejected options:** Revision 3 – none stated
- **Updated:** `docs/02-data-model.md` (Status, Conventions, Entities diagram, Person, PersonNameVariant, Work, Relationships, Backend rules), `docs/08-passage-text-format.md` (Languages, Search copy), `docs/05-build-plan.md` (Step 1), `docs/04-architecture.md` (Components)
- **Note:** D-060 changes who confirms a match (a catalogue editor or AI) and moves the matching process from the backend rules to `docs/09-catalogue-guide.md`. The rest of this entry stands.

## D-048: `und` for name variants of undetermined language
- **Date:** 2026-11-24
- **Status:** REJECTED
- **Decision:** `PersonNameVariant.LanguageTag` may not be `und`. It is always a real language, and D-038 stands. The check `NOT (IsPreferred AND LanguageTag = 'und')` from the revision 4 diagram is not used.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/02-data-model.md` (PersonNameVariant)

## D-049: English is the default app language
- **Date:** 2026-11-24
- **Status:** DECIDED
- **Decision:** English is the default language for the app. The default display language is `en`, and localized names fall back to the English name.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/01-product.md` (MVP scope), `docs/02-data-model.md` (Conventions)

## D-050: Continuous editorial review of the catalog
- **Date:** 2026-11-25
- **Status:** DECIDED
- **Decision:** After launch, the catalog (database) is reviewed and further developed in a continuous editorial process, so some fine-grained decisions can be left to manual attention instead of being settled in the design.
- **Why:** The database is finite and its categorization isn't likely to change once finalized, so nuanced manual intervention in the dataset can be relied on.
- **Rejected options:** none stated
- **Updated:** `docs/02-data-model.md` (Design principles), `docs/07-content-sourcing.md` (Editorial review, new section)

## D-051: Schema revision 5 adopted
- **Date:** 2026-12-22
- **Status:** DECIDED
- **Decision:** The schema follows revision 5 of the ER diagram.
  - Tag gains a required, non-blank `Description` (reader-facing, in English) and a nullable `ScopeNote` (internal tagging guidance that defines the boundaries of the tag, used for connecting TagNameVariants to Tags). They are separate.
  - New table TagNameVariant (TagNameVariantID, TagID, Name, NormalizedName, LanguageTag, IsPreferred), with UNIQUE (TagID, NormalizedName, LanguageTag), a partial UNIQUE (TagID, LanguageTag) WHERE IsPreferred and a partial UNIQUE (NormalizedName, LanguageTag) WHERE IsPreferred.
  - `Person.Name` and `Tag.Name` are the English default names, and each always has a matching `en` preferred variant (backend).
  - The app shows the preferred name in the reader's interface language, otherwise the English name. This now covers tags as well as people.
  - `NormalizedName` is computed by the backend on every insert and update.
  - Every name variant records the language that uses that spelling. If the language can't be determined, the variant is not stored.
- **Why:** none stated
- **Rejected options:** Revision 4 – none stated
- **Updated:** `docs/02-data-model.md` (Status, Design principles, Conventions, Entities diagram, Person, PersonNameVariant, Tag, TagNameVariant, Relationships, Backend rules), `docs/05-build-plan.md` (Step 1)
- **Note:** The diagram doesn't give delete rules for TagNameVariant. They follow PersonNameVariant: CASCADE from Tag, RESTRICT from Language.

## D-052: Internal columns stay out of the API
- **Date:** 2026-12-22
- **Status:** DECIDED
- **Decision:** Columns marked internal are used only by backend logic and are never included in API responses. They are `Tag.ScopeNote`, `PersonNameVariant.NormalizedName` and `TagNameVariant.NormalizedName`.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/02-data-model.md` (Conventions, Entities diagram, PersonNameVariant, Tag, TagNameVariant), `docs/03-api-contract.md` (Conventions)

## D-053: Reader-facing text stored in English on the entity
- **Date:** 2026-12-22
- **Status:** DECIDED
- **Decision:** Reader-facing text is stored in English on the entity itself. Other languages go in a separate translation table when localization is added, and that table never holds English.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/02-data-model.md` (Conventions, Tag)

## D-054: Tag names are unique across all types
- **Date:** 2026-12-22
- **Status:** DECIDED
- **Decision:** Every tag name is unique, whatever the tag's type. `Tag.Name` is UNIQUE, which replaces UNIQUE (Type, Name).
- **Why:** none stated
- **Rejected options:** Unique per type only, so that a theme and an emotion could share a name – none stated
- **Updated:** `docs/02-data-model.md` (Tag, TagNameVariant), `docs/09-catalogue-guide.md` (Tagging)

## D-055: Catalogue guide
- **Date:** 2026-12-22
- **Status:** DECIDED
- **Decision:** The process for cataloguing, including the process of tagging, is described in its own file, `docs/09-catalogue-guide.md`.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/09-catalogue-guide.md` (new), `CLAUDE.md` (Documentation layout), `.claude/skills/decision-log/SKILL.md` (Where decisions go)

## D-056: Themes are more specific than emotions
- **Date:** 2026-12-22
- **Status:** DECIDED
- **Decision:** Themes should be more specific than emotions. This is a tagging guideline.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/09-catalogue-guide.md` (Tagging)

## D-057: MVP information goes in the build plan
- **Date:** 2026-12-22
- **Status:** DECIDED
- **Decision:** Information about the MVP is kept in `docs/05-build-plan.md` and not in the other docs.
- **Why:** To avoid degrading the docs with temporary information.
- **Rejected options:** none stated
- **Updated:** `docs/05-build-plan.md` (MVP, new section), `docs/01-product.md` (MVP scope and Left out of the MVP removed, Language added), `docs/02-data-model.md` (Connections, MVP schema removed, Open questions), `docs/04-architecture.md` (How they fit together), `docs/06-design-notes.md` (Screens), `docs/08-passage-text-format.md` (Search copy, Open questions removed), `CLAUDE.md` (Documentation layout), `.claude/skills/decision-log/SKILL.md` (Where decisions go)
- **Note:** Earlier entries, such as D-006, D-015, D-018, D-026 and D-037, point to MVP text in the docs it was moved from. That text is now in `docs/05-build-plan.md`.

## D-058: Outline of the cataloguing guide
- **Date:** 2026-12-22
- **Status:** DECIDED
- **Decision:** `docs/09-catalogue-guide.md` is a post-MVP draft with the sections Principles, Tags, People, Works, Fixing mistakes and Review reports. The guideline from D-056 is worded as a naming rule: themes are named more specifically than emotions. Homographs are settled by four criteria (meaning, convention, quality of synonyms, fit with related tags), and the outcome is recorded in both ScopeNotes.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/09-catalogue-guide.md` (rewritten in full)
- **Note:** The guide's mention of a seed file is settled by D-059, and who confirms matches is settled by D-060.

## D-059: Seed file for the MVP
- **Date:** 2026-12-22
- **Status:** DECIDED
- **Decision:** A seed file is used for the MVP. After that, the database is the sole source of truth, including for the cataloguing process. Seed files do not remain in parallel with a live database. This changes the part of D-043 that ruled out seed files altogether.
- **Why:** none stated
- **Rejected options:** Seed files kept in parallel with a live database – they would go stale (D-043)
- **Updated:** `docs/05-build-plan.md` (MVP, Content), `docs/07-content-sourcing.md` (Loading), `docs/decisions.md` (notes on D-043 and D-058)

## D-060: Matching people is a cataloguing process
- **Date:** 2026-12-22
- **Status:** DECIDED
- **Decision:** Searching before creating a person, confirming a match and adding new spellings as variants are part of the cataloguing process, not backend rules. A catalogue editor or AI confirms the match. This changes that part of D-047.
- **Why:** They are cataloguing questions, not backend rules.
- **Rejected options:** Only a human confirms matches (D-047) – none stated
- **Updated:** `docs/02-data-model.md` (Design principles, Relationships, Backend rules: 9, 10 and 12 moved out, 11 and 13–15 renumbered 9–12), `docs/09-catalogue-guide.md` (Principles, People), `docs/decisions.md` (notes on D-047 and D-058)

## D-061: Role of the catalogue editor
- **Date:** 2026-12-22
- **Status:** DECIDED
- **Decision:** A catalogue editor is a person with the authority to modify the database. The catalogue editor makes the fine-grained edits and nuanced adjustments the catalogue needs.
- **Why:** The database will work as a catalogue, which allows fine-grained editing and nuanced adjustments, and these will be necessary.
- **Rejected options:** none stated
- **Updated:** `docs/09-catalogue-guide.md` (The catalogue editor, new section; Principles, People), `CLAUDE.md` (Glossary)
- **Note:** The role is called "catalogue editor" because "editor" in `docs/08-passage-text-format.md` (Notes) means the editor of the source edition.
- **See also:** D-050 (editorial review), D-060 (who confirms matches)

## D-062: Editorial dashboard for catalogue editors
- **Date:** 2026-12-22
- **Status:** DECIDED
- **Decision:** Catalogue editors will later have an editorial dashboard, a separate interface for managing the catalogue: creating tags, adding passages, matching people and fixing mistakes. It turns the cataloguing guide into screens. It replaces the seed file at launch, or when a second catalogue editor joins.
- **Why:** After launch production is the source of truth, and it needs a way to edit content that isn't SQL.
- **Rejected options:** Editing production with SQL – none stated
- **Updated:** `docs/04-architecture.md` (Components), `docs/05-build-plan.md` (MVP: Content, Temporary arrangements), `docs/07-content-sourcing.md` (Loading), `docs/09-catalogue-guide.md` (The editorial dashboard, new section)
- **See also:** D-045, D-059, D-061

## D-063: The dashboard writes only through the backend
- **Date:** 2026-12-22
- **Status:** DECIDED
- **Decision:** The editorial dashboard must go through the backend and never write straight to the tables. It calls the same backend methods as the seed file.
- **Why:** Every backend rule then applies to catalogue editors automatically, and the effort of routing writes through the backend pays off a second time.
- **Rejected options:** Ready-made tools that put an editing screen on top of a PostgreSQL database – they write to the tables directly and skip every backend rule (`NormalizedName`, the matching name variant, at least one author)
- **Updated:** `docs/04-architecture.md` (How they fit together), `docs/05-build-plan.md` (MVP, Temporary arrangements), `docs/07-content-sourcing.md` (Loading), `docs/09-catalogue-guide.md` (The editorial dashboard)

## D-064: Process for settling homographs
- **Date:** 2026-12-22
- **Status:** DECIDED
- **Decision:** When one word names two different concepts, one tag keeps the word as its preferred name and the other gets its own preferred name, with the shared word as a variant that is not preferred. Four criteria decide which tag keeps the word: meaning, convention, quality of synonyms and fit with related tags. No criterion wins automatically; if they disagree, the names that leave a reader least likely to pick the wrong tag are chosen. Both ScopeNotes name the other tag and record the reason. Each language is decided separately.
- **Why:** Two tags can't share a preferred name in the same language (D-054).
- **Rejected options:** none stated
- **Updated:** `docs/09-catalogue-guide.md` (Tags, Homographs)
- **See also:** D-056, D-058

## D-065: Passage.Form for plays written in prose
- **Date:** 2026-12-26
- **Status:** OPEN
- **Decision:** Undecided. `Passage.Form` has `verse_drama` but no value for plays written in prose (D-017). They could use `prose` or get a value of their own.
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/02-data-model.md` (Open questions)

## D-066: PassageText.Content encodes what to display and how
- **Date:** 2026-12-26
- **Status:** DECIDED
- **Decision:** `PassageText.Content` encodes both what to display and how to display it. The UI has no knowledge of the type of text, only what to write and how to write it. This is done through the JSON format, which is still to be chosen (D-034).
- **Why:** none stated
- **Rejected options:** none stated
- **Updated:** `docs/02-data-model.md` (PassageText, Open questions), `docs/08-passage-text-format.md` (Requirements), `docs/decisions.md` (note on D-034)
