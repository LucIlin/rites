# Cataloguing guide
Status: post-MVP draft. During the MVP, content is entered by hand through the seed file.

## The catalogue editor
- A catalogue editor is a person with the authority to modify the database (D-061)
- The database works as a catalogue, so it allows fine-grained editing and
  nuanced adjustments. These will be necessary, and making them is the
  catalogue editor's role

## The editorial dashboard
The dashboard is a separate interface for catalogue editors, planned for later
(D-062). It is this guide turned into screens, for creating tags, adding
passages, matching people and fixing mistakes. For example:

- "Search before creating" becomes a search box that shows existing matches
  before the "create" button is enabled
- Settling a homograph becomes a screen that compares two tags

It always goes through the backend, never straight to the tables, so every
backend rule applies to editors automatically (D-063).

## Principles
- Search before creating; a catalogue editor or AI confirms matches
- Content is attached by ID, never by name

## Tags
- Creating a tag: Name, Description, Type, ScopeNote when edges are unclear
- Variant or new tag?
- Naming: themes are named more specifically than emotions
- Building the starting vocabulary

### Homographs
A homograph is one word that names two different concepts, such as "passion"
for the emotion and for the suffering of Christ. Two tags can't share a
preferred name in the same language, even if their types differ (D-054), so
one tag keeps the word and the other needs a different preferred name.

First check that there really are two concepts. If the same passages would get
both tags for the same reason, it is one tag, not a homograph.

Then weigh four criteria to decide which tag keeps the word (D-064):

1. **Meaning:** which concept does a reader think of first when they see the
   word on its own?
2. **Convention:** which concept does the word usually name in literary
   criticism, reference works and other catalogues?
3. **Quality of synonyms:** which concept has another name that is just as
   clear and natural? That tag can give up the word more easily.
4. **Fit with related tags:** which tag would look out of place among its
   neighbours without the word? Themes are named more specifically than
   emotions, so between the two the emotion usually keeps the single word.

No criterion wins automatically. If they point in different directions, choose
the names that leave a reader least likely to pick the wrong tag.

Then record the outcome:

- The tag that keeps the word has it as its preferred name.
- The other tag gets its own preferred name. The shared word is added to it as
  a variant that is not preferred, so a search for the word finds both tags.
- Both ScopeNotes say what the tag covers, name the other tag and say why the
  word went where it did.
- Decide separately for each language. Words that clash in English may not
  clash in another language, and the other way around.

Example, "passion":

| | Emotion | Theme |
|---|---|---|
| Meaning | Intense feeling or desire; what most readers think of first | The suffering and death of Christ |
| Convention | The everyday sense | Established, but usually capitalised or written out |
| Synonyms | "Ardour" is less familiar | "Passion of Christ" is clear and natural |
| Related tags | Sits beside "desire" and "longing" | A specific name suits a theme |
| **Preferred name** | passion | Passion of Christ |
| **Other variant** | ardour | passion |
| **ScopeNote** | Intense feeling or desire. For the suffering of Christ, use "Passion of Christ". Keeps the word because it is the everyday sense. | The suffering and death of Christ. For intense feeling, use "passion". Named in full because the full name is clear and the emotion keeps the single word. |

## People
- Search before creating a person: look up `NormalizedName` across all
  variants, plus a similarity search to catch near-misses
- A catalogue editor or AI confirms the match, using dates, Wikidata ID
  and existing works; the backend only suggests
- A spelling not yet known for a confirmed person is added as a variant
- Pen names (open question)

## Works
- Find the original by author first, then title

## Fixing mistakes
- Merging duplicate tags and people

## Review reports
- What to check after entering content
