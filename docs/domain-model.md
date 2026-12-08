# Slovarik — Domain and Data Model

## 1. Purpose and scope

Slovarik is a personal vocabulary learning application with AI-assisted word entry. English is the initial learning language and Russian is the initial translation language. The schema must not hard-code this language pair.

The model is inspired by the dictionary-entry approach of Wiktionary/Kaikki, simplified for personal learning. It is not intended to represent a complete linguistic knowledge graph.

This document supersedes earlier domain-model decisions based on `lexical_units`, symmetric `translation_links`, and `normalized_value`. It describes the target model, not the current implementation status.

## 2. Entity relationships

```mermaid
erDiagram
    WORDS ||--o{ SENSES : has
    SENSES ||--o{ TRANSLATIONS : has
```

- A word represents a written word or expression in a specific language.
- A sense represents one meaning of a word.
- A translation represents a textual equivalent of a specific sense in another language.
- Words and senses may be enriched incrementally; a word may initially have no senses.
- Translations are dependent records, not references to other words. They do not imply symmetric or transitive relationships.

## 3. Tables

### `words`

| Column | PostgreSQL type | Description |
| --- | --- | --- |
| `id` | `bigint` identity | Primary key. |
| `language_code` | `text` | Language of the word (e.g. `en`, `ru`). |
| `value` | `text` | Canonical written form, including phrases and idioms. |
| `created_at` | `timestamptz` | Time the word was added. |

Constraints:

- Primary key: `id`.
- Unique: `(language_code, value)`.
- `language_code`, `value`, and `created_at` are required.
- Default for `created_at`: `now()`.

### `senses`

| Column | PostgreSQL type | Description |
| --- | --- | --- |
| `id` | `bigint` identity | Primary key. |
| `word_id` | `bigint` | Foreign key to `words.id`. |
| `part_of_speech` | `text` | Controlled grammatical category. |
| `definition` | `text` | Definition of this meaning, written in the language of the word. |
| `transcription` | `text` | Phonetic transcription of this meaning, preferably IPA. |
| `created_at` | `timestamptz` | Time the sense was added. |

Constraints and conventions:

- Primary key: `id`.
- Foreign key: `word_id` references `words.id` with `ON DELETE CASCADE`.
- `word_id` and `created_at` are required; default for `created_at`: `now()`.
- Part of speech, definition, and transcription belong to the sense, not the word. This allows identical spellings to have different meanings, grammatical categories, or pronunciations.
- The same transcription may occur in several senses. This limited redundancy is intentional.
- Do not use the definition text as a unique identifier. A sense retains its identity when its definition is edited.
- Proposed MVP nullability: `part_of_speech`, `definition`, and `transcription` may be `NULL` for incomplete records. A saved sense should have at least a definition or a translation. Enforce this cross-table rule in the application when completing a write transaction, not with a simple row-level `CHECK`.

### `translations`

| Column | PostgreSQL type | Description |
| --- | --- | --- |
| `id` | `bigint` identity | Primary key. |
| `sense_id` | `bigint` | Foreign key to `senses.id`. |
| `language_code` | `text` | Target language. |
| `value` | `text` | One translated word or expression. |

Constraints:

- Primary key: `id`.
- Foreign key: `sense_id` references `senses.id` with `ON DELETE CASCADE`.
- Unique: `(sense_id, language_code, value)`.
- All columns are required.
- The application must ensure that the translation language differs from the source word language.
- Store each translation separately. Do not store comma-separated lists or JSON arrays in `senses`.

## 4. Identity, normalization, and search

- Word identity is the combination of `language_code` and `value`.
- Translation identity within a sense is the combination of `sense_id`, `language_code`, and `value`.
- Store the canonical spelling in `value`, not the raw user input.
- Normalize text before saving: trim surrounding whitespace, apply Unicode NFC, and preserve case, meaningful punctuation, and diacritics. Preserve meaningful internal spacing.
- Use consistent language codes (e.g. `en`, `ru`).
- Reject empty or whitespace-only required text values. Represent missing optional text as `NULL`, not an empty string.
- Uniqueness must be case-sensitive. For example, `Polish` and `polish` must be able to coexist.
- Case-insensitive search is a separate concern and must not silently merge distinct word identities.
- Do not automatically lemmatize or silently replace a user's intended word form.
- Do not add `normalized_value` columns or persist the original free-form input as part of this model.

Recommended initial indexes:

- `senses (word_id)` for loading a word's senses.
- `translations (language_code, value)` for reverse lookup.
- Primary keys and unique constraints already provide supporting indexes. In particular, the translation unique index starts with `sense_id`; do not add a redundant index without a demonstrated need.
- Add case-insensitive or substring search indexes only when the implemented search requires them.

## 5. Example

`words`

| id | language_code | value |
| --- | --- | --- |
| 1 | en | bank |

`senses`

| id | word_id | part_of_speech | definition | transcription |
| --- | --- | --- | --- | --- |
| 1 | 1 | noun | A financial institution where people keep or borrow money. | /bæŋk/ |
| 2 | 1 | noun | The land along the side of a river. | /bæŋk/ |
| 3 | 1 | verb | To tilt to one side while turning. | /bæŋk/ |

`translations`

| id | sense_id | language_code | value |
| --- | --- | --- | --- |
| 1 | 1 | ru | банк |
| 2 | 2 | ru | берег |
| 3 | 2 | ru | берег реки |
| 4 | 3 | ru | накреняться |

Timestamps are omitted from the example for clarity. No Russian word records are required to store these translations.

## 6. AI-assisted entry and enrichment

The user provides free-form input rather than filling in linguistic fields. The active language pair supplies context for language detection; the user may explicitly specify a language or clarify ambiguous input.

The application must resolve the intended word and language, look up existing data, and generate only missing information. When the identity is not yet clear, AI may be needed to interpret the input before the lookup. AI must not write directly to PostgreSQL.

| Input | Existing state | Expected behavior |
| --- | --- | --- |
| `bank` | Word does not exist | AI proposes meanings with definitions, transcriptions, and translations; user selects what to save. |
| `bank` | Word exists | Open the existing word; do not regenerate or save duplicate data. |
| `bank - берег` | Word does not exist | Prepare the requested sense and save if unambiguous; allow undo or correction. |
| `bank - берег` | Matching sense and translation exist | Return existing data without changes. |
| `bank - банк` | Word exists, financial sense is missing | Add the missing sense to the existing word. |
| `bank - берег реки` | River-edge sense exists | Reuse the sense and add the translation only if needed. |

For explicit enrichment requests, provide AI with relevant existing senses and translations. Distinguish between adding a new sense, extending an existing sense, and making no changes. Request clarification if a semantic match is uncertain. Never overwrite existing definitions or transcriptions automatically.

The backend validates structured AI output, verifies referenced IDs, enforces constraints, and persists related changes transactionally. Use database uniqueness constraints to handle concurrent creation safely. Semantic deduplication remains an application responsibility; SQL string uniqueness cannot guarantee that two definitions represent different meanings.

Keep manual entry possible without AI. The AI response contract is separate from the persistence schema. A change of model or inference provider must not require a database redesign.

## 7. Learning and timestamps

The model supports direct translation, reverse translation lookup, and guessing a word from its definition. Basic exercises use saved data without calling AI. For ambiguous prompts, accept relevant saved alternatives or provide enough context to target a specific answer. The reverse lookup is limited to saved translations; it is not a complete bilingual dictionary.

Keep `created_at` on `words` and `senses` to support recently added vocabulary and meaning-based practice. Do not add timestamps to `translations` or add `updated_at` to any table in the current model. There is no current synchronization or change-history requirement.

## 8. Deliberately excluded and remaining decisions

Do not add separate tables for pronunciations, examples, word forms, synonyms, languages, concepts, or translation links. Do not add learning history, proficiency statistics, or multi-user ownership to this schema. A single transcription per sense is sufficient for now. Examples of usage are deferred rather than part of the agreed core model.

If translations later need to become first-class words, their language and text can be used to create or match word records and migrate to explicit links. Matching exact meanings across languages would require additional semantic work. Do not build that migration infrastructure in advance.

Implementation details still to confirm before writing the migration:

- The exact controlled vocabulary for `part_of_speech` and its database validation.
- The proposed nullable-field policy and handling of incomplete senses.
- The exact text-search behavior and any additional search indexes.

The three-table structure, field names, one-to-many relationships, text-based translations, and absence of separate normalization columns are the agreed architectural baseline. Do not reintroduce the previous graph-based model without an explicit architectural decision.
