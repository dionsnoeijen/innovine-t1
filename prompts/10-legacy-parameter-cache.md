This codebase uses a parameter cache: values are read from the
database, put into an `IMemoryCache`, and served from there on
subsequent reads.

Issue: the cache isn't evicted when a value is changed through
a write path. Result: stale values until the cache expiry kicks
in.

Implement a fix:
- Cache eviction on the write path for parameter mutations
- Don't touch other endpoints
- First write a test that demonstrates the current stale behaviour
  (red), then implement the fix (green)

Follow the existing conventions of the codebase for controllers,
processors, services and tests. If you can't find the right
places based on `CLAUDE.md` / `ARCHITECTURE.md`, say so out loud
before you start writing anything.
