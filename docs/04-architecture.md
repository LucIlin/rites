# 04 Architecture

## Components
| Component | Technology      | Role |
|-----------|-----------------|------|
| Android   | Kotlin (native) | Mobile client |
| iOS       | Swift (native)  | Mobile client |
| Editorial dashboard | TODO | Separate interface for catalogue editors to manage the catalogue. Planned for later (D-062) |
| Backend   | .NET Core API in C#, EF Core as ORM | Serves passages, authors, works and connections |
| Database  | PostgreSQL, with the `unaccent` and `pg_trgm` extensions | Source of truth, schema defined first |

## How they fit together
Both apps talk to the one backend through the contract in `03-api-contract.md`.
The backend owns all data. The apps hold no business rules the other app
would need to duplicate.

The editorial dashboard goes through the backend and never writes straight to the tables (D-063). It calls the same backend
methods as the seed file, so every backend rule in `02-data-model.md` applies to catalogue editors automatically. This rules out
ready-made tools that put an editing screen on top of a PostgreSQL database, because they write to the tables directly and skip
those rules: no `NormalizedName`, no matching `en` name variant, no "at least one author" check.

## Databases
- One database is the source of truth. After launch, that is production (D-045).
- New rows are created only in the source-of-truth database. Other databases only receive copies.
- Other databases are created from dumps of the source-of-truth database. Rows with sensitive data are mocked instead of copied.
- UUIDs stay the same across databases unless exceptions apply.

TODO: hosting, auth, caching, offline behaviour, backend project structure,
repository layout for the three codebases.

## Open questions
- One repo or several?
- Where does connection logic live (database, backend)?
