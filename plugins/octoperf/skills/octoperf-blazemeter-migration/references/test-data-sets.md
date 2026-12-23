---
name: octoperf-blazemeter-migration/references/test-data-sets
description: Read when a BlazeMeter test has dependencies.data, its Test Data Model, or a CSV its JMX already declares, to see which of the three data cases applies, and what to check, before any variable or data file is created.
---

# 6. Test data sets

A test's `dependencies.data` (from `GET /api/v4/tests/{testId}`) is a
BlazeMeter Test Data Model. Read it before acting: it decides which of
three cases you are in, and two of them need no work at all.

## First, look at what the import already did

**A JMeter script usually declares its own CSV.** If the `.jmx` holds a
`CSVDataSet`, `upload_jmx_virtual_user` has already created the matching
OctoPerf variable — with the column names **the script actually
substitutes**. Call `list_project_files` and `list_variables` after the
*4. Bring each test across* section and before creating anything.

Creating a second variable over the same file is a real defect, not
untidiness: `sanity_check_virtual_user` reports *"File x.csv is used by
multiple csv variables. This can lead to unpredictable behavior."*

**The `.jmx` wins over the data model.** The two name their columns
independently, and only the script's names are referenced by its
requests. A test whose TDM model maps `user1, pass` while the
`CSVDataSet` declares `variableNames = login,password` resolves
`${login}` and `${password}` at runtime — `${user1}` appears nowhere.
Grep the script before trusting a name from the model.

## Then, the three cases

| `dependencies.data` | What to do |
|---|---|
| absent | Nothing — the data files of *4. Bring each test across* are the whole story |
| `datasources[].type == "csv"` naming a file already in `/tests/{id}/files` | **No TDM call.** The CSV is downloadable like any other test file; the model only supplies metadata |
| a generator with no backing file | The data is synthesised at run time — see below |

The middle case is the common one, and the model is worth reading even
when the variable already exists: `targets.*.columnMapping` gives the
column order, `delimiter`, `fileEncoding`, `quoted` and `isHeadless` its
parsing. `isHeadless: true` means **no header row** — pass
`ignoreFirstLine=false`, and do not mistake a first line that looks like
a header for one.

## Only for a real generator: ask first

Materialising synthesised data means calling `tdm.blazemeter.com`. That
is the one call in this migration whose presence in BlazeMeter's
*published* API reference could not be confirmed, and the user's
Perforce agreement requires published APIs only. Offer both, and let the
user choose:

- **Export from the UI** (preferred): the user downloads the data set as
  CSV and hands you the file.
- **Generate via the API**: only if the user says their agreement allows
  it.

Either way, finish with `upload_project_file` then
`create_csv_variable`, and **namespace the variable** — OctoPerf
variables are project-scoped while BlazeMeter data sets are
test-scoped, so two migrated tests using `username` collide silently.
Prefix with the test name and say which VUs now reference a renamed
variable.
