# Semaphores
Semaphores are used to limit the number of threads that can access a resource concurrently.

There are two methods:
- `WaitAsync()` - asynchronous method that blocks a task from continuing until the semaphore can be entered, without blocking the actual executing thread.
- `Release()` - method that allows a waiting task to continue.

I've created a simple `SemaphoreSlim` that can process just one `(1)` task at the time.

```cs
			var semaphore = new SemaphoreSlim(1);
```

I'll run each in the loop:

```cs
	internal class Program
	{
		static async Task Main(string[] args)
		{
			var semaphore = new SemaphoreSlim(1);
			var tasks = new List<Task>();

			for (int i = 0; i < 3; i++)
			{
				int taskId = i;
				tasks.Add(Task.Run(async () =>
				{
					Console.WriteLine($"{DateTime.Now:HH:mm:ss} - Task: {taskId} enters Semaphore");
					await semaphore.WaitAsync();

					Console.WriteLine($"- {DateTime.Now:HH:mm:ss} - Semaphore closes -");
					await Task.Delay(1000);

					semaphore.Release();
					Console.WriteLine($"{DateTime.Now:HH:mm:ss} - Task: {taskId} exits Semaphore.");
				}));
			}

			await Task.WhenAll(tasks);
			Console.ReadLine();
		}
	}
```

When we run this program, we'll see a distinct task for each iteration inside a loop.
All tasks will enter the semaphore at the same time, but they will be processed one at the time.

### Console output:

```cs
18:11:49 - Task: 0 enters Semaphore
18:11:49 - Task: 2 enters Semaphore
18:11:49 - Task: 1 enters Semaphore
- 18:11:49 - Semaphore closes -
18:11:50 - Task: 0 exits Semaphore.
- 18:11:50 - Semaphore closes -
- 18:11:51 - Semaphore closes -
18:11:51 - Task: 2 exits Semaphore.
18:11:52 - Task: 1 exits Semaphore.
```

How this works under the hood is:
- Start phase (all tasks arrive)
- Process phase (`WaitAsync()` )
- Finish phase (`Release()`)
- The semaphore detects that another task is waiting in line and process it (until done).

We can tweak the concurrency level on the declaration of the Semaphore (`new SemaphoreSlim(x, y)`).
The first number only sets the *initial* count, while the second sets the maximum concurrency level.

```cs
		static async Task Main(string[] args)
		{
			var semaphore = new SemaphoreSlim(2, 4);
			var tasks = new List<Task>();

			// I changed the iteration count from 3 to 8.
			for (int i = 0; i < 8; i++)
			{
				// ... (same as above)
			}

			await Task.WhenAll(tasks);
			Console.ReadLine();
		}
```

This time around, all tasks will enter the Semaphore at once, but only 2 will be processed at the time.

```cs
18:14:11 - Task: 4 enters Semaphore
18:14:11 - Task: 2 enters Semaphore
18:14:11 - Task: 0 enters Semaphore
18:14:11 - Task: 1 enters Semaphore
18:14:11 - Task: 3 enters Semaphore
18:14:11 - Task: 5 enters Semaphore
18:14:11 - Task: 6 enters Semaphore
- 18:14:11 - Semaphore closes -
- 18:14:11 - Semaphore closes -
18:14:11 - Task: 7 enters Semaphore
18:14:13 - Task: 0 exits Semaphore.
- 18:14:13 - Semaphore closes -
18:14:13 - Task: 4 exits Semaphore.
- 18:14:13 - Semaphore closes -
18:14:14 - Task: 2 exits Semaphore.
18:14:14 - Task: 1 exits Semaphore.
- 18:14:14 - Semaphore closes -
- 18:14:14 - Semaphore closes -
18:14:15 - Task: 3 exits Semaphore.
18:14:15 - Task: 5 exits Semaphore.
- 18:14:15 - Semaphore closes -
- 18:14:15 - Semaphore closes -
18:14:16 - Task: 6 exits Semaphore.
18:14:16 - Task: 7 exits Semaphore.
```

## When to use a Semaphore
- Throttling concurrent operations — limiting how many HTTP requests run at once.
- Backpressure on a queue — limiting how many unprocessed messages can pile up, so that a fast producer can't outrun a slow consumer.
- Async thread locks — when you need lock a critical section that contains an `await`, where `lock()` can't be used.


### Throttling API requests with HTTP client
Instead of sending 100s of HTTP requests at the time we can make use of Semaphore to separate requests into batches.

```cs
	private static readonly SemaphoreSlim _throttle = new(10, 10); // max 10 concurrent requests

	public async Task SendRequestAsync(HttpRequestMessage request)
	{
		await _throttle.WaitAsync();
		try
		{
			await httpClient.SendAsync(request);
		}
		finally
		{
			_throttle.Release();
		}
	}
```
Just like above, the next batch of requests doesn't start before the Semaphore releases the current.
With SemaphoreSlim, we can throttle the amount of HTTP requests sent to the server.

**Tip:** If you come across the class `Semaphore` known that `SemaphoreSlim` is a newer and the recommended version.