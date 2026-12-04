# file.read

Reads one of the run's files as UTF-8 `text`, a `json_value`, header-keyed CSV
`rows` or `base64`, as `parse_as` says. Only that field of the output is set.

`base64` reads any file, binary or not, so a PDF can be bound to a step that
takes a file's bytes as text - an MCP tool's argument, an HTTP body - without
the sandbox.

## Ports

| Port | Kind | Schema | What it carries |
|---|---|---|---|
| `in` | input | `FileReadInput` | `file` |
| `out` | output | `FileReadOutput` | `text`, `json_value`, `rows` or `base64` |

## What it refuses

The result travels inline to the next step, so a file larger than `max_bytes`
fails with `FILE_TOO_LARGE` before its bytes leave storage. A file that is not
UTF-8, JSON that does not parse, and a CSV row wider or narrower than its header
all fail with `FILE_PARSE_FAILED`, never a partial value. Reading has no side
effect, so the step is `idempotent`.

Base64 is a third larger than the file, and every step's output is bounded by
`WORKFLOW_NODE_MAX_OUTPUT_BYTES` (10 MiB by default). A file over about 7.5 MiB
therefore fails with `NODE_OUTPUT_TOO_LARGE` even when `max_bytes` allows it.
