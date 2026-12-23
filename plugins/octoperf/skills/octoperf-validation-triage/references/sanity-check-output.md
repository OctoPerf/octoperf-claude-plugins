---
name: octoperf-validation-triage/references/sanity-check-output
description: Read when sanity_check_virtual_user returns an entry, to map its level and message to the fix that clears it, before the first validation run.
---

# Sanity-check output reference

`sanity_check_virtual_user` runs *before* the first validation. Its output is
a flat list of `(level, message)`. ERROR entries block validation, WARNING /
INFO entries don't. Mapping the canonical messages to fixes:

| Level   | Message                                   | What it means                                          | Fix                                                                           |
|---------|-------------------------------------------|--------------------------------------------------------|-------------------------------------------------------------------------------|
| ERROR   | A file is missing for CSV variable        | A CSVVariable points at a file not uploaded            | `upload_project_file`, or `patch_virtual_user` to repoint the variable        |
| ERROR   | CSVVariable has conflicting column names  | Two CSVVariables share a column name                   | Prefix one variable's columns; `patch_virtual_user`                           |
| ERROR   | JSR223Action is empty                     | Empty script generates only noise logs                 | Delete the action or fill the script (`patch_virtual_user`)                   |
| ERROR   | No Server Found                           | A request points at a deleted HTTP server              | `list_http_servers_by_project` → recreate or repoint via `update_http_server` |
| ERROR   | Cyclic Dependency Detected!               | A fragment references itself (directly or indirectly)  | Break the cycle with `patch_virtual_user`                                     |
| WARNING | Clear Cookies before recording …          | Recorded cookies may leak invalid session ids          | Remove `Cookie` headers in the relevant requests                              |
| WARNING | Empty file for CSVVariable                | The uploaded CSV parsed to zero rows                   | Re-upload a properly-encoded UTF-8 file                                       |
| WARNING | End Of Value Policy is 'Stop VU'          | Test will end abruptly when the CSV is exhausted       | Confirm with user; otherwise switch policy to Recycle / Continue              |
| WARNING | file is missing for POST request          | A multipart POST references a file not in `/resources` | `upload_project_file` (no path prefix; OctoPerf adds `/resources/` itself)    |
| INFO    | Host header and server host are differing | Some servers reject mismatched Host headers            | Search-and-replace the Host header if the target rejects                      |
| INFO    | Using a JMeter generic action             | Imported a raw JMeter element; double-check its config | None unless behavior is unexpected — JAR plugins go under `/lib/ext`          |
| INFO    | XXX sec thinktime is high                 | A recorded pause is unusually long                     | Trim the thinktime if the duration would harm the test                        |
| INFO    | xxxxx should have a name                  | Unnamed element renders as "Unnamed" in reports        | Rename via `patch_virtual_user`                                               |
| INFO    | xxxxx is empty                            | Empty controller / logic action that won't execute     | Delete it                                                                     |
| INFO    | HTTP Action has empty query parameter     | Imported a stray query param with no name / value      | Remove the parameter via `patch_virtual_user`                                 |

Apply the ERROR fixes first — validation is blocked until those clear.
