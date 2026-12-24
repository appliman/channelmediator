### Performance first

- Prefer `ValueTask` / `ValueTask<T>` for hot paths.
- Avoid allocations: use `Span<T>`, `Memory<T>`, pooling, and stack-allocated buffers where measured.
- Stream large payloads — never buffer entire bodies.
- Async end-to-end; never block with `.Result` or `.Wait()`.
- Profile before optimizing; use BenchmarkDotNet for micro-benchmarks.

### Async rules

- All async methods end with `Async` (except interface `Handle` methods for MediatR compat).
- Always pass `CancellationToken` through the entire call chain.
- No `ConfigureAwait` calls — plain `await` only.
- No fire-and-forget; if timing out, cancel the work.
- Default to `Task`; use `ValueTask` only when measured to help.

### Design rules

- No reflection at runtime in the hot path. Prefer generics, DIM, or compile-time patterns.
- Keep the Contracts project dependency-free.
- Least-exposure: `private` > `internal` > `public`.
- No unused parameters or methods.
- XML doc comments on all public APIs.
- Follow existing code conventions and naming.
