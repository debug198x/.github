# Debug198x — org container

> Read [`PRINCIPLES.md`](.github/PRINCIPLES.md) first. [`MANIFESTO.md`](.github/MANIFESTO.md) is why the project exists.

This folder is the org container for the **`debug198x` GitHub organisation**. It is not a Git repo; each child folder is an independent repo with its own remote. Commit inside the repo that owns the file.

Debug198x owns the `.debug198x` debug-info format: an NDJSON sidecar Asm198x writes and Emu198x reads. See the 198x family's shared project context (private; not part of this repository) and the binding decision, the 198x family's decision *A format graduates out of the project that first needed it* (private).

## Layout

- [`debug198x/`](debug198x/) — the format and its reference crate.
- [`docs/`](docs/) — the format specification.
- [`dap/`](dap/) — `debug198x-dap`, the debug adapter that lets an editor debug a program running in Emu198x. It has its own release cycle and is not part of the format.
- `debug198x.github.io/` — the public site.
- `.github/` — this repo: org profile, community-health files, and the three shared foundation documents.

## The constraint to protect

The format is owned by neither end of the exchange, which is why it is a project rather than a module. A change to it lands in two other repositories, so treat a field addition as a contract change: say what an old reader does with a new file, what a new reader does with an old one, and which end ships first.
