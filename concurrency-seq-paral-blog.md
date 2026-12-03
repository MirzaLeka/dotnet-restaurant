# Sequential, Concurrent and Parallel

https://heyakki.medium.com/sequential-vs-concurrent-vs-parallelism-87d1907e5be0
https://medium.com/@amitkumaryadav27/synchronous-asynchronous-sequential-concurrent-and-parallel-484edbbdb3dd

### Definition
* **Sequential** - executing tasks one after the other in a strict, linear order.
* **Concurrent** - executing multiple tasks at the same time by interleaving them.
* **Parallel** - executing multiple tasks truly simultaneously using multiple processors (cores) or threads.

## Sequential processing

Does async mean that things will ocurr faster?
It will actually be slower than sequential because you'll have to swap the threads.

but then why do you use async?
- to delegate operations that take longer time to different threads.

so your main thread can keep accepting new requests while things are processing in the back.

that's also why you shouldn't use async where it is not necessary (e.g. task run console log or for loop). this
will still ocurr on the separate thread, bu it's bad practice, because you're wasting resources that could be put to better use.
async is meant to be used with I/O and network operations.

With concrrency, it appears as if it's one thread involved. Instead you're ussing multiple threads, but the code runs sequentially.

behind the scenes the continuation occurs on any available thread

### async bez await ili log prije timeout-a i poslije

### Max degree of paralellissm

Is bigger always better?


## Race conditions

Ths ocurrs when multiple threads attempt to access the same resources at the same time.
One thread might be reading, another might do the writing and the end result doesn't add up.

Thread-safe mechanisms:
- pure functions, immutable collections and objects, locks

Locks go against everythng



## Key takeaway
The deciding factor between sequential, concurrent or parallel should be the benchmark.


### General rule of thumb
* if you need to process the task immediately or if you're processing several smaller iterations, stick with seqential, as it will give fastest performance with mnimum resources
* if ypu're working with I/O or network requests, go concurrent
* if you're working with large set of cpu-boun tasks, use parallel

---------------

Sequential: Tasks are completed one at a time. The first task must finish entirely before the next one starts.
Analogy: Reading books from a list one by one.
Computer Science: A basic script that executes line 1, then line 2, then line 3.

---

Concurrent: Multiple tasks are in progress at the same time, but not necessarily at the exact same instant. The system rapidly switches between tasks, giving the illusion of simultaneous execution.

Analogy: A single cook chopping vegetables, then stirring a pot, then chopping more vegetables—juggling multiple steps by taking turns.Computer Science: Handling multiple network requests on a single-threaded server by pausing for I/O waits and jumping to another task

---

Parallel: Multiple tasks literally execute at the exact same moment on distinct processors or CPU cores.

Analogy: Two chefs working in the same kitchen, cooking two different dishes simultaneously.

Computer Science: Splitting a massive matrix calculation across a 16-core processor to speed up the overall runtime.