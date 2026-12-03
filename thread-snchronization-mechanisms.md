## Union of two thread-safe operations is not thread-safe

| | Mechanism | Purpose |
|---|---|---|
| `lock`/`Monitor`/`Mutex` | Block access | Protect a critical section |
| `Semaphore`/`SemaphoreSlim` | Limit access | N concurrent operations |
| `ThreadLocal<T>` | Isolate per thread | No sharing needed |
| `AsyncLocal<T>` | Isolate per async flow | No sharing, async-safe |
| `Interlocked` | Atomic CPU operations | Single-variable thread-safe updates, no blocking |

[ThreadStatic] - attribute indicatse that the static field is unique for each thread
private static Random _random

Random is not thread-safe class.