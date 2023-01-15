## Description

Implementation of datastructures supporting lock-free and wait-free constructs. The implementations are helpful for an application which deals with shared data across threads.


## ev_queue
```
#include <ev_queue.h>

Exposes the Type definitions
typedef struct ev_queue_s *ev_queue_type;
typedef void (*print_qnode_func_type)(void*);
```

### ev_queue_type create_ev_queue();
```
Creates a new ev_queue and initializes it

Paraters:
    none
Return:
    queue: ev_queue_type
```

### void destroy_ev_queue(ev_queue_type);
```
Empties the queue and frees up the memory.

Paraters:
    queue: ev_queue_type
Return:
    none
```

### void enqueue(ev_queue_type ,void * data);
```
Enqueues data at the tail of the datastructure

Paraters:
    queue: ev_queue_type
    data: void*
Return:
    none
```

#### void * dequeue(ev_queue_type );
```
Dequeues one element from the head of the datastructure

Paraters:
    queue: ev_queue_type
Return:
    data: void *, NULL if empty
```

