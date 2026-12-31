# Debug198x

A cross-CPU debug-info format for machines whose toolchains never had one.

`.debug198x` is an NDJSON sidecar carrying a line-to-address map, symbols,
sections and address-space qualifiers. An assembler writes one beside its output;
an emulator or debugger reads it and can then offer source-level breakpoints and
symbolised disassembly for a 6502, a Z80 or a 68000 — the kind of thing their
original tooling never provided.

The format is deliberately owned by neither end of the exchange. A debugger that
wants symbol names should not have to build an assembler, its parser and its CPU
dialects to get them, so the crate depends on `serde` and nothing else.

## Repositories

- **[debug198x](https://github.com/debug198x/debug198x)** — the format and its
  reference crate.
- **[docs](https://github.com/debug198x/docs)** — the format specification.
- **[dap](https://github.com/debug198x/dap)** — a debug adapter, so an editor
  such as VS Code can set breakpoints, step and read values in a program running
  in Emu198x. The first version debugs 48K Spectrum programs.

## Part of the 198x family

Written by [Asm198x](https://github.com/asm198x), read by
[Emu198x](https://github.com/emu198x). It exists as its own project because a
contract between two tools belongs to neither of them.

## Foundations

Every project in the 198x family shares three documents: [why it exists](https://github.com/debug198x/.github/blob/main/MANIFESTO.md), [the principles it decides by](https://github.com/debug198x/.github/blob/main/PRINCIPLES.md), and [how it works on a subject](https://github.com/debug198x/.github/blob/main/PRACTICE.md).
