unix like OS provide synchronization artifacts viz. mutex locks and semaphores. Mutexes can be used to synchronize threads only, while semaphores can be used by more than one processes in the system.

In certain situations, what is necessary is a mechanism of mutual exclusion or read write lock achieved via a busy wait instead of putting the calling thread to sleep and waking it upon availability of the artifact. This is so in cases where the expected contention is very less (usually one or two threads occasionally accessing the artifact).

The set of functions listed here are intended for such situations, where it is necessary to programmatically ensure that code is protected against effects of concurrent reads/writes, while the actual concurrency is less.
The implementation of sync in these functions is achieved through usage of std atomic operations.

## Read write lock

A read-write lock is an artifact that allows more than one threads to hold a read lock, while allowing one and only one thread to hold the write lock. Also while one thread is holding write lock, any other thread will not be able to acquire read lock.

***typedef struct ev_rwlock_s* ev_rwlock_type;***


### ev_rwlock_type ev_rwlock_init(ev_rwlock_type s);
	DESCRIPTION:
		Allocates and initializes a new rw-lock artifact
	INPUT:
		void
	RETURN:
		ev_rwlock_type : A new rw-lock artifact.

### void ev_rwlock_destroy(ev_rwlock_type s);
	DESCRIPTION:
		Clears up and frees a previously created lock.
	INPUT:
		ev_rwlock_type s : A lock that has been previously created using ev_rwlock_init
	RETURN:
		void
	void ev_rwlock_destroy(ev_rwlock_type s);

### int ev_rwlock_rdlock(ev_rwlock_type s);
	DESCRIPTION:
		Sets the read lock in the given input rw-lock. This operation prevents
		other threads from locking the same rw-lock for write operation, while 
		other threads wanting a read permission on the same articat are still allowed.
		Read lock cannot be obtained while another thread holds a write lock.
		
		The operation spins until the read lock is attained
	INPUT:
		ev_rwlock_type s: An rw-lock artifact created through ***ev_rwlock_init***
	RETURN:
		0 indicating successful acquisition of lock
	int ev_rwlock_rdlock(ev_rwlock_type s);

### int ev_rwlock_rdunlock(ev_rwlock_type s);
	DESCRIPTION:
		Unsets the read lock (releases the lock) in the given input rw-lock.
		If this is the last thread releasing the lock and if a thread is waiting for write lock
		the waiting thread will acquire write lock after this operation.

	INPUT:
		ev_rwlock_type s: An rw-lock artifact created through ***ev_rwlock_init***
	RETURN:
		0 indicating successful acquisition of lock
	int ev_rwlock_rdunlock(ev_rwlock_type s);

### int ev_rwlock_wrlock(ev_rwlock_type s);
	DESCRIPTION:
		Sets the write lock in the given rw-lock.
		If there are other threads having read/write lock then this operation blocks.
		While one thread is attempting to acquire a write lock, other threads will be prevented
		from further acquiring read/write lock.

		The operation spins until the read lock is attained
	INPUT:
		ev_rwlock_type s: An rw-lock artifact created through ***ev_rwlock_init***
	RETURN:
		0 indicating successful acquisition of lock
	int ev_rwlock_wrlock(ev_rwlock_type s);

### int ev_rwlock_wrunlock(ev_rwlock_type s);
	DESCRIPTION:
		Releases the previously acquired write lock
		This will unblock other threads waiting to acquire read/write lock

		The operation spins until the read lock is attained
	INPUT:
		ev_rwlock_type s: An rw-lock artifact created through ***ev_rwlock_init***
	RETURN:
		0 indicating successful acquisition of lock
	int ev_rwlock_wrunlock(ev_rwlock_type s);

