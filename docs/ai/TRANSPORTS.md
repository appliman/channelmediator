### Messaging transport performance (Azure Service Bus & RabbitMQ)

- Prefer `ServiceBusProcessor` / `ServiceBusSessionProcessor` over manual `ReceiveMessageAsync` loops — the SDK handles concurrency, prefetch, and back-pressure.
- Set `PrefetchCount` to match expected throughput; avoid zero-prefetch in high-volume scenarios.
- Reuse `ServiceBusClient` and `ServiceBusSender`/`ServiceBusReceiver` instances — they are thread-safe and connection-pooled.
- For RabbitMQ, use `IAsyncBasicConsumer` and keep one channel per consumer; do not share channels across threads.
- Enable publisher confirms (`ConfirmSelect`) for reliable publishing; batch confirms where latency allows.
- Size queues with `x-max-length` / `MaxDeliveryCount` to bound memory; dead-letter instead of requeue on repeated failure.
- Always process messages asynchronously end-to-end; never block the consumer callback.
- Serialize with `System.Text.Json` source generators to eliminate reflection during (de)serialization.
- Use `CancellationToken` through the entire receive → mediator dispatch → ack/nack chain.
- Benchmark transport round-trips separately from mediator dispatch using BenchmarkDotNet.
