### Solution structure

| Project | Role |
|---|---|
| `ChannelMediator.Contracts` | Public interfaces & types (`IRequest<T>`, `IRequest`, `INotification`, `Unit`) — no dependencies |
| `ChannelMediator` | Core engine: `Mediator`, handler wrappers, pipeline behaviors, DI registration |
| `ChannelMediator.AzureBus` | Azure Service Bus transport integration |
| `ChannelMediator.RabbitMQ` | RabbitMQ transport integration |
| `ChannelMediator.Tests` | xUnit tests |
| `ChannelMediator.Performance` | BenchmarkDotNet benchmarks |
| `Samples/*` | Console, Blazor, and messaging sample apps |

### Key abstractions

- **`IRequest<TResponse>`** — query that returns `TResponse`
- **`IRequest`** — command (no return value); extends `IRequest<Unit>`
- **`IRequestHandler<TRequest, TResponse>`** — handler for queries
- **`IRequestHandler<TRequest>`** — handler for commands; extends `IRequestHandler<TRequest, Unit>` via default interface method (DIM) to avoid reflection
- **`IPipelineBehavior<TRequest, TResponse>`** — middleware interceptor
- **`INotification` / `INotificationHandler<T>`** — pub/sub fan-out

### Architecture decisions already made

- `IRequestHandler<TRequest>` inherits `IRequestHandler<TRequest, Unit>` with a DIM that bridges `Handle` → `Unit.Value`. This eliminates runtime reflection in `RequestHandlerWrapper`.
- Command handlers are registered under both `IRequestHandler<TRequest>` and `IRequestHandler<TRequest, Unit>` (forwarding registration) so the wrapper resolves them directly.
- Handler deduplication: the first handler registered for a given request type wins; subsequent registrations for the same type are ignored. Assembly declaration order matters.
- No `ConfigureAwait` — plain `await` everywhere.
