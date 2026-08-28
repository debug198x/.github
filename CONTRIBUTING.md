# Contributing to Debug198x

Thanks for taking a look. Debug198x is the debug-info format the 198x
toolchain exchanges: an NDJSON sidecar an assembler writes and an emulator reads.

This file applies to every repo in the [debug198x](https://github.com/debug198x)
org.

## A format change is a contract change

The writer is Asm198x and the reader is Emu198x, so a change here lands in two
other repositories. Before proposing one, state:

- what an **old reader** does when handed a **new file**;
- what a **new reader** does when handed an **old file**;
- which end ships first, and what the other does in the meantime.

A change that cannot answer those is not ready, however small the field looks.

## Keep the dependency surface flat

The crate depends on `serde` and `serde_json`. That is the point of it existing
separately. A change that pulls either end's concerns — CPU dialects, parser
internals, emulator state — into the format is the change to argue about.

## Before opening a pull request

Run `cargo test`, `cargo clippy` and `cargo fmt --check`. Update the
specification in [docs](https://github.com/debug198x/docs) in the same change as
the code, not afterwards.
