# GITEX Global & Expand North Star 2026: расширенный слой / extended evidence layer

This is a local working snapshot of public programmes in Dubai, 7–11 December 2026. **Inclusion on a programme is not evidence that a person spoke, that an organisation attended in person, or that a talk happened.** The [base atlas](../README.md) contains the initial curated timeline and specialist directories. The linked [Abu Dhabi Finance Week atlas](https://github.com/loaderxxx/abu-dhabi-finance-week-2026-atlas/blob/main/README.en.md) is a separate event and separate source of evidence.

Это локальный снимок открытой программы Дубая, а не список фактической явки. Для подтверждённых выступлений и состоявшихся объявлений используйте новостную таблицу и репортажи организатора; для программы 9–11 декабря проверяйте расписание повторно.

| File / файл | What it contains / назначение |
|---|---|
| [agenda-normalized.csv](agenda-normalized.csv) | Primary working agenda: 386 distinct sessions after conservative cross-listing deduplication / основной список без очевидных дубликатов |
| [agenda-crosslisting-audit.json](agenda-crosslisting-audit.json) | 192 matched cross-listings, exact IDs, inputs and rule / контроль каждого объединения |
| [agenda-session-people.csv](agenda-session-people.csv) | 1,049 named links to raw card keys; for 714 normalized links, use the `speakers` field in the normalized agenda CSV |
| [exhibitors-public-sample.csv](exhibitors-public-sample.csv) | 297 public exhibitor cards across 40 listed countries, with individual profile, pavilion/stand, topics, and map link if supplied |
| [exhibitor-website-enrichment.csv](exhibitor-website-enrichment.csv) | 27 external websites taken from named official exhibitor cards, join on exhibitor_id |
| [exhibitor-coverage.json](exhibitor-coverage.json) | 24 alphabetical pages plus 25 public keyword searches; this sample is not the full directory |
| [news-reviewed.csv](news-reviewed.csv) | 22 sourced fact/notice entries, dates in Gulf time where known, short Russian summaries |
| [media-and-programmes.csv](media-and-programmes.csv) | 12 original links, including newsrooms, public programmes, photo/film listings and notes on reuse |
| [coverage-check.json](coverage-check.json) | Structural checks, counts and known gaps |

**Status / статусы:** agenda **past_program_only** = past date with an official programme, occurrence not independently established; **scheduled** = listed future slot as of collection. **official_recap** and **signed_agreement** in news refer to specific releases or recap, not blanket confirmation of every nearby event. GITEX 11 December returned zero cards in the primary official agenda response; it does not mean the expo is closed or AWS Build Day cancelled. Separate [AWS training](https://www.gitex.com/aws-training) and [side events](https://www.gitex.com/beyondthehalls-side-events) cover the remaining day. All programme times are Asia/Dubai (UTC+4), subject to change.

The two organisers cross-list Expand North Star cards. A merge required identical title, local date, start/end, one unique pairing and the corresponding named stage embedded in GITEX's venue metadata. Both official source URLs and underlying keys survive. Participants, session roles and organisations are as published, not inferred. No named professional volunteer register was found in the accessible sources; zero volunteer entries means unverified, not no volunteers. Closed and approval-only streams are indexed by their public links only.

## Читать в атласе / Read in the atlas

[Программа](../atlas/programme.ru.md) · [Programme](../atlas/programme.en.md) · [Люди](../atlas/profiles.ru.md) · [People](../atlas/profiles.en.md) · [Организации](../atlas/organisations.ru.md) · [Organisations](../atlas/organisations.en.md) · [Медиа](../atlas/media.ru.md) · [Media](../atlas/media.en.md)

## Cross-atlas leads / Темы для сопоставления

- **Sovereign AI and capital**: GITEX opening coverage and Khazna/G42 distinguish capacity under commissioning from commitments and forecasts. ADFW discussions of capital deployment and asset management can be compared, not assumed to finance those facilities.
- **Regulated uses of AI**: Dubai CourtX and TAMM are deployments/showcases in adjacent public sectors; compare ADFW’s finance/regulatory agenda for procurement, safeguards, operational ownership and supervised decision-making. Do not equate products or legal frameworks.
- **Digital assets and trust**: distinguish GITEX digital-assets tracks (industry show) from ADGM/FSRA announcements (regulatory source). Tag proposals, memoranda, signed agreements and implemented rules separately.
- **Pipeline versus delivery**: verified MoUs and press releases are not revenue, product launch or cash coming in. Use event and announcement dates separately and link exact entities, avoid matching speakers by first/last name alone.

The collectors only used public catalogue/day-tab requests already made by the organisers' pages; no login, bypass, private attendee access, networking action, or secrets. Only names, professional roles, organisation and programme facts are saved. No bios, transcripts, photos, protected files or private contact info copied. The exhibitor collector is bounded; request pacing intentionally follows ordinary site behaviour. Review reuse terms and keep media as original links unless licensed. This published extension contains the selected source-linked datasets, rather than raw programme dumps.
