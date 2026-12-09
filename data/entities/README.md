# Индекс сущностей / Entity index

[Русский атлас](../../README.ru.md) · [English atlas](../../README.en.md) · [Указатель по именам / People index](../../atlas/people-index.md)

**Схема / schema:** `gitex-atlas-entities/v1` · **срез / snapshot:** `2026-12-08` · **часовой пояс / timezone:** `Asia/Dubai`.

Each JSONL line is one independent record. Search `name`, then `aliases`; narrow ambiguous matches using `organisation_labels`, `public_roles`, `sessions` and source URLs. Open `paths.ru` or `paths.en` from repository root; the same path can contain both languages. Labels and titles may be original English. Join `relations[].target_id` only within the stated relation type. `catalogue_only` means an individual bio is not yet attached, not that the person is absent from public sources.

Одна строка JSONL — одна запись. Ищите по `name` и `aliases`, различайте тёзок по организации и сессиям. Откройте `paths.ru` или `paths.en` от корня репозитория; двуязычная карточка может быть общей. `catalogue_only` означает, что отдельная биография пока не приложена, а не что данных о человеке нет.

- 648 speaker/character entities, including one explicitly marked synthetic character; 499 with matched session credits, 138 with direct professional sources, one separately sourced synthetic character, and 509 catalogue-only entries. The extracts contain 521 roster rows and 1049 raw session credits before identity linking. / 138 персональных профилей с прямыми источниками, один отдельно подтверждённый синтетический персонаж, 509 карточек только по каталогу; это не число реальных участников.
- Identity keys use normalised name plus affiliation, with explicit aliases for documented matches. Same names under unresolved affiliations stay separate. IDs are deterministic for the published keys; aliases can be added without renaming existing IDs.
- `reported_affiliation` is a source label, not a verified employer, sponsor, attendee or exhibitor. Keep it separate from `listed_exhibitor` and `programme_credit`.
- [Programme CSV](../../extension/agenda-normalized.csv) contains session keys referenced by people. `past_program_only` and `scheduled` are programme states, not proof someone appeared.

## People / Люди

[people-01.jsonl](people-01.jsonl) · [people-02.jsonl](people-02.jsonl) · [people-03.jsonl](people-03.jsonl) · [people-04.jsonl](people-04.jsonl) · [people-05.jsonl](people-05.jsonl) · [people-06.jsonl](people-06.jsonl) · [people-07.jsonl](people-07.jsonl) · [people-08.jsonl](people-08.jsonl) · [people-09.jsonl](people-09.jsonl)

## Organisations / Организации

- [Exhibitor records / Карточки экспонентов](exhibitors.jsonl)
- [Source-checked sponsor profiles / Карточки спонсоров с проверенными источниками](sponsor-profiles.jsonl) — 10 profiles for existing sponsor roster identities, counted separately from exhibitor records. `status` documents a roster role, not attendance or a signed deal. / 10 карточек существующих записей списка спонсоров; не прибавляются к числу экспонентов. `status` подтверждает запись в списке, не явку и не сделку.
- [Reported affiliation labels / Аффилиации из источников] [affiliations-01.jsonl](affiliations-01.jsonl) · [affiliations-02.jsonl](affiliations-02.jsonl) · [affiliations-03.jsonl](affiliations-03.jsonl) · [affiliations-04.jsonl](affiliations-04.jsonl) · [affiliations-05.jsonl](affiliations-05.jsonl) · [affiliations-06.jsonl](affiliations-06.jsonl) · [affiliations-07.jsonl](affiliations-07.jsonl) · [affiliations-08.jsonl](affiliations-08.jsonl)
