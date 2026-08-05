# Runtime Specification Reference

The full runtime and installation specification lives at [`runtime/`](../../runtime/README.md) —
pipeline architecture, execution/installation lifecycles, runtime components, per-tool adapters,
a compatibility matrix, error handling, and a future CLI specification.

**This is a specification only — no runtime code exists yet.** Nothing under `runtime/` is
executable; it describes what a host application would need to implement to turn the packaged
skill contracts into a working session. See `runtime/README.md`'s own opening note for the full
scope statement.

## Related Documentation

- [`docs/development/README.md`](../development/README.md) — the extension procedures this
  specification describes a future host application executing.
- [`docs/installation/README.md`](../installation/README.md) — the actual, present-day
  installation guides (per-AI-tool setup), distinct from this forward-looking specification.
