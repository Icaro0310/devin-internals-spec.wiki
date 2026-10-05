# devin-internals-spec

A documented map of Devin's local session stores — the CLI `sessions.db`, Desktop `acp-messages/*.db` and `state.vscdb` — plus schema-version detection. Ships as the `devin-inspect` CLI and a PyPI library.

## Why it exists

Every tool here reads Devin's undocumented stores. This repo is the shared source of truth for *where* data lives and *what schema version* a store is on — so the tools don't each guess.

## Install

```bash
pip install devin-internals-spec
# CLI:
devin-inspect schema
```

Requires Python 3.10+ unless noted. Linux, Personal Windows and Corporate Windows are supported; see the repo's platform READMEs for differences.

## Core commands

| Command | What it does |
|---|---|
| `devin-inspect schema` | detect store schema versions |
| `devin-inspect sessions` | list sessions from the local store |
| `devin-inspect health` | sanity-check store readability |

## What it touches

**Reads:** Devin store layout and schema (documented in SPEC).
**Writes:** nothing.

## Limitations

- Spec describes observed internals, which may change with Devin releases — schema-version detection exists for exactly that reason.

---
*Unofficial community project. Not affiliated with Cognition AI. Part of the [devin-* ecosystem](https://github.com/Icaro0310/awesome-devin).*
