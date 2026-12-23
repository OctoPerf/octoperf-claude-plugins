---
name: octoperf-katalon-migration/references/unconverted-secrets
description: Read when the unconverted list reports an ENCRYPTED_TEXT, PROTECTED_VARIABLE or SECRET_TO_SET entry, to type the secret value in by hand.
---

# Unconverted secrets

## `ENCRYPTED_TEXT`, `PROTECTED_VARIABLE`, `SECRET_TO_SET` — type the secret in

Katalon stores a password encrypted with its own key, which no import can
read. For `setEncryptedText`, and for a protected profile variable a Web UI
spec reads, the import creates an **empty secret variable** that the spec
reads as `process.env.<name>`: ask the user for the value, then replace the
variable — `delete_variable`, then `create_secret_variable` with the same
name. That typed secret is reported as a `SECRET_TO_SET` entry, which names
the variable to replace. A `setEncryptedText` whose text is a variable, not a
literal, stays as an `ENCRYPTED_TEXT` entry and types nothing, since that
variable holds the ciphertext: create a secret variable with
`create_secret_variable`, ask the user for its value, and type
`process.env.<name>` in place of the comment. A protected profile variable
gets an empty secret on both routes: a request reads it as `${<name>}`.

**A secret written in clear is kept, as a secret.** A profile variable whose
name holds `password`, `passwd`, `secret`, `token`, `apikey`, `credential` or
`authorization` (case, `_` and `-` ignored) and whose value is a literal
becomes a secret variable holding that value, read as `process.env.<name>` in
a spec and `${<name>}` in a request. So does the token of a literal
`Authorization: <scheme> <token>` header of a request object, moved into a
profile variable `authorization` (`authorization2`… for another token).
Nothing to type: tell the user these values now live in OctoPerf's secret
variables.
