---
name: octoperf-katalon-migration/references/unconverted-project
description: Read when the unconverted list reports a DATA_FROM_DATABASE, DATA_OUTSIDE_PROJECT, DATA_MISSING, DATA_ITERATION, GLOBAL_IN_OTHER_PROFILE, FILE_TO_PROVIDE, UPLOAD_NAME_TAKEN, SUITE_LISTENER, BDD_FEATURE, MOBILE_TEST_CASE, WINDOWS_TEST_CASE, UNREADABLE_FILE or UNREADABLE_SCRIPT entry, to bring the data in, pick the profile, provide the file, move the setup that matters or open the file.
---

# Unconverted project

## `DATA_FROM_DATABASE`, `DATA_OUTSIDE_PROJECT`, `DATA_MISSING`, `DATA_ITERATION` — bring the rows in

- A data file read from a database, or from a path on its author's machine,
  or with no rows in the project: get the rows from the user as a CSV file,
  `upload_project_file`, then `create_csv_variable` on it.
- `DATA_ITERATION`: the suite reads a range or chosen rows; OctoPerf reads
  every row of a CSV variable. Trim the file to the rows meant.

## `GLOBAL_IN_OTHER_PROFILE` — import with that profile

The entry's `path` is the profile file that declares the variable, and its
`detail` is the variable's name. The lines that read it are listed on their
own, and they convert once the import uses that profile: pass its name as
`profile`, and the entry goes away. When several profiles declare the same
name, there is one entry per profile: ask the user which one the load test
runs with, then import with that profile.

## `FILE_TO_PROVIDE` — provide the file

A step uploads a file the archive does not hold: a `WebUI.uploadFile` of a
file on the author's machine, or a file part of a request object. The
entry's `path` is the script or the request object, its `line` the step
(`0` for a request object) and its `detail` the file's name. The step is
converted anyway and reads the file from the project under that name, so it
runs once the file is there. Ask the user for the file, then upload it with
`upload_project_file` under exactly that name: the POST's Content-Disposition
filename is the stored name, bare, with no folder. A file the archive holds
never gives this entry: the import saves it with the project.

## `UPLOAD_NAME_TAKEN` — rename one file

Two files of the archive share a bare name, and the project stores one file
per name: the first is kept, so the step that uploads the other one sends the
first file's content. The entry's `path` is the script or the request object,
its `line` the step (`0` for a request object) and its `detail` the shared
name. Rename one of the two files in the Katalon project, and the step that
uploads it, then import again. Or keep both names: upload the other file under
a new name with `upload_project_file`, then change the step's file name to
match.

## `SUITE_LISTENER` — move the setup that matters

A suite hook, `@BeforeTestSuite` or `@AfterTestSuite`, runs once per
suite in Katalon. A load test has no suite, so the hook does not run in
it. If its setup matters (a login, a data creation), move it into the
virtual user, or run it once before the test. A hook that only reports
is never listed.

## `BDD_FEATURE`, `MOBILE_TEST_CASE`, `WINDOWS_TEST_CASE` — say so

Not imported. A Cucumber feature runs through step definitions that only
Katalon executes: if a feature describes a journey worth loading, write it
as a Katalon test case first, or directly as a Playwright spec. A test case
calling `CucumberKW` runs a feature the same way, and setting
`CucumberKW.GLUE` in a hook has no effect. A mobile or desktop test case
has no OctoPerf counterpart.

## `UNREADABLE_FILE`, `UNREADABLE_SCRIPT` — open the file

A file the parser refused, or a Groovy text it could not read. Open the
file at `path`: if it is part of a journey the user chose, rewrite that part
by hand.
