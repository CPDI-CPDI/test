# AIA master table

*[Français](README.fr.md)*

Every Algorithmic Impact Assessment (AIA) published on the Open Government
Portal, rebuilt as linked, analysable tables: the systems assessed, each
submission, every answer given, and the questionnaire itself across all of its
versions. The tables are refreshed every week and published in this repository
for reporting tools such as Power BI.

> **Status: working prototype.** This is a working project of a team at the
> Treasury Board of Canada Secretariat (TBS), under active development. It is not
> an official TBS publication. The [Open Government Portal](https://open.canada.ca/)
> remains the authoritative source for each AIA; where this repository and the
> portal differ, the portal is right. Figures here can change between releases
> as the methods improve.

## Contents

- [Why this exists](#why-this-exists)
- [Using the data](#using-the-data)
- [Reading the data correctly](#reading-the-data-correctly)
- [How the tables are built](#how-the-tables-are-built)
- [Running the pipeline yourself](#running-the-pipeline-yourself)
- [Making changes](#making-changes)
- [Repository layout](#repository-layout)
- [Feedback](#feedback)
- [Licence](#licence)

## Why this exists

Federal institutions complete an AIA under the
[Directive on Automated Decision-Making](https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=32592)
and publish it on the Open Government Portal. Each one is published separately,
as a JSON file, a PDF, or both, against one of ten versions of a questionnaire
whose questions have been added, reworded, renumbered and dropped over time.
Answering "how many Level 3 systems are there?" or "which questions do
departments leave blank?" meant reading assessments one at a time.

This repository turns that collection into a single, consistent set of tables,
derived entirely from the published sources, with nothing typed in by hand.

## Using the data

The tables are in [`published/`](published/), one CSV file per table.

**Point reporting tools at the raw file address**, not the page GitHub shows when
you browse:

```
https://raw.githubusercontent.com/CPDI-CPDI/test/main/published/<table>.csv
```

- **Start with [`_manifest.csv`](published/_manifest.csv).** It lists every
  table with its schema version, columns and row count. If the schema version
  changes, the structure of the tables has changed.
- **[`_last_run.txt`](published/_last_run.txt)** gives the time of the latest
  refresh, for a "data as of" date in a report.
- **[`published/README.md`](published/README.md)** lists every table and
  includes ready-to-use Power Query code.

Files are UTF-8, without a byte-order mark. Written answers contain line breaks
inside quoted fields, so a CSV reader must respect quotes. In Power Query, set
`QuoteStyle = QuoteStyle.Csv`, or a single answer is split across several rows
without any error.

### The main tables

| Table | One row per | Use it for |
|---|---|---|
| `systems` | assessed system (a portal record) | counting systems, departments, current impact level |
| `submissions` | AIA submitted for a system | scores, impact levels, versions, dates |
| `answers` | answer given in a submission | points, answer text, answer patterns |
| `question_coverage` | question in a submission's questionnaire | whether a question was shown and answered; skip rates |
| `questions` | question, tracked across versions | stable question identity |
| `question_map` | question in one questionnaire version | wording, points available, branching, section |
| `question_changes` | question at each questionnaire release | what was added, removed, reworded or rescored |
| `catalog_versions` | questionnaire version | maximum scores, question counts |
| `submission_mitigation_areas` | mitigation area in a submission | consultation, data quality, procedural fairness, privacy |

### How they join

| Key | Joins |
|---|---|
| `og_record_id` | `systems` ↔ `submissions` ↔ `og_records` |
| `submission_id` | `submissions` ↔ `answers`, `question_coverage`, `submission_mitigation_areas` |
| `catalog_version` + `field_name` | `answers`, `question_coverage`, `question_options` ↔ `question_map` |
| `question_uid` | `question_map` ↔ `questions`, `question_changes` |
| `catalog_version` | `submissions`, `question_map` ↔ `catalog_versions` |

## Reading the data correctly

- **Scores follow the Directive's rules.** The current score is the raw impact
  score, reduced by 15% when the mitigation score reaches 80% of its maximum.
  Impact levels I to IV cover up to 25%, 50%, 75% and 100% of the maximum raw
  score for that version.
- **Every score is checked against what was published.** Where a results PDF
  was published beside a JSON file, the PDF's version and scores take
  precedence: a JSON file can keep the version it was started in, while the PDF
  shows the version that produced the published result. `version_source` says
  which one applied.
- **Assessments published only as PDFs are included** once their recomputed
  scores match the scores printed on them (`source_format = PDF`).
- **A system can have several submissions.** Filter on
  `submissions[is_current] = "Y"` to count each system once.
- **Not every question is shown to every department.** Follow-up questions
  depend on earlier answers, and design-phase and implementation-phase
  mitigation questions are alternatives. A blank only counts as skipped where
  `question_coverage[shown] = "Y"`.
- **Question identifiers do not change.** `question_uid` and `section_uid` are
  fixed in a committed registry, so a report can filter on them safely.
- **Points available can change between versions.** Some questions are worth
  different points in different versions; compare scores within a version, or as
  a share of the points available.

## How the tables are built

A sequence of Python scripts in [`files/`](files/) rebuilds everything from the
published sources: the AIA records on the Open Government Portal, and the
questionnaire definitions in the
[AIA tool's source repository](https://github.com/canada-ca/aia-eia-js), at every
released version.

| Step | Script | What it does |
|---|---|---|
| 0 | `00_selftest.py` | Checks the pipeline's logic on built-in examples; no network needed |
| 1 | `01_enumerate_portal.py` | Lists AIA records on the portal; downloads JSON files and results PDFs |
| 2 | `02_parse_catalogs.py` | Reads the questionnaire at every released version |
| 3 | `03_bridge_questions.py` | Links questions and sections across versions; applies the registry; records changes between releases |
| 4 | `04_ingest_submissions.py` | Scores each JSON submission and checks it against its results PDF |
| 6 | `06_pdf_only_triage.py` | Identifies the questionnaire version of assessments published only as PDFs |
| 7 | `07_extract_pdf_answers.py` | Extracts answers from those PDFs and validates them against the printed scores |
| 9 | `09_service_crosswalk.py` | Links systems to the GC Service Inventory (optional; needs a crosswalk workbook) |
| 5 | `05_build_workbook.py` | Assembles the Excel workbook used for review |
| 10 | `10_publish.py` | Writes the published tables against their fixed column contracts |
| 11 | `11_weekly_changes.py` | Compares with the previous run; stops a suspicious run; describes what changed |

Run them in this order: 1, 2, 3, 4, 6, 7, 9, 5, 10. Step 5 comes after 7 and 9
because it combines their results. Step 8 builds a parked questionnaire
prototype and is not part of the run.

### Weekly refresh

A GitHub Actions workflow
([`weekly-pipeline.yml`](.github/workflows/weekly-pipeline.yml)) runs every
Monday at 12:00 UTC:

1. It runs the self-test, then the full pipeline.
2. A safety check stops the run before anything is committed if catalog
   versions disappear, submissions drop sharply, or the schema version changes.
3. It commits the refreshed tables, and opens an issue labelled
   `new-submission` when submissions are added, change or are withdrawn.

It can also be started by hand from the **Actions** tab.

## Running the pipeline yourself

You need Python 3.12, `pdftotext` (from poppler-utils) and two Python packages:

```bash
sudo apt-get install -y poppler-utils
python -m pip install openpyxl pypdf
```

Then, from the `files/` folder:

```bash
python 00_selftest.py
for step in 01_enumerate_portal 02_parse_catalogs 03_bridge_questions \
            04_ingest_submissions 06_pdf_only_triage 07_extract_pdf_answers \
            09_service_crosswalk 05_build_workbook 10_publish; do
  python "$step.py"
done
```

Steps 1 and 2 need internet access. The scripts work whether they sit directly
in the working folder or in a `scripts/` subfolder.

## Making changes

- **The self-test must pass.** It runs first in every weekly run. Add a check
  for any bug you fix, so it cannot come back.
- **The published columns are a contract.** [`files/contracts.py`](files/contracts.py)
  is the authority. Adding a column at the end of a table, or adding a new
  table, is safe. Renaming, reordering or removing a column changes the schema
  version, and the weekly run will refuse to publish it. Such a change is made
  and published by hand.
- **Commit the registry.** [`files/registry/`](files/registry/) fixes the
  question and section identifiers. If matching rules change, the registry still
  wins, and disagreements are listed in `registry_review.csv` for a person to
  decide. To correct identifiers on purpose, run
  `python 03_bridge_questions.py --rebase-registry` once, review the result, and
  commit it as a single change.
- **Nothing is transcribed by hand.** Every figure must come from the published
  sources through the scripts, so the whole repository can be rebuilt from
  scratch.

## Repository layout

```
.github/workflows/   weekly refresh
files/               pipeline scripts
  data/              intermediate tables and review files
  raw/               downloaded JSON files and PDFs
  registry/          fixed question and section identifiers
  aia_master_table.xlsx   review workbook
published/           tables for reporting tools
```

## Feedback

Questions, errors in the data and suggestions are welcome as
[GitHub issues](../../issues).

## Licence

- **Code:** [MIT Licence](LICENSE).
- **Data:** the AIAs are published by federal institutions on the Open Government
  Portal under the
  [Open Government Licence – Canada](https://open.canada.ca/en/open-government-licence-canada).
  The tables in `published/` are derived from them, and the same licence applies.
