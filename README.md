# Used car import rules by country

What 33 countries ask of a used car imported from Japan: how old it may be, which side the steering wheel is on, inspections before shipping and on arrival, papers, registration, duty and tax. 192 rules from 117 official sources, each with the day it was checked.

Browse and check a car: [autoexport.jp/tools/import-rules](https://autoexport.jp/tools/import-rules)

Data as of 2026-12-28.

## Files

| File | Holds |
| --- | --- |
| `countries/<id>.json` | One country: its rules, their sources and the changes that are coming or have passed |
| `rules.csv` | Every rule, one row each |
| `sources.csv` | Every official source, with the day it was checked |
| `changes.csv` | Dated changes of the rules |
| `datapackage.json` | Description of the three tables ([Frictionless Data](https://datapackage.org/)) |

In the CSV files, a cell with several sources separates them with `|`. Dates are `YYYY-MM-DD`.

## Rules

Each rule has a `kind`:

| kind | Meaning |
| --- | --- |
| `limit` | A car that does not meet it cannot be imported. `requires` says what it demands |
| `permit` | The car comes in only with an approval that most cars do not get |
| `requirement` | A standard the car must meet, proven by a document |
| `inspection` | An inspection or approval test |
| `document` | A paper that goes with the car |
| `step` | Something the importer does |
| `note` | Information that changes nothing |

`stage` says when it applies: `before-shipping`, `arrival` or `registration`. `applies_to` limits a rule to some cars.

In the JSON files, `when` and `require` hold the same conditions as fields: `drive` (`right`, `left`), `use` (`passenger`, `commercial`), `fuel` and `age`. An age is `under` or `from` a number of years, counted by `basis`: `calendar` is the year of arrival minus the year of first registration, `months` the full months between the two days, `month-year` the months without the day. `ageCounted` names another start (`manufacture`, `model-year`) or end (`shipment`, `registration`) where a country counts so. `scope` lists the cars the rules cover; for a car outside it the data says nothing.

## Use and credit

The data is free to use, also commercially, under [CC BY 4.0](LICENSE). Credit it as

> Import rules: autoexport.jp (https://autoexport.jp/tools/import-rules)

and link to the page of the country where you use one country: every row and rule has its address in `page`.

Rules change. Each one names its official source; read it before you ship a car.

## Updates

The sources are checked every week on autoexport.jp, where a change shows first. This repository is updated once a month.

## Countries

| Country | Rules | Checked since | File |
| --- | --- | --- | --- |
| [Australia](https://autoexport.jp/tools/import-rules/australia) | 5 | 2026-12-22 | [countries/australia.json](countries/australia.json) |
| [Bahamas](https://autoexport.jp/tools/import-rules/bahamas) | 3 | 2026-12-23 | [countries/bahamas.json](countries/bahamas.json) |
| [Bangladesh](https://autoexport.jp/tools/import-rules/bangladesh) | 5 | 2026-12-22 | [countries/bangladesh.json](countries/bangladesh.json) |
| [Canada](https://autoexport.jp/tools/import-rules/canada) | 4 | 2026-12-22 | [countries/canada.json](countries/canada.json) |
| [Cyprus](https://autoexport.jp/tools/import-rules/cyprus) | 8 | 2026-12-23 | [countries/cyprus.json](countries/cyprus.json) |
| [Fiji](https://autoexport.jp/tools/import-rules/fiji) | 10 | 2026-12-23 | [countries/fiji.json](countries/fiji.json) |
| [Georgia](https://autoexport.jp/tools/import-rules/georgia) | 4 | 2026-12-24 | [countries/georgia.json](countries/georgia.json) |
| [Germany](https://autoexport.jp/tools/import-rules/germany) | 5 | 2026-12-22 | [countries/germany.json](countries/germany.json) |
| [Greece](https://autoexport.jp/tools/import-rules/greece) | 5 | 2026-12-22 | [countries/greece.json](countries/greece.json) |
| [Guyana](https://autoexport.jp/tools/import-rules/guyana) | 8 | 2026-12-24 | [countries/guyana.json](countries/guyana.json) |
| [Hong Kong](https://autoexport.jp/tools/import-rules/hong-kong) | 5 | 2026-12-22 | [countries/hong-kong.json](countries/hong-kong.json) |
| [Ireland](https://autoexport.jp/tools/import-rules/ireland) | 6 | 2026-12-22 | [countries/ireland.json](countries/ireland.json) |
| [Italy](https://autoexport.jp/tools/import-rules/italy) | 7 | 2026-12-22 | [countries/italy.json](countries/italy.json) |
| [Jamaica](https://autoexport.jp/tools/import-rules/jamaica) | 6 | 2026-12-22 | [countries/jamaica.json](countries/jamaica.json) |
| [Kenya](https://autoexport.jp/tools/import-rules/kenya) | 4 | 2026-12-19 | [countries/kenya.json](countries/kenya.json) |
| [Malaysia](https://autoexport.jp/tools/import-rules/malaysia) | 2 | 2026-12-22 | [countries/malaysia.json](countries/malaysia.json) |
| [Malta](https://autoexport.jp/tools/import-rules/malta) | 6 | 2026-12-22 | [countries/malta.json](countries/malta.json) |
| [Mauritius](https://autoexport.jp/tools/import-rules/mauritius) | 9 | 2026-12-23 | [countries/mauritius.json](countries/mauritius.json) |
| [Mongolia](https://autoexport.jp/tools/import-rules/mongolia) | 6 | 2026-12-24 | [countries/mongolia.json](countries/mongolia.json) |
| [Netherlands](https://autoexport.jp/tools/import-rules/netherlands) | 6 | 2026-12-22 | [countries/netherlands.json](countries/netherlands.json) |
| [New Zealand](https://autoexport.jp/tools/import-rules/new-zealand) | 11 | 2026-12-25 | [countries/new-zealand.json](countries/new-zealand.json) |
| [Nigeria](https://autoexport.jp/tools/import-rules/nigeria) | 3 | 2026-12-22 | [countries/nigeria.json](countries/nigeria.json) |
| [Pakistan](https://autoexport.jp/tools/import-rules/pakistan) | 3 | 2026-12-22 | [countries/pakistan.json](countries/pakistan.json) |
| [St. Kitts and Nevis](https://autoexport.jp/tools/import-rules/saint-kitts-and-nevis) | 2 | 2026-12-23 | [countries/saint-kitts-and-nevis.json](countries/saint-kitts-and-nevis.json) |
| [Saudi Arabia](https://autoexport.jp/tools/import-rules/saudi-arabia) | 7 | 2026-12-22 | [countries/saudi-arabia.json](countries/saudi-arabia.json) |
| [Singapore](https://autoexport.jp/tools/import-rules/singapore) | 7 | 2026-12-23 | [countries/singapore.json](countries/singapore.json) |
| [Sri Lanka](https://autoexport.jp/tools/import-rules/sri-lanka) | 5 | 2026-12-22 | [countries/sri-lanka.json](countries/sri-lanka.json) |
| [Tanzania](https://autoexport.jp/tools/import-rules/tanzania) | 3 | 2026-12-23 | [countries/tanzania.json](countries/tanzania.json) |
| [Trinidad and Tobago](https://autoexport.jp/tools/import-rules/trinidad-and-tobago) | 13 | 2026-12-23 | [countries/trinidad-and-tobago.json](countries/trinidad-and-tobago.json) |
| [Uganda](https://autoexport.jp/tools/import-rules/uganda) | 6 | 2026-12-23 | [countries/uganda.json](countries/uganda.json) |
| [United Kingdom](https://autoexport.jp/tools/import-rules/united-kingdom) | 9 | 2026-12-19 | [countries/united-kingdom.json](countries/united-kingdom.json) |
| [United States](https://autoexport.jp/tools/import-rules/united-states) | 4 | 2026-12-22 | [countries/united-states.json](countries/united-states.json) |
| [Zambia](https://autoexport.jp/tools/import-rules/zambia) | 5 | 2026-12-24 | [countries/zambia.json](countries/zambia.json) |
