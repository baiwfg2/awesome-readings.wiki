https://www.zhihu.com/question/31325454

现摘录如下(灰底文字是问题）：

`Q:one writer, multiple reader , operate on a single int, do we need to use locking to protect int variable ?`

A:


Yes, it is generally necessary to use locking to protect a shared integer variable that is accessed by multiple readers and writers. Without proper
 synchronization, concurrent accesses to the shared variable can result in race conditions, where the final value of the variable depends on the order in
 which the accesses occur. This can lead to unpredictable behavior and bugs in the program.

There are several different types of locks that can be used to protect shared variables in a multithreaded program, including mutexes, reader-writer locks, and atomic operations. The choice of locking mechanism depends on the specific requirements of the program and the characteristics of the shared variable access pattern.

In the case of a single writer and multiple readers operating on a shared integer variable, a reader-writer lock could be a suitable choice. A reader-writer lock allows multiple readers to access the shared variable concurrently, while ensuring that only one writer can modify the variable at a time. This can improve the performance of the program by reducing contention for the lock between readers and writers.

Alternatively, atomic operations can be used to protect the shared variable, which eliminates the need for a lock altogether. Atomic operations guarantee that a read or write operation on the variable is performed atomically, which means that it cannot be interrupted or interleaved with another concurrent operation. This can provide a high degree of concurrency and performance in some cases, but requires careful attention to detail to avoid subtle bugs and race conditions.



`In the case of a single writer and multiple readers, why must use lock ? May reader see half-finished data ?`

Yes, it is possible for readers to see "half-finished" or inconsistent data in a shared variable if proper synchronization mechanisms are not used. This is because concurrent access to a shared variable can result in race conditions, where the order of read and write operations is not guaranteed, and multiple threads can access the variable at the same time.

In the case of a single writer and multiple readers, a race condition can occur when the writer modifies the variable while one or more readers are accessing it. If the readers do not wait for the writer to finish modifying the variable, they may see an inconsistent or incorrect value.

For example, consider a scenario where the writer modifies a shared integer variable x by incrementing its value:


x = x + 1;
If a reader accesses x at the same time as the writer, it may read the old value of x before the writer's modification is complete:


int value = x;  // Reader thread accesses x
If this happens, the reader will see an inconsistent value of x, which is not equal to the final value produced by the writer's modification.

To avoid this problem, it is necessary to use a synchronization mechanism such as a lock to ensure that only one thread can access the variable at a time. By acquiring a lock before accessing the variable, a thread can prevent other threads from modifying it until it is finished reading or writing. This ensures that readers always see a consistent and up-to-date value of the shared variable.


`what if the reader has a loose constraint that it doesn't mind seeing old value ?`


If the reader has a loose constraint and does not mind seeing an old value of the shared variable, then it may be possible to avoid using a lock or other synchronization mechanism in certain cases.

For example, in some scenarios where the shared variable is frequently updated by the writer, but the reader does not need to see the most up-to-date value, a simple solution could be to use a copy of the shared variable for the reader to access. The writer can update the original shared variable, while the reader accesses a copy of the variable that is periodically updated with the latest value. This approach can reduce contention on the shared variable and improve performance, but it does require additional memory to store the copy of the variable.

Another approach is to use lock-free synchronization techniques, such as atomic operations, to protect the shared variable. Atomic operations allow multiple threads to access a shared variable concurrently without requiring locks, by guaranteeing that the read and write operations are atomic and cannot be interrupted or interleaved with other operations. This approach can provide better performance than using locks, but it requires careful attention to detail and is generally more difficult to implement correctly.

However, it's important to note that even if a reader doesn't mind seeing an old value of a shared variable, it's still important to ensure that the value is consistent and correct. Without proper synchronization, the reader may see a corrupted value that can lead to unpredictable behavior and bugs in the program. Therefore, it's generally a good practice to use synchronization mechanisms such as locks or atomic operations to protect shared variables, even if some threads may not require the most up-to-date value.


`for code like this: int var; for (int i = 0; i < 100; i++) { var = i; }. Will reader see corrupted var value ? `

In this particular code snippet, there is no concurrent access to the variable var, so there is no risk of the reader seeing a corrupted value.

The code simply assigns a new value to var in each iteration of the loop, and the final value of var will be the value assigned in the last iteration of the loop. There are no other threads modifying the value of var concurrently, so the reader can safely read the value of var at any point after the loop has finished executing and will get the correct value.

However, it's important to note that in a multithreaded program where multiple threads are concurrently accessing and modifying the value of var, proper synchronization mechanisms such as locks or atomic operations would be necessary to ensure that the reader sees a consistent and correct value. Without proper synchronization, the reader may see a corrupted value that can lead to unpredictable behavior and bugs in the program.

```
one writer thread : int var; for (int i = 0; i < 100; i++) { var = i; }  
many reader thread: for (1) { printf("%d\n", var); }
In this situation, may reader see corrupted value in Intel cpu architecture ?
```

In this scenario, there is a single writer thread that modifies the value of the variable var in each iteration of the loop, and many reader threads that read the value of var in an infinite loop.

Without proper synchronization mechanisms, it is possible for the reader threads to see a corrupted value of var. In particular, on modern Intel CPUs, the processor may use store buffering optimizations that allow stores to be reordered and not immediately visible to other threads.

In this case, it's possible that the writer thread's store operations may be reordered in such a way that the reader threads do not see the most up-to-date value of var. For example, the writer thread may perform all 100 iterations of the loop and store the final value of var in a register or cache line, but not flush the value to main memory. If a reader thread reads the value of var from main memory before the writer thread flushes the final value, it may see a stale or outdated value of var.

To prevent this kind of problem, you would need to use proper synchronization mechanisms, such as locking or atomic operations, to ensure that the write operations of the writer thread are visible to the reader threads in the correct order. For example, you could use a mutex lock to protect the access to the variable var, and have the writer thread acquire the lock before updating var, and have the reader threads acquire the lock before reading var. This would ensure that all writes and reads of var are properly ordered and synchronized, and prevent the reader threads from seeing corrupted values.


`In above situation, what if I define var as volatile int ?`

Declaring a variable as volatile int informs the compiler that the variable may be modified by external factors, such as hardware or other threads, and that the compiler should not optimize away any reads or writes to the variable.

In the scenario you described, using volatile int to declare the variable var may help to prevent some kinds of optimization that could lead to stale or outdated values being read by the reader threads. However, volatile alone is not sufficient to provide thread-safety in the presence of multiple threads accessing the same variable.

In particular, volatile does not provide any synchronization or locking mechanism to ensure that the value of var is consistent and correct across multiple threads. It only ensures that the compiler does not optimize away any reads or writes to the variable. It does not provide any guarantees regarding the order of reads or writes to the variable, or any other aspect of thread-safety.

Therefore, while using volatile may help to prevent some kinds of optimization that could lead to stale values being read by the reader threads, it is still necessary to use proper synchronization mechanisms such as locks or atomic operations to ensure that the value of var is consistent and correct across multiple threads. Without proper synchronization, the reader threads may still see corrupted or stale values of var, even with the volatile qualifier.


`In above situation, define var as volatile int, and allow readers see old value, is lock still needed ?`
`If reader see corrupted value, how does that happend to a single int assignment in Intel cpu ? `

Even if you declare the variable var as volatile int and allow the reader threads to see old values of var, it is still necessary to use a locking mechanism to ensure that the writer thread and reader threads access var in a thread-safe manner.

The volatile qualifier only ensures that reads and writes to the variable var are not optimized away by the compiler. It does not provide any guarantees about the order of reads and writes, or ensure that concurrent accesses to var are properly synchronized. Therefore, without proper synchronization, the reader threads may still see corrupted or inconsistent values of var.

In terms of how a reader thread can see a corrupted value of var in a single int assignment scenario on modern Intel CPUs, it can happen due to the CPU's store buffering optimizations. The CPU may buffer stores in a store buffer before they are actually committed to memory. This can lead to the value of var being updated in the store buffer of the writer thread, but not yet visible in main memory, while the reader thread reads the value of var from main memory.

This can cause the reader thread to see a stale or outdated value of var, even though the writer thread has already updated the value. In some cases, the CPU may also reorder stores, which can further complicate the order of accesses to var by the writer thread and reader threads.

Therefore, to ensure that the writer thread and reader threads access var in a thread-safe manner, it is necessary to use a locking mechanism such as a mutex to ensure that only one thread can access var at a time, and that all accesses to var are properly synchronized.


`'old' doesn't mean 'corrupted' `

You are correct. "Old" values are not necessarily "corrupted" values.

When multiple threads access a shared variable without proper synchronization, there is a risk of "data races" where one thread modifies the variable while another thread is reading or modifying it. This can lead to inconsistent or "corrupted" values being observed by the reader threads.

However, if the program is designed such that it is acceptable for the reader threads to see "old" values of the shared variable (i.e., values that were set by the writer thread at some point in the past, but may not be the most recent value), then this can be achieved without the need for locks or other synchronization mechanisms.

In the scenario you described where there is a single writer thread and multiple reader threads accessing a shared integer variable, if it is acceptable for the reader threads to see "old" values of the variable, then it may be possible to use relaxed atomic operations or memory barriers to ensure that the updates to the variable are properly synchronized between the writer and reader threads. This can potentially provide better performance compared to using locks or other synchronization mechanisms, but requires careful programming and testing to ensure correctness.


`A single assembly write instruction such as MOV or store against a 4 bytes int, can't be interrupted in the middle of running, so from this point, readers won't see "corrupted" value.`

It is true that a single assembly write instruction such as MOV or a store operation against a 4 byte int will generally execute atomically on modern processors. Once the store operation is executed, the new value will be written to the memory location of the int variable and the operation will be complete.

However, even with atomic execution of the store operation, there can still be issues related to memory ordering and visibility across multiple threads.

Modern processors often use various optimization techniques such as store buffering, where writes are temporarily held in a buffer before being committed to memory. This buffering can potentially lead to visibility issues across threads, where a reader thread sees a stale value of the variable due to a delayed write.

Furthermore, in multi-processor or multi-core systems, there can be additional issues related to memory ordering and visibility across multiple threads. For example, in a scenario where multiple cores or processors are accessing a shared variable, a store operation on one core may not be immediately visible to other cores due to various caching and coherence mechanisms.

Therefore, even though a single assembly write instruction may be executed atomically, there can still be issues related to memory ordering and visibility that require proper synchronization mechanisms such as locks, memory barriers, or atomic operations to ensure that the updates to the shared variable are properly synchronized between threads.

