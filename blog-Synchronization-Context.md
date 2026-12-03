# Task Synchronization

In previous part we learned about asynchronous programming in C# using the built-in Task library.
Even with a wide range of async operations, the language supports a range of synchronous alternatives.

- `Task.Wait()` - Synchronous version of `Task.Delay()`
- `Task.WaitAll()` - Synchronous version of `Task.WhenAll()`
- `Task.WaitAny()` - Synchronous version of `Task.WhenAny()`
- `Task.Result()` - Synchronous version of `await Task`
- `Task.GetAwaiter.GetResult()` - Synchronous version of `await Task.Content.ReadAsAsync`.

## HTTP Client

## Parallel Execution

The `Task.WaitAll()` is synchronous version of `Task.WhenAll()`. It's used to run multiple tasks in .
The following code is going to run two tasks synchronously (near-parallel) in the same thread:

```cs
	internal class Program
	{
		static void Main(string[] args)
		{
			Console.WriteLine($"Current Thread: {Environment.CurrentManagedThreadId}");

			var t1 = Task.Run(() => {
				Console.WriteLine("Running task 1");
			});
			var t2 = Task.Run(() => {
				Console.WriteLine("Running task 2");
			});

			Task.WaitAll(t1, t2);

			Console.WriteLine($"Current Thread: {Environment.CurrentManagedThreadId}");

			Console.ReadLine();
		}
	}
```
#### Output:

```cs
Current Thread: 1
Running task 1
Running task 2
Current Thread: 1
```

If we swap the synchronous method to the async one we should get the same result back running asynchronously:

```cs
	internal class Program
	{
		static async Task Main(string[] args)
		{
			Console.WriteLine($"Current Thread: {Environment.CurrentManagedThreadId}");

			var t1 = Task.Run(() => {
				Console.WriteLine("Running task 1");
			});
			var t2 = Task.Run(() => {
				Console.WriteLine("Running task 2");
			});

			await Task.WhenAll(t1, t2);

			Console.WriteLine($"Current Thread: {Environment.CurrentManagedThreadId}");

			Console.ReadLine();
		}
	}
```

### Output:

```cs
Current Thread: 1
Running task 1
Running task 2
Current Thread: 11
```

Everything seems alright at first glance, but wait why did the threads change? - This is due the `async-await`.
While the `async-await` makes you feel like the operation started and completed on the same thread, the underlying framework is actually using multiple threads concurrently.

```cs
			Console.WriteLine($"Current Thread: {Environment.CurrentManagedThreadId}"); // 1

			await Task.Delay(1000);

			Console.WriteLine($"Current Thread: {Environment.CurrentManagedThreadId}"); // 10
```

The operation started on one thread and continued to any other thread that's available in the threadpool. This is what makes I/O operations in ASP .NET Core non-blocking.


## 🔄 SynchronizationContext
Up to this point, we’ve seen that `await` can resume on a different thread than the one that started the operation. But that raises a question: what if we need to stay on the same environment (thread)?

Take this example:

```cs
    label.Text = "Click to start";

    await SomeAsyncOperation();

    label.Text = "Finished!";
```

The automatic switch caused by the `await` will lose the execution context and throw an exception.
That's why it's absolutely crutial for UI applications (such as WPF or Winform) to remain in the UI thread before an after the operation.

The naive way would be to always rely on synchronous operations.

```cs
    label.Text = "Click to start";

    Task.Result;

    label.Text = "Finished!";
```

With this, all operations will be executed on the same thread. This avoids dealing with `async-await`, but creates a different problem. The UI freezes until the operation completes.

Enter **SynchronizationContext**.
The SynchronizationContext ensures that an asynchronous continuation resumes within the same execution environment (context) in which it was started.

The SynchronizationContext in .NET is an abstraction that manages thread scheduling and ensures that asynchronous task continuations (the code after an await) run in a safe, expected environment

<!-- The **SynchronizationContext** ensures that the operation started on one thread will resume on the same thread. -->
The ASP .NET Core applications do not have SynchronizationContext, which is why there is a switch when we use `await`:

### UI Forms



### DeadLocks
- Wait, Task.Result introduces dead locks.

But then how do you resume on the same thread?

```ConfigureAwait(false)```

While the asynchronous operation (e.g., a web request or file read) runs in the background, the original thread is freed up to do other work.


## Why ASP.NET Core doesn't need Configure Await?
Because there is no SynchronizationContext. The continuation of the awaited task will always on a different thread regardless if we use ConfigureAwait or not.





====
Absolutely, Mirza — you’re at the perfect pivot point. You’ve explained *why* `await` causes a thread switch, and now you want to transition into:

> **SynchronizationContext** — what it is, why it exists, and why ASP.NET Core doesn’t have one.

Here’s a clean, natural transition you can drop directly into your article, with enough depth to satisfy your technical audience and keep the narrative flowing.

---

## 🔄 Enter the SynchronizationContext

Up to this point, we’ve seen that `await` can resume on a *different* thread than the one that started the operation. But that raises a question:

**Why does `await` sometimes resume on the same thread (like in WPF/WinForms), and sometimes on a different one (like in ASP.NET Core)?**

The answer is the **SynchronizationContext**.

### What SynchronizationContext Actually Does

A **SynchronizationContext** is an abstraction that defines *where* asynchronous continuations should run.

- In **WPF / WinForms**, the UI thread must remain single-threaded.
  → Their SynchronizationContext forces continuations back onto the UI thread.

- In **ASP.NET (old .NET Framework)**, each request had a logical thread affinity.
  → Its SynchronizationContext forced continuations back onto the request thread.

- In **ASP.NET Core**, there is *no* SynchronizationContext.
  → Continuations resume on **any available threadpool thread**.

This is why your earlier example prints:

```
Current Thread: 1
Running task 1
Running task 2
Current Thread: 11
```

The continuation after `await Task.WhenAll(...)` is free to run on any threadpool thread — because nothing forces it back to the original one.

### Why ASP.NET Core Removed SynchronizationContext

ASP.NET Core intentionally removed it for three reasons:

1. **Performance**
   No thread affinity → no forced marshaling → fewer context switches.

2. **Scalability**
   Requests don’t “own” a thread → the server can handle far more concurrent requests.

3. **Simplicity**
   The old ASP.NET SynchronizationContext caused deadlocks when people used `.Result` or `.Wait()`.

ASP.NET Core replaced it with a lightweight **ExecutionContext**, which flows things like `AsyncLocal<T>` but does *not* enforce thread affinity.

### A Perfect Bridge Sentence for Your Article

Here’s a clean transition you can paste right after your thread-switch example:

> While `async`/`await` makes asynchronous code look sequential, the continuation after an `await` doesn’t necessarily return to the same thread. Whether it does depends entirely on the **SynchronizationContext**. And here’s the key: **ASP.NET Core does not have one**, which is why continuations freely hop between threadpool threads.

### And then you continue with:

- What SynchronizationContext is
- Why UI frameworks need it
- Why ASP.NET Core removed it
- How `ConfigureAwait(false)` fits into the story
- How ExecutionContext differs from SynchronizationContext

---

If you want, I can help you write the next section in your article — either:

1. **A deep-dive explanation of SynchronizationContext**,
2. **A comparison table (WPF vs ASP.NET vs ASP.NET Core)**,
3. **A code example showing SynchronizationContext in action**,
4. **A polished narrative paragraph that flows from your previous section**,
5. **Or all of the above**.

Which direction do you want to take it?

---
claude
----

Remember the deadlock scenario: your outer code calls .Result on a task, blocking the current thread. The async method inside runs up to its first await, suspends, and schedules a continuation that needs to resume on the captured SynchronizationContext. In WPF, that context is the UI dispatcher — there's only one UI thread, and it's the one blocked waiting on .Result. The continuation can't run because the one thread it needs is occupied. Deadlock.
In ASP.NET Core, there is no SynchronizationContext — it's null. So when the continuation finishes and looks for "where should I resume," it finds nothing. It doesn't need a specific thread; it just gets queued to the thread pool and runs on whatever thread becomes available. The thread that was blocked on .Result is a different thread than the one the continuation runs on — no single thread is required to unblock both sides, so the deadlock condition disappears.
That said — and this is important for interviews — .Result/.Wait() still isn't safe in Core, just "won't deadlock." You're still tying up a thread pool thread synchronously while it waits, which under load contributes to thread starvation. The real lesson is: async code should stay async end-to-end. .Result/.Wait() is a code smell in either platform. ConfigureAwait(false) solves the deadlock risk if you're forced to call async from sync (like in a library), but the better answer is redesigning to avoid that situation altogether.