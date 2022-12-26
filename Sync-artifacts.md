unix like OS provide synchronization artifacts viz. mutex locks and semaphores. Mutexes can be used to synchronize threads only, while semaphores can be used by more than one processes in the system.

In certain situations, what is necessary is a mechanism of mutual exclusion or read write lock achieved via a busy wait instead of putting the calling thread to sleep and waking it upon availability of the artifact. This is so in cases where the expected contention is very less (usually one or two threads occasionally accessing the artifact).

The set of functions listed here are intended for such situations, where it is necessary to programmatically ensure that code is protected against effects of concurrent reads/writes, while the actual concurrency is less.


