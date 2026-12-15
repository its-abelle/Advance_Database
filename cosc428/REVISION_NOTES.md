# COSC 428 Operating Systems Design

Chuka University · CAT revision pack

Read the cheat sheet, then attempt a 30-mark mock before opening its model answers. Mocks 1–4 follow the supplied lectures. Mocks 5–10 draw more heavily on the course outline, additional notes and past papers. The lecturer’s CAT coverage and format have yet to be confirmed.

## Study guide

If your CAT covers the supplied lecture sequence, start with Mocks 1–4. For full-unit revision, work through Mocks 5–10 and use the long answers to practise diagrams and explanations. Each mock is 30 marks with a suggested time of 35 minutes. Confirm the assessed units and format with your lecturer.

| Course outline | Where to practise |
| --- | --- |
| OS concepts, structures, system calls and hardware interface | Mocks 1–2 and long answers A, I |
| Processes, threads and scheduling | Mocks 2, 4, 5 and 7 and long answers A, C, I |
| Synchronization, classical IPC, pipes, sockets and RPC | Mocks 3, 4, 7 and 10 and long answers B, E, J |
| Memory, virtual memory, replacement and segmentation | Mocks 5 and 8 and long answers D, K |
| I/O, disk scheduling, clocks and power | Mocks 6 and 9 and long answers F, I |
| File-system implementation and examples | Mocks 6 and 9 and long answers H, L |
| Multitasking kernel initialization, services, queues and interrupts | Mocks 6 and 10 and long answer I |
| Shared-memory multiprocessing, clusters and distributed algorithms | Mocks 6 and 10 and long answers G, M |
| UNIX/Linux and Windows process, memory, I/O and security case studies | Mocks 2 and 10 and long answers N, O |

## Cheat sheet

### OS services and system calls

*Lectures 1–3 · Mocks 1 and 2*

- The OS abstracts hardware and manages CPU time, memory, storage and devices. Typical design goals include usability, efficiency, protection and the ability to evolve.
- A **system call** is a controlled request for a kernel service. An **API** is the interface a programmer calls, such as POSIX or Java’s standard library. A **protocol** specifies how endpoints format and exchange messages.
- Typical syscall path: user code → library wrapper → syscall instruction → kernel validates arguments and dispatches the handler → return to user mode. Examples include process control, file/device management, information maintenance and communication.
- A **mode switch** changes privilege. A **context switch** saves one execution context and restores another. A quick syscall can return to the same thread.
- A **hardware interrupt** is asynchronous, such as I/O completion. An **exception** is tied to the current instruction, such as divide-by-zero or a page fault. A syscall is intentional synchronous kernel entry.
- A **runtime environment** supports a running program, such as a JVM or CPython. Services can include loading code, managing memory, supplying libraries and handling exceptions.

### OS structures and system types

*Lectures 1, 3 and 4 · Mocks 1 and 6*

- **Monolithic:** core services share kernel space. Direct calls are efficient, but a bad privileged component can compromise the kernel.
- **Layered:** each layer exposes services to layers above and relies on those below. Boundaries help testing, while awkward dependencies and additional layers can increase overhead.
- **Microkernel:** a small kernel handles essentials such as scheduling, low-level memory management and IPC. User-space services improve isolation and add IPC overhead.
- **Loadable modules** extend a running kernel through defined interfaces and generally retain kernel privileges. **Hybrid** systems combine multiple approaches.
- **Multiprogramming** keeps jobs available while others wait. **Time-sharing** uses preemption for interactive responsiveness. **Real-time** systems aim to meet timing deadlines.
- **SMP:** peer processors share memory under one OS. **Asymmetric multiprocessing:** processors have different roles, often with a controlling processor. **Cluster:** networked machines have separate memories and coordinate for availability or throughput.
- A **network OS** exposes services on distinct machines. A **distributed OS** typically aims to present resources across machines as one system.

### Processes, images and PCBs

*Lectures 4–5 · Mock 2*

- A **program** is executable code. A **process** is a running instance with execution state and allocated resources.
- A **process image** includes code, data/heap, stacks and associated control information. Code holds instructions, globals live in data, the heap holds dynamic allocations and stacks hold call frames.
- A **process control block (PCB)** stores identity (PID and parent), CPU state (program counter, registers and stack pointer) and control information (state, priority, mappings, files and accounting).
- **New → Ready:** admission. **Ready → Running:** dispatch. **Running → Ready:** preemption. **Running → Waiting:** block for an event. **Waiting → Ready:** event completes. **Running → Terminated:** exit.
- A blocked process becomes ready when its event completes. It runs after the scheduler dispatches it.

### Scheduling and UNIX process calls

*Lectures 5–6 · Mocks 2 and 5*

- **Long-term:** admits jobs and controls the degree of multiprogramming. **Medium-term:** suspends and resumes processes, often to relieve memory pressure. **Short-term:** frequently selects the next ready task. The **dispatcher** transfers CPU control.
- **FCFS:** oldest ready job first. **SJF:** shortest available burst first. **SRTF/SRTN:** preemptive SJF based on the remaining burst. **Round robin:** each ready job gets up to one quantum before rotating.
- **Turnaround = completion − arrival.** In a CPU-only exercise, **waiting = turnaround − burst**. **Response = first dispatch − arrival**.
- **fork()** creates a child. It returns 0 in the child, the child's PID in the parent and −1 in the caller on failure. Parent and child have separate address spaces, commonly implemented using copy-on-write.
- A successful **exec()** replaces the current process image and preserves its PID. **wait()/waitpid()** collect child status. A **zombie** has exited and awaits collection. An **orphan** is still alive after its parent exits and is adopted by an appropriate system process.

### IPC and synchronization

*Lecture 7 and additional notes · Mocks 3 and 4*

- IPC enables data sharing and coordination. **Shared memory** maps a common region with explicit synchronization for shared updates. **Message passing** uses send/receive through names, ports or mailboxes.
- A blocking receive waits for data. A nonblocking receive returns immediately. Buffer capacity can be zero (rendezvous), bounded or modeled as unbounded.
- A **race** occurs when a result depends on unsynchronized timing. A **critical section** accesses shared state. Its usual correctness requirements are mutual exclusion, progress and bounded waiting.
- A **mutex** protects a critical section and generally has an owner. A **counting semaphore** tracks available units. A **signal** typically notifies a process or thread of an event.
- Bounded buffer with capacity N: set empty=N, full=0, mutex=1. Producer waits on empty, locks, inserts, unlocks, signals full. Consumer waits on full, locks, removes, unlocks, signals empty.
- **Deadlock:** participants are stuck waiting on each other. **Livelock:** participants keep reacting without progress. **Starvation:** one participant is repeatedly denied while others proceed. Deadlock requires mutual exclusion, hold and wait, no preemption and circular wait.

### UNIX pipes and redirection

*Lecture 8 · Mock 3*

- An unnamed UNIX pipe is normally a one-way byte stream. **pipe(fd)** creates **fd[0]** for reading and **fd[1]** for writing. Create it before **fork()** so children inherit the descriptors.
- A shell pipeline connects the producer’s stdout (1) to the write end with **dup2(fd[1], 1)** and the consumer’s stdin (0) to the read end with **dup2(fd[0], 0)**.
- Close copied descriptors after redirection, including the parent’s unused copies. A reader sees EOF after all write descriptors close and buffered data is drained.
- A pipe streams transient data without seeking. A regular file stores persistent bytes and generally supports seeking. A **FIFO** is a named pipe that unrelated processes can open.

### Sockets, RPC and RMI

*Lecture 9 and socket notes · Mock 4*

- An internet socket is a communication endpoint, typically described by protocol, IP address and port. IP addresses route to hosts or interfaces. Ports identify transport endpoints on those hosts.
- TCP server: socket → bind → listen → accept → exchange → close. TCP client: socket → connect → exchange → close. The accepted connection has its own socket. The listener can accept more clients.
- **TCP:** connection-oriented, reliable ordered byte stream. **UDP:** datagrams preserve boundaries, with no built-in guarantee of delivery, order or duplicate suppression.
- **RPC:** the client stub marshals arguments and sends a request naming the procedure. The server stub unmarshals, invokes the procedure and marshals the result. The client stub unmarshals and returns it.
- **Java RMI** invokes methods on remote objects. A remote call can time out after execution. Retrying a non-idempotent operation may repeat its effect unless the protocol handles duplicates.

### Threads and Java coordination

*Lectures 10–11 · Mock 4*

- A **thread** has its own ID, program counter, registers and stack. Threads in a process share code, heap, globals and open files.
- Benefits include responsiveness, resource sharing, cheaper creation/switching in many implementations and parallelism on multiple cores.
- **Many-to-one:** a set of user threads shares a kernel thread, so a blocking syscall can block all and multicore parallelism is unavailable for that set. **One-to-one:** the kernel schedules each mapped thread, allowing parallelism with more kernel overhead. **Many-to-many:** a runtime maps many user threads onto a set of kernel threads.
- Thread pools reuse workers. Deferred cancellation lets a thread reach a safe cancellation point. Pthreads is a POSIX API and does not dictate a single thread mapping.
- In Java, **synchronized** acquires a monitor. **wait()** releases that monitor while waiting and reacquires it before returning. **notifyAll()** wakes waiters, which recheck the condition in a loop. **Thread.sleep()** pauses without releasing held monitors. Thread priorities are scheduling hints.

### Memory, paging and replacement

*Course outline and additional notes · Mock 5*

- A memory manager tracks allocations, assigns and frees memory, translates addresses, enforces protection and supports sharing or paging.
- Fixed partitions can waste space inside a partition (**internal fragmentation**). Variable partitions leave holes between allocations (**external fragmentation**). First fit picks the first usable hole, next fit resumes from the last search position, best fit picks the smallest usable hole and worst fit picks the largest.
- Paging maps equal-size virtual **pages** to physical **frames**. The page table maps page numbers. The offset is unchanged. A TLB caches recent translations.
- In demand paging, a valid access to a nonresident page faults. The OS obtains a frame, loads or initializes the page, updates mappings and restarts the access. An illegal access triggers protection handling.
- **FIFO** evicts the oldest loaded page. **LRU** evicts the least recently used. **Optimal** evicts the page needed farthest in the future. **Thrashing** happens when active working sets exceed available frames and faults dominate.
- **Segmentation** divides addresses into logical variable-length units with base and limit. Fast, small storage sits near the CPU (registers and cache). RAM and secondary storage provide increasing capacity at higher latency.

### I/O, files and kernel design

*Course outline and additional notes · Mock 6*

- **Programmed I/O:** CPU polls and moves data. **Interrupt-driven I/O:** CPU can run other work until the controller signals an event. **DMA:** the driver sets up a device-to-memory or memory-to-device transfer and receives completion notification.
- A **driver** translates OS requests into device operations. A **controller** is hardware that operates the device. **Buffering** absorbs speed differences. **Caching** retains a reusable copy. **Spooling** queues work for an exclusive device.
- Disk scheduling: **FCFS** uses arrival order, **SSTF** picks the closest request, **SCAN** sweeps in both directions and **C-SCAN** services requests in one direction per sweep.
- A file system names and organizes files, controls access, maps files to blocks and manages free space. Contiguous allocation is quick for sequential and random access but complicates growth. Linked allocation grows easily but slows random access.
- A multitasking kernel needs task records, a ready queue, a scheduler/dispatcher, blocking queues, system calls, synchronization and interrupt handlers. Boot initializes memory, interrupt vectors, timer and queues before enabling scheduling.
- Defensive access control checks privileges at the kernel boundary and isolates services and address spaces. File permissions and page protections constrain what each process can access.

### Hardware, boot and protection

*Lectures 1–4 and outline · Mocks 1, 7 and 10*

- In a stored-program system, memory holds instructions and data. The CPU fetches instructions using the program counter, decodes and executes them. Interconnects move data and control signals between CPU, memory and devices.
- A controller exposes registers or buffers. With **memory-mapped I/O**, addresses in a reserved range refer to device registers. The driver uses appropriate access routines and ordering rules.
- Firmware starts a boot path that loads the kernel. The kernel initializes memory management, interrupt handling and devices, then brings up scheduling and starts initial user-space services.
- An **interrupt vector** selects a handler. The handler acknowledges the interrupt and handles urgent work, deferring longer work when appropriate. A **timer interrupt** lets the kernel regain control and track time.
- Syscall arguments can be passed in registers, via memory referenced by a pointer, or by other ABI rules. Common error reporting includes a documented return value plus errno in POSIX wrappers, or language-level exceptions.
- **Mechanism** provides a capability, for example a timer that can preempt a thread. **Policy** chooses how to use it, for example a round-robin time quantum.
- A CPU may report a protection exception on a forbidden memory access, while an arithmetic exception can result from integer division by zero. The kernel chooses the response.

### Scheduling policies and classical synchronization

*Lectures 5, 7 and 10–11, plus outline · Mocks 2, 3 and 7*

- Preemptive scheduling can interrupt a running task. Non-preemptive scheduling waits for it to yield, block or finish. Evaluate policies with throughput, utilization, latency, fairness and deadline misses as appropriate.
- **Priority scheduling** favors high-priority work. **Aging** raises the effective priority of long-waiting jobs. **Multilevel feedback queues** adapt a job’s priority based on its behavior. Very short round-robin quanta raise switching overhead.
- **Priority inversion:** a high-priority task waits on a lock held by a lower-priority task. With **priority inheritance**, the lock holder temporarily inherits the waiting task’s priority.
- A **spinlock** polls and can make sense for short waits on multicore systems. A sleeping lock gives the CPU to another task. Atomic primitives such as test-and-set or compare-and-swap can implement locking, with appropriate memory ordering.
- **Readers–writers:** allow concurrent readers and exclusive writers, with a fairness policy to prevent starvation. **Dining philosophers:** acquiring forks in a global order breaks circular wait. **Producer–consumer:** coordinate data availability and buffer capacity.
- Deadlock **prevention** breaks a necessary condition. **Avoidance** admits allocations only if a safe completion sequence remains. **Detection and recovery** identify a deadlock then reclaim resources or terminate selected work. A cycle in a wait-for graph indicates deadlock when each resource type has one instance.

### Virtual memory implementation

*Outline and additional notes, chapters 12–14 · Mocks 5 and 8*

- The memory hierarchy balances capacity, cost and latency. Read addresses are translated by the **MMU**, using a TLB hit or a page-table lookup. A **TLB miss** can be resolved with a valid resident mapping. A page fault requires kernel handling.
- Typical page-table entry fields include a frame reference, presence and protection flags, and accessed/dirty state. Multilevel tables allocate lower levels only where needed. Larger pages improve TLB reach but can waste memory and increase fault cost.
- **Local replacement** chooses from a task’s frames. **Global replacement** can choose across tasks. Dirty victims may require write-back. Clean file-backed data can often be reloaded from its source.
- **Clock/second chance** clears a set reference bit and moves on, evicting the first eligible frame with a clear bit. **NRU** groups pages by accessed and dirty status. FIFO can exhibit **Belady’s anomaly**, where extra frames cause more faults.
- A **working set** estimates the pages recently needed. When active working sets exceed RAM, reducing multiprogramming or reallocating frames can curb thrashing.
- For a valid segment offset, physical address = segment base + offset. A limit check rejects offsets outside the segment. Paging offers fixed-size placement and segmentation exposes logical regions. Some architectures combine both ideas.
- **Copy-on-write** shares a readable page until a write requires a private copy. **Memory-mapped files** associate file data with an address-space region. Both reuse page-table protection and fault-handling mechanisms.

### Clocks, disks and power management

*Outline and additional notes, chapters 7–10 · Mocks 6 and 9*

- The hardware clock supplies a time reference. OS timers support preemption, accounting, timeouts and timed wake-ups. A **monotonic clock** is suitable for elapsed time. A **wall clock** represents calendar time and may be adjusted.
- For HDDs, access time includes seek, rotational delay and transfer. **SCAN** moves toward an end of the disk before reversing. **LOOK** reverses at the last pending request in that direction. **C-SCAN/C-LOOK** service in one direction, then return to the opposite side.
- SSDs remove mechanical seek and rotational delay. Queueing, request merging where appropriate, device parallelism and write amplification remain relevant.
- **Idle states** save energy when a CPU has no work. **Dynamic voltage and frequency scaling** trades performance against power while processing. Deeper sleep states typically cost more to enter or exit.
- The I/O subsystem can use buffering, interrupts and DMA together. Clock- or device-triggered events can wake a sleeping processor. Power policy should account for deadlines, wake-up latency and device compatibility.
- In a disk problem, state the movement direction, end cylinders and whether return movement is counted. Compute travel as the sum of absolute cylinder differences.

### File system implementation and reliability

*Outline and additional notes, chapters 15–17 · Mocks 6 and 9*

- UNIX-style directories map names to **inode identifiers**. An inode stores metadata and references to file data blocks. An open file description tracks state such as the current offset. A descriptor is the process-facing handle.
- Contiguous allocation can be generalized to **extents**. Linked allocation favors growth. **Indexed allocation** stores block references in a separate structure and supports direct access at the cost of index storage.
- A **hard link** is another directory entry for the same file object. A **symbolic link** holds a path that is resolved when used and can dangle. An object can persist via an open handle after its final name is removed.
- Track free space with a bitmap or free list. Caching speeds reads and delays writes. Delayed writes need explicit synchronization when an application requires durable storage.
- A **journal** records updates for recovery after a crash. Metadata journaling protects metadata consistency, with file data durability depending on the write policy and synchronization. Backups address separate failure cases such as deletion or media loss.
- Linux’s **VFS** provides a common interface across file systems. ext4 is a Linux example. NTFS is a Windows example. Many on-disk designs combine indexing, groups or extents with metadata recovery.

### Multitasking kernel design case study

*Outline and additional notes · Mocks 6 and 10*

- Start with a task table, identifier allocation, a free list, runnable tasks on a ready list, and event-specific wait queues. State changes and queue updates must agree so a ready task is scheduled once and a blocked task cannot run early.
- Specify services and contracts before implementation: create, yield, exit, sleep/wake, send/receive and basic resource management. Document arguments, return values, permitted contexts and whether the caller can block.
- Startup initializes stacks, memory maps, trap vectors, timers, queues and an idle task before enabling preemption. The dispatcher saves/restores context and installs any required address-space state.
- For a blocking receive, check the mailbox and register the wait under the same synchronization used by the sender. This prevents a wake-up from arriving between the empty check and the receiver going to sleep.
- Interrupt handlers should finish time-critical work quickly. A handler can publish completion and make a task ready. The scheduler chooses when to dispatch it under the kernel’s scheduling rules.
- On a single CPU, disabling relevant interrupts briefly can protect state shared with its handler. On a multicore system, synchronizing access across CPUs still requires an appropriate lock or other interprocessor mechanism.

### Multiprocessor and distributed OS design

*Lectures 1 and 9, plus outline · Mocks 6 and 10*

- **UMA** models roughly uniform memory access within a shared-memory machine. In **NUMA**, access is usually faster to memory local to a CPU’s node. Schedulers balance load while trying to preserve cache and memory locality.
- Shared buses are simple but can become bottlenecks. Crossbars support multiple concurrent paths at higher cost. Multistage networks provide a compromise. Shared-memory designs need cache coherence and correct synchronization.
- **SMP** schedules work on peer CPUs. A **cluster** uses networked nodes with separate memory. Parallelism improves potential throughput, while contention, lock overhead and serial work limit speedup.
- A distributed OS may provide access, location, migration or replication transparency. Messages have variable latency. A network partition can create a split view, and a remote timeout alone cannot establish whether a node or operation failed.
- **Lamport logical clocks** increment before local/send events. On receiving a timestamp t, set the local clock to max(local, t) + 1. If A causally precedes B, its timestamp is lower. Equal or ordered clock values by themselves establish no causal relation.
- **Leader election** chooses a coordinator after membership changes or suspected failure. Algorithms depend on timing and failure assumptions. If quorum-based replicas make decisions using a majority, two such quorums overlap. Consensus still requires a protocol beyond the quorum arithmetic.

### UNIX/Linux and Windows case studies

*Outline and additional notes, chapters 18–21 · Mock 10*

| Area | UNIX/Linux example | Windows example |
| --- | --- | --- |
| Process creation | A shell may use fork followed by exec and collect status with wait. | CreateProcess creates a process and its initial thread. The kernel schedules threads. |
| Virtual memory | Per-process mappings, demand paging and copy-on-write on fork. | Per-process virtual address spaces, working sets and mapped files. |
| I/O | File descriptors and the VFS provide common interfaces across file systems and many devices. | The I/O manager routes requests through drivers, commonly using I/O request packets (IRPs). |
| Security | User/group identities, permission bits, ACLs where supported and process isolation. | Access tokens represent user/group identities and privileges. Security descriptors and ACLs control access to objects. |

- **Authentication** establishes identity. **Authorization** checks whether that identity may perform an operation. **Auditing** records security-relevant actions.
- Defensive controls include least privilege, separation of user and kernel modes, memory permissions, isolation, signed software where appropriate, and verification of untrusted inputs at OS boundaries.

## Mock CATs

### Mock 1 · OS design and system calls

*Lectures 1–4 · 35 minutes · 30 marks*

#### 1 [6 marks] Define a system call, an API and a communication protocol. Give one example of each.

1. A **system call** enters the kernel through a controlled interface to request a service, such as reading from a file descriptor.
2. An **API** specifies functions, types or conventions exposed to programmers, such as the POSIX API.
3. A **protocol** specifies message formats and rules between communicating parties, such as HTTP request and response rules.

Award 1 mark for each definition and 1 for each example.

#### 2 [6 marks] Trace a successful user-mode read request through a kernel and back.

1. The application invokes a wrapper and supplies its descriptor, buffer and count.
2. The wrapper arranges the syscall number and arguments according to the ABI.
3. A syscall instruction enters privileged mode and transfers execution to the kernel entry point.
4. The kernel dispatches the handler and validates the descriptor, permissions and destination buffer.
5. The handler obtains bytes and provides the result, possibly after blocking for I/O.
6. The kernel restores the user execution state and returns the byte count to the caller in user mode.

#### 3 [6 marks] Compare monolithic, layered and microkernel organization. Give one design trade-off per approach.

- **Monolithic:** many core services, including drivers, run in one kernel address space. Direct calls are fast, while a driver fault can affect the whole kernel.
- **Layered:** well-defined levels depend on services below them. Easier testing comes with interface and ordering constraints.
- **Microkernel:** scheduling, low-level memory and IPC stay in a small kernel, while many other services run in user space. Fault isolation improves, with extra message and switching costs.

Award 2 marks per approach.

#### 4 [6 marks] Distinguish an interrupt, an exception and a context switch using an example for each.

- A hardware interrupt is asynchronous to the executing instruction. A storage controller can interrupt when a request finishes.
- An exception is caused synchronously by executing an instruction. An integer divide-by-zero is an example.
- A context switch saves a running task’s CPU state and restores another’s. A timer interrupt may cause the scheduler to replace a task whose quantum expired.

Award 2 marks per distinction with example.

#### 5 [6 marks] Give four OS design goals and two services provided by a language runtime.

**Goals:** convenience through hardware abstractions, efficiency through resource utilization, protection through isolation and access rules, and maintainability through clear interfaces. **Runtime services:** code loading and exception handling. Managed memory or standard libraries are other reasonable runtime examples.

### Mock 2 · Processes and UNIX calls

*Lectures 4–6 · 35 minutes · 30 marks*

#### 1 [6 marks] Draw a five-state process model. Label admission, dispatch, timeout, I/O request, I/O completion and exit.

~~~text
New     --admit---------> Ready
Ready   --dispatch------> Running
Running --timeout-------> Ready
Running --I/O request---> Waiting
Waiting --I/O complete--> Ready
Running --exit----------> Terminated
~~~

Award 1 mark per correctly directed, labeled transition.

#### 2 [6 marks] Describe three categories of information in a PCB. Give an example in each category.

| Category | Purpose and example |
| --- | --- |
| Identification | Identifies the process and relationships, for example PID or parent PID. |
| Processor state | Records execution state so the process can resume, for example the PC, registers or stack pointer. |
| Control information | Helps the OS manage and schedule the process, for example ready/blocked state, priority, mappings or open-file references. |

#### 3 [6 marks] A shell launches a command and waits for it. Explain fork returns, successful exec and the parent’s wait.

- fork returns zero to the child and the child’s PID to the parent. On failure it returns −1 in the caller and creates no child. **(3)**
- The child execs the command, replacing its process image and preserving its PID. **(2)**
- The parent waits for and collects the child’s termination status, releasing the zombie entry if the child already exited. **(1)**

#### 4 [6 marks] Compare long-, medium- and short-term scheduling by decision and purpose.

- **Long-term:** decides which jobs to admit, controlling the number and mix of active jobs.
- **Medium-term:** chooses processes to suspend or resume, for example to relieve memory pressure.
- **Short-term:** chooses a ready task to run next, responding frequently to events such as timer expiry or blocking.

#### 5 [6 marks] Name four process image elements or regions. Distinguish an orphan from a zombie.

Code stores instructions. The data region stores global/static variables. The heap holds dynamic allocations. A stack stores call frames and local variables. **(4)**

An orphan is a live child whose parent exited. A zombie has terminated but still has an exit status awaiting collection. **(2)**

### Mock 3 · IPC, pipes and synchronization

*Lectures 7–8 · 35 minutes · 30 marks*

#### 1 [6 marks] Compare shared memory with message passing by mechanism, synchronization and typical use.

| Criterion | Shared memory | Message passing |
| --- | --- | --- |
| Mechanism | Processes access the same mapped region. | Send and receive transfer messages via an IPC mechanism. |
| Synchronization | Processes explicitly coordinate access, for example with a mutex. | Blocking or rendezvous calls can coordinate delivery. Applications still manage shared protocol state. |
| Typical use | Fast exchanges of common data on one system. | Isolated address spaces and networked services. |

#### 2 [6 marks] Explain how a shell connects a producer’s stdout to a consumer’s stdin and ensures the consumer sees EOF.

1. The parent calls pipe to obtain a read end and a write end.
2. It forks both children so they inherit the descriptors.
3. The producer duplicates the write end onto descriptor 1.
4. The consumer duplicates the read end onto descriptor 0.
5. Each child closes its original pipe descriptors after duplication, then runs its command. The parent closes both ends before waiting.
6. EOF occurs after the final write descriptor closes and the consumer drains buffered bytes.

#### 3 [6 marks] Design a bounded producer–consumer buffer with three semaphores. Give the producer and consumer operation order.

Initialize **empty = N**, **full = 0** and **mutex = 1**. **(3)**

~~~text
Producer: wait(empty) → wait(mutex) → insert → post(mutex) → post(full)
Consumer: wait(full)  → wait(mutex) → remove → post(mutex) → post(empty)
~~~

Give 1 mark per sequence and 1 for explaining that the mutex protects the buffer while empty and full prevent underflow and overflow. Acquire the slot semaphore before the mutex so a waiter does not block the other side’s buffer access.

#### 4 [6 marks] Show a lost update when two threads add 20 and 30 to a shared value of 100. Explain the fix.

Both threads load 100. The first calculates and stores 120. The second calculates 130 from its earlier read of 100 and stores it. The final 130 loses the first update. The serial result should be 150. **(4)**

Hold the same mutex around each entire read–modify–write operation, or use an appropriate atomic add. **(2)**

#### 5 [6 marks] Explain deadlock, livelock and starvation, giving an example for each.

- **Deadlock:** A holds lock X and waits for Y while B holds Y and waits for X. Neither advances.
- **Livelock:** both tasks repeatedly release their first lock and retry in step, so their activity produces no completed operation.
- **Starvation:** a low-priority job never gets scheduled under a sustained flow of higher-priority jobs, while those jobs complete.

### Mock 4 · Threads, sockets and RPC

*Lectures 9–11 and socket notes · 35 minutes · 30 marks*

#### 1 [6 marks] Name three resources shared by threads in one process and three kinds of state kept per thread.

Shared: executable code, heap/global data, and open files. Per thread: program counter, register set and stack. A thread ID is another valid per-thread example.

#### 2 [6 marks] A TCP client at 192.0.2.10:51000 connects to 198.51.100.20:8080. Explain the addresses, ports and server accept step.

- IP addresses identify the client and server network endpoints and allow packets to be routed. **(2)**
- Port 51000 is the client-side endpoint in this example. Port 8080 identifies the server’s listening service. **(2)**
- The server accepts the connection and uses a separate connected socket for data exchange. Its listening socket remains available for further connections. **(2)**

#### 3 [6 marks] Trace a synchronous call to a remote getTime procedure through both stubs.

1. Client application calls the client stub.
2. The client stub encodes the operation and arguments.
3. Transport sends the request to the server endpoint and the client awaits a response.
4. The server stub decodes it and invokes getTime.
5. The server stub encodes the result and sends the reply.
6. The client stub decodes the reply and returns the result to its caller.

#### 4 [6 marks] Compare TCP and UDP by connection setup, data representation and delivery behavior.

| Aspect | TCP | UDP |
| --- | --- | --- |
| Setup | Connection establishment. | Sends datagrams without a protocol handshake. |
| Representation | Byte stream. Application supplies message framing. | Separate datagrams with message boundaries. |
| Delivery | Ordered, reliable stream or a reported connection failure. | Delivery, order and uniqueness require application-level handling when needed. |

#### 5 [6 marks] Explain three benefits of multithreading and how a Java waiting thread can safely wait for a shared condition.

**Benefits (3):** improved responsiveness while another thread waits, convenient sharing within one address space, and parallel work on multiple cores. **Coordination (3):** enter the shared monitor with synchronized, call wait in a loop that checks the condition, and have the updating thread change the state and call notifyAll under the same monitor. A woken thread reacquires the monitor before rechecking.

### Mock 5 · Scheduling and memory

*Course outline and additional notes · 35 minutes · 30 marks*

#### 1 [8 marks] Compare FCFS and SRTF for A(0, 8), B(1, 4), C(2, 2) and D(4, 1), where each pair is (arrival, CPU burst). Draw timelines and compute mean waiting and turnaround.

~~~text
FCFS  0 A 8 B 12 C 14 D 15
SRTF  0 A 1 B 2 C  4 D 5 B 8 A 15
~~~

| Process | FCFS waiting | FCFS turnaround | SRTF waiting | SRTF turnaround |
| --- | ---: | ---: | ---: | ---: |
| A | 0 | 8 | 7 | 15 |
| B | 7 | 11 | 3 | 7 |
| C | 10 | 12 | 0 | 2 |
| D | 10 | 11 | 0 | 1 |
| **Mean** | **6.75** | **10.5** | **2.5** | **6.25** |

Award 2 marks for each timeline and 1 per mean. SRTF improves both means in this case, while A waits longer.

#### 2 [6 marks] Walk through address translation with 1,024-byte pages. Virtual address 3,358 maps through a page table whose entry for page 3 points to frame 7.

Divide 3,358 by 1,024. The page number is 3 and the offset is 286. **(2)** Look up page 3 in the page table to obtain frame 7, checking presence and access rights. **(2)** Combine frame base with the unchanged offset: 7 × 1,024 + 286 = **7,454**. **(2)**

#### 3 [6 marks] With three initially empty frames, count FIFO and LRU faults for 7, 0, 1, 2, 0, 3, 0, 4. Show the hit/fault sequences.

~~~text
Reference   7 0 1 2 0 3 0 4
FIFO        F F F F H F F F  = 7
LRU         F F F F H F H F  = 6
~~~

FIFO evicts the oldest loaded page, so it evicts 0 at reference 3. LRU keeps 0 because it was just used and evicts 1 instead. Award 3 marks per policy including correct counts.

#### 4 [6 marks] Name four variable-partition placement policies and distinguish internal and external fragmentation.

First fit chooses the first usable hole. Next fit resumes the search from its last position. Best fit chooses the smallest usable hole. Worst fit chooses the largest hole. **(4)** Internal fragmentation wastes space inside an allocation. External fragmentation scatters free space across separated holes. **(2)**

#### 5 [4 marks] Describe how demand paging handles a legal access to a nonresident page.

1. The MMU raises a page fault and enters the kernel.
2. The OS checks the access, locates its backing data and finds a frame, evicting a victim if needed.
3. The OS loads or initializes the page and updates the page table and translation cache as needed.
4. The task can resume and retry the instruction.

### Mock 6 · I/O, files and kernel design

*Course outline and additional notes · 35 minutes · 30 marks*

#### 1 [6 marks] Compare programmed, interrupt-driven and DMA I/O by CPU involvement.

- In programmed I/O, the CPU polls status and explicitly moves data through controller registers.
- In interrupt-driven I/O, the CPU can do other work while the device operates and respond to an interrupt when service is needed. The CPU can still handle data movement.
- With DMA, the CPU sets the device operation, buffer address, direction and length. A controller transfers the block and normally interrupts when complete.

#### 2 [6 marks] Compare contiguous and linked file allocation, including growth and random access. Distinguish a file attribute from an open mode.

- **Contiguous:** adjacent blocks support direct indexing and fast sequential access. Growing a file may require relocation or another extent. **(2)**
- **Linked:** each block refers to the next. Growing is easier, but random access generally needs a link traversal. **(2)**
- An **attribute** is metadata such as owner or size. An **open mode** selects permitted operations for a handle, for example read-only or append. **(2)**

#### 3 [6 marks] Design the minimum software components for a preemptive multitasking kernel. Explain how one time slice ends.

Use a task table with saved contexts, a ready queue with a scheduler/dispatcher, and event queues with interrupt handlers. Initialize memory, task state, queues and the timer at boot. On timer expiry, save the current context, requeue a still-runnable task and dispatch the next eligible one. A waiting task is woken through the relevant event or I/O completion.

Award 3 marks for components, 1 for initialization and 2 for the timer sequence.

#### 4 [6 marks] Compare an SMP computer and a cluster by memory, OS arrangement and typical use.

An SMP machine has processors sharing main memory and generally one OS instance. It is suited to tightly coupled workloads sharing data. A cluster has nodes with their own local memory and OS instances communicating over a network. It is suited to scale-out or failover. Award 2 marks for each comparison dimension.

#### 5 [6 marks] A disk head at cylinder 40 has requests in arrival order 10, 50, 20, 55. Give FCFS and SSTF orders and total travel, assuming all requests are already pending.

- **FCFS:** 40 → 10 → 50 → 20 → 55. Travel = 30 + 40 + 30 + 35 = **135 cylinders**. **(2)**
- **SSTF:** 40 → 50 → 55 → 20 → 10. Travel = 10 + 5 + 35 + 10 = **60 cylinders**. **(2)**
- If each dispatch finds only one pending request, both policies select that request, since there is nothing to reorder. **(2)**

### Mock 7 · CPU scheduling and classical synchronization

*Course outline and lectures · 35 minutes · 30 marks*

#### 1 [8 marks] Run round robin with quantum 2 for A(0,5), B(1,3) and C(3,2), using arrival and CPU burst pairs. Show the schedule and calculate mean waiting and response times.

~~~text
0 A 2 B 4 A 6 C 8 B 9 A 10
~~~

At time 2 the ready queue holds B then A. C arrives during B's slice and joins behind A. At time 4, B rejoins behind C. **(4)**

| Job | Finish | Waiting | First run | Response |
| --- | ---: | ---: | ---: | ---: |
| A | 10 | 5 | 0 | 0 |
| B | 9 | 5 | 2 | 1 |
| C | 8 | 3 | 6 | 3 |

Mean waiting = **13/3**. Mean response = **4/3**. **(4)**

#### 2 [6 marks] Explain the four necessary conditions for deadlock and give two ways to break a condition.

- Mutual exclusion, hold and wait, no preemption, and circular wait must coexist. **(4)**
- Impose one lock acquisition order to break circular wait. Require a task to request all resources together before proceeding to break hold and wait. **(2)**

#### 3 [6 marks] Compare scheduling starvation with priority inversion. Explain how OS policy can address each.

Starvation is repeated denial of CPU or a resource while other tasks advance. Aging can raise the waiting task’s effective priority. Priority inversion occurs when a high-priority task waits for a lock held by a lower-priority task. A medium-priority runnable task can prolong the delay by preempting the lock holder. Priority inheritance temporarily raises the owner’s priority. Award credit for defining both, giving the locking scenario and explaining each mitigation.

#### 4 [6 marks] State the correctness rules for readers–writers and describe a fair design.

Multiple readers can read concurrently. A writer requires exclusive access, even with respect to readers. An implementation can queue arrivals and coordinate admission using a mutex and condition variables. When an earlier writer waits, later readers queue behind it, while neighboring queued readers can be admitted together where the policy allows. Update counters and wake eligible waiters under synchronization.

#### 5 [4 marks] Explain how ordering forks prevents dining-philosophers deadlock. Name one property that still requires separate attention.

Give forks distinct ranks and require each philosopher to take the lower-ranked one first. A circular chain would require strictly increasing ranks all the way around and back to its starting rank, which is impossible. **(3)** Starvation freedom still depends on fairness in lock admission. **(1)**

### Mock 8 · Virtual memory and page-table implementation

*Course outline and additional notes · 35 minutes · 30 marks*

#### 1 [6 marks] A 32-bit virtual address space uses 4 KiB pages and 4-byte page table entries. Find the offset bits, virtual page number bits and size of one single-level table.

4 KiB = 2¹² bytes, so the offset uses **12 bits**. The page number uses **20 bits**, giving 2²⁰ possible pages. A flat table uses 2²⁰ × 4 bytes = **4 MiB** per address space. Award 2 marks per result with reasoning.

#### 2 [6 marks] A segment has base 8,192 and limit 1,024 bytes. Translate offsets 768 and 1,024 and explain the protection check.

The valid offsets are 0 through 1,023. Offset 768 produces physical address **8,960**. Offset 1,024 equals the segment length and is outside the range, so it raises a protection fault. An implementation can also enforce segment permissions. Award 2 marks for the bound, 2 for the valid address and 2 for the invalid access.

#### 3 [6 marks] Trace second-chance replacement with frames [A, B, C], reference bits [1, 1, 0] and the hand at A. Requests D and E are both misses. Set a newly accessed page’s bit to 1.

For D, clear A and B's bits, then replace C because its bit is zero. Frames become [A, B, D], bits [0, 0, 1], hand at A. For E, A has a clear bit so replace it. Frames become **[E, B, D]**, bits **[1, 0, 1]**, hand at **B**. Award 3 marks per miss.

#### 4 [6 marks] Explain a TLB miss, a valid nonresident page fault and a write to a copy-on-write page.

- A TLB miss triggers translation lookup. If the mapping is present and permitted, refill translation state and continue.
- A legal access to a nonresident page enters the kernel, which obtains a frame and fetches or initializes the page.
- A copy-on-write access traps when a process writes a protected shared mapping. The kernel can make a private copy, update that process’s mapping and resume the write.

#### 5 [6 marks] Describe thrashing, two signs and two kernel actions to reduce it.

Thrashing is excessive paging when available frames cannot hold the active working sets. **(2)** Signs include sustained high page-fault and paging I/O rates and low useful CPU throughput. **(2)** The OS can reduce the multiprogramming level or reallocate more frames to a process that needs them. **(2)**

### Mock 9 · File systems, disks, clocks and power

*Course outline and additional notes · 35 minutes · 30 marks*

#### 1 [6 marks] Compare SCAN and LOOK. For both, give head travel from cylinder 40 moving upward, with pending requests 10, 20, 50 and 55 and a maximum cylinder of 99. Stop once all requests are serviced.

**SCAN:** 40 → 50 → 55 → 99 → 20 → 10. Travel = 59 + 89 = **148 cylinders**. **(3)**

**LOOK:** 40 → 50 → 55 → 20 → 10. Travel = 15 + 45 = **60 cylinders**. LOOK reverses at the last pending request, while SCAN reaches the boundary when it must reverse. **(3)**

#### 2 [6 marks] Explain the roles of directory entries, inodes and open file descriptions. Compare hard and symbolic links.

A directory entry associates a name with a file identifier. An inode stores file metadata and mappings to data blocks. The open file description maintains open state such as the current position and status flags. **(3)** A hard link adds a name for the same inode. A symbolic link contains a path and may dangle. **(3)**

#### 3 [6 marks] Explain crash consistency, journaling and why journaling differs from a backup.

A crash can interrupt updates that are intended to change several structures together, for example a directory entry and free-space metadata. Journaling records transactional metadata changes and a commit state so recovery can replay committed updates according to the file system’s rules. A backup retains independent copies to recover deleted files or lost media. A journal does not offer that independent copy. Award 2 marks each for the problem, journal mechanism and backup distinction.

#### 4 [6 marks] Give two uses of OS timers. Explain which clock to use for a five-second timeout and why.

A timer can trigger time-slice preemption and wake a sleeping task when a deadline is reached. **(4)** Measure the timeout using a monotonic clock so a calendar-time correction does not shorten or extend elapsed time. **(2)**

#### 5 [6 marks] Compare CPU idle states and voltage/frequency scaling. Give an example of a latency–energy trade-off.

Idle states reduce power when work is absent. Deeper states can save more energy at the cost of longer wake-up latency. Voltage/frequency scaling changes the CPU’s operating point while it works, trading completion time against power use. An interactive task or tight deadline favors settings with short wake-up or completion time, while a long idle period may justify deeper sleep. Award 2 marks per explanation and 2 for the example.

### Mock 10 · Kernel, distributed systems and case studies

*Course outline and additional notes · 35 minutes · 30 marks*

#### 1 [6 marks] Design a blocking receive for a multitasking kernel. Explain the ready-list and wait-queue updates and how to prevent a lost wake-up.

Under the mailbox lock, the receiver checks for a message. If empty, it joins the wait queue and marks itself blocked using a scheduler operation that releases the lock and blocks as one coordinated transition. A sender enqueues a message and moves any eligible waiter to ready under the same synchronization. When dispatched, the receiver rechecks the condition before removing a message. Keeping the state and queue transitions coordinated closes the race between checking and sleeping.

#### 2 [6 marks] Compare UMA and NUMA and explain two multiprocessor design tensions.

UMA offers roughly uniform shared-memory access time. NUMA retains shared addressability, but accesses to remote memory take longer. **(2)** Balancing runnable work can conflict with preserving cache and NUMA locality. A global ready queue simplifies choosing the next task but can become a contention point, while per-CPU queues need balancing. **(4)**

#### 3 [6 marks] Two nodes start with Lamport clocks at zero. X performs a local event and sends to Y. Y performs two local events before receiving, then sends a reply. Find all timestamps through X receiving the reply.

X's local event is **1** and its send is **2**. Y's local events are **1** and **2**. Y receives with max(2,2) + 1 = **3** and replies with **4**. X receives with max(2,4) + 1 = **5**. Award 2 marks per group of events. Matching timestamps for independent events do not imply that they influenced each other.

#### 4 [6 marks] Compare UNIX/Linux and Windows for process creation, I/O and authorization.

- **Process creation:** a UNIX shell may fork then exec, while CreateProcess creates a Windows process and its primary thread.
- **I/O:** UNIX/Linux commonly uses descriptor-based I/O and VFS abstractions. Windows drivers commonly receive I/O request packets through the I/O manager.
- **Authorization:** UNIX/Linux can check identities against permission bits and ACLs, while Windows can compare token identity and privileges with object security and access rules.

#### 5 [6 marks] Why can a remote timeout happen even after an operation succeeds? Explain two design measures that help a client avoid repeating side effects.

A server may commit a request and then crash or lose the reply. The client cannot infer completion from a timeout. **(2)** Make operations idempotent where possible, for example setting a value instead of incrementing it blindly. Or assign a request ID and durably store the result with the effect so a duplicate gets the same result. **(4)**

## Long-answer practice

#### A [10 marks] Outline the lifecycle of a process, from creation to collection. Include the PCB, state changes and the UNIX calls involved.

1. A parent can create a child with fork. The kernel assigns a PID and initializes its process record.
2. The child has an independent virtual address space after fork and inherits relevant file descriptors.
3. An admitted process enters the ready queue.
4. Dispatch restores the process context so it can execute.
5. The child can load a new program with exec, updating its process image while keeping its PID.
6. A timer can preempt it and return it to ready.
7. Waiting for I/O changes it from running to waiting, then back to ready when the event completes.
8. At exit, the kernel frees most resources and holds the status.
9. An exited child whose status is still pending is a zombie.
10. The parent collects status with wait or waitpid, allowing the kernel to remove the remaining entry.

#### B [10 marks] Compare TCP sockets with an RPC interface for a date service. Describe server operations, a synchronous RPC path and what a timeout tells the client.

- **Socket implementation (4):** the server binds and listens on a known port, accepts a connection, writes a date string framed as a line, then closes the connected socket. The client connects to the endpoint and reads that line.
- **RPC path (4):** the client calls getDate. Its stub encodes the procedure name and arguments, sends the request, and decodes the reply. The server stub decodes the request, calls the implementation and encodes its return value.
- **Timeout (2):** the client knows it received no timely response. The server could have executed the operation and lost the reply. The date lookup has no write side effect, but operations that change state may need duplicate detection when retried.

#### C [8 marks] Compare user-level and kernel-level thread management. Explain how mapping affects parallelism and blocking.

User-level management puts scheduling and bookkeeping in a user-space runtime, often making switches cheap. Kernel-supported threads are scheduled by the OS and can execute independently. **(4)** Many-to-one binds several user threads to one kernel thread, so a blocking syscall on that kernel thread can stop all of them and only one executes at a time. One-to-one can run threads in parallel and permit others to proceed when one blocks. Many-to-many can multiplex user threads across multiple kernel threads. **(4)**

#### D [8 marks] Explain why cache improves average memory access time. Describe what is stored beside each data line and how a read hit is recognized.

1. Registers and caches are small and fast. Main memory is larger and slower, while secondary storage is larger still. A hierarchy gets much of the speed of upper levels for a lower overall cost. **(2)**
2. Temporal locality is reuse of recently accessed items. Spatial locality is access to nearby addresses. Cache lines make use of both. **(2)**
3. A line includes a **data block** and **tag/control metadata**, such as a valid bit and, in a write-back cache, a dirty bit. **(2)**
4. For a set-indexed cache, split the address into tag, index and offset. Select the set by index, compare the tag against valid entries and use the offset to select bytes from the matching block. On a miss, fetch the block from a lower level. **(2)**

~~~text
Address  [ tag | index | offset ]
                  ↓
Cache set [ valid + tag | data block ]
             compare        ↓
                         select bytes
~~~

#### E [8 marks] Design a bounded buffer with a monitor. Explain when each caller blocks, how it resumes and how the lock protects queue state.

A monitor serializes accesses to the queue and count. The producer enters and waits while the queue is full on a condition such as notFull. Waiting releases the monitor lock. On returning, the producer holds the lock again and rechecks the condition. It inserts an item, updates the count, signals notEmpty and releases the lock. The consumer waits similarly on notEmpty while empty, removes an item under the lock, signals notFull and releases the lock. Use while loops because another thread may change the condition before a woken waiter reacquires the lock.

Award 2 marks for mutual exclusion, 2 per operation and 2 for releasing/reacquiring the lock and rechecking the condition.

#### F [8 marks] Trace a DMA transfer and explain buffering, caching and spooling with one example each.

The driver programs a buffer address, direction and count. The device’s DMA engine transfers bytes between device and memory while the CPU can schedule other work. The device interrupts on completion, and the driver checks status, finalizes the request and wakes any waiting task. **(5)** Buffering can absorb audio input bursts. Caching can serve a repeated read from RAM. Spooling can queue jobs for a single printer. **(3)**

#### G [8 marks] Compare a network OS with a distributed OS. Describe two requirements for coordinating machines without depending on shared physical memory.

A network OS offers services across distinct machines, often requiring the user or application to select a remote host or service. A distributed OS aims to provide a unified view and hide details such as the resource’s location when possible. **(4)** Examples of coordination requirements include communicating through messages with serialization and addressing, and dealing with partial failures through timeouts plus carefully designed retries. Other defensible examples include consistency of replicated state or coordination without assuming perfectly synchronized clocks. **(4)**

#### H [8 marks] Compare two-level and single-level directories and explain four file management responsibilities.

A single-level directory places all files in one namespace, keeping lookup simple but creating naming conflicts. A two-level directory has a master directory of user directories, permitting two users to choose the same filename. Cross-user sharing needs a mechanism to refer to another namespace. **(4)** File management responsibilities include creating/deleting files and directories, interpreting names and paths, allocating/reclaiming disk blocks, and enforcing access permissions. **(4)**

#### I [10 marks] Describe how a kernel handles a timer interrupt and an I/O-completion interrupt. Explain where a context switch can occur.

The processor enters the kernel through the corresponding interrupt vector while preserving enough state to resume. The kernel acknowledges the source and captures any necessary context. For a timer, it updates accounting and handles expirations. If a slice ran out, it can move the current runnable task to ready and request rescheduling. For I/O completion, the handler records the result and makes the blocked requester eligible to run. Lengthy work may be deferred. At a safe scheduling point the kernel chooses a task. If the selected task differs from the interrupted one, the dispatcher saves/restores execution state and may switch address spaces. The kernel then returns to the selected context.

Award 2 marks for entry/acknowledgment, 2 per interrupt path, 2 for scheduling and 2 for context handling and return.

#### J [10 marks] Describe a small Java date server. Use a listening socket, explain what accept returns, and show how resources are released.

~~~java
import java.io.IOException;
import java.io.PrintWriter;
import java.net.ServerSocket;
import java.net.Socket;
import java.time.Instant;

class DateServer {
    public static void main(String[] args) throws IOException {
        try (ServerSocket listener = new ServerSocket(6013)) {
            while (true) {
                try (Socket client = listener.accept();
                     PrintWriter writer = new PrintWriter(client.getOutputStream(), true)) {
                    writer.println(Instant.now());
                }
            }
        }
    }
}
~~~

The listener binds port 6013 and receives requests. The accept call can block and returns a separate connected socket for one client. The writer sends one newline-terminated value and auto-flushes on println. The inner resources close after each response and the listener closes when its block exits. This minimal server handles clients sequentially. A worker pool could handle multiple active clients with bounded concurrency.

#### K [8 marks] Use a two-level page table example to explain why sparse virtual address spaces can save memory. Give one performance cost and one mitigation.

Split the virtual page number into a directory index and a second-level index. The first index selects a directory entry. For a populated range, that entry refers to a second-level page table. The second index selects a page-table entry containing the frame and flags. The unchanged offset selects the byte. Unused address ranges can lack second-level tables entirely. An uncached translation may require multiple memory accesses for the walk. A TLB caches translations so repeated accesses often avoid the walk. Award 4 marks for translation, 2 for sparse allocation and 2 for performance and mitigation.

#### L [8 marks] Use a failure scenario to explain why a multi-step file creation needs crash recovery. Describe what the file system checks after reboot.

A new file may require setting an allocation bit, initializing metadata and adding a directory entry. A crash between these actions could leave allocated space unreachable or an entry referring to incomplete metadata. A journaling file system records the intended metadata transaction and a commit marker before treating it as committed. Recovery checks journal integrity and commits, replays committed work according to its protocol and ignores incomplete transactions. A consistency checker can also inspect references, bitmaps and link counts. Award 4 marks for explaining the partial update problem and 4 for recovery.

#### M [8 marks] Compare failure recovery for an SMP core and a failed cluster node. Explain the roles and limits of failure detection and failover.

An SMP system has one shared OS and address space for core coordination, so recovery depends on the architecture and fault scope. A hardware fault in shared resources may affect the entire machine. In a cluster, a different node may take over a service if state is replicated or otherwise accessible. Heartbeats provide evidence of availability, but a missed heartbeat can also mean delay or a partition. A failover design uses a coordination rule to avoid multiple nodes acting as exclusive leader, for example a quorum-backed lease under the required timing assumptions. Award 2 marks for each distinction and 4 for detection and safe failover reasoning.

#### N [8 marks] A service should read records but only a separate administrator should edit them. Describe how to enforce this on UNIX/Linux and Windows and give two common verification steps.

On UNIX/Linux, run the service with a dedicated account and grant read access through group permissions or a suitable ACL. Grant write permission only to the administrative role. On Windows, run the service with a dedicated account and give its token read access through the file object's DACL while restricting write rights to the intended administrators. Verify by testing an ordinary service-account read and denied write, as well as an authorized administrative update. Review object ownership and inherited permissions or ACLs to ensure the configured restrictions apply. Award 3 marks per platform and 2 for verification.

#### O [8 marks] Compare file-backed memory and private memory in UNIX/Linux and Windows. Explain why two processes can use the same virtual address safely.

Both systems use per-process virtual address spaces. The same numerical address in two processes can translate to different physical frames because the active page tables differ. File-backed mappings tie a region to file contents and can share physical pages where mapping permissions and semantics allow. Private anonymous memory is associated with a process’s address space and is normally initialized without file contents. Linux provides mmap for mapping files and anonymous regions. Windows applications can use file mapping objects and mapped views for file-backed memory, and VirtualAlloc for private allocations. Award 2 marks for address isolation, 2 for each backing type and 2 for platform examples.

## Sources

### Supplied material

- **COSC 428 Operating Systems Design Outline** and lectures 1–11, covering OS concepts, computer-system architecture, OS structure, processes, UNIX process calls, IPC, pipes, RPC and threads.
- **Socket in Computer Network** and Jeff Chase’s **Sockets and Client/Server Communication**.
- Warren Toomey’s **Advanced Topic in Operating Systems** lecture notes, supplied as **OS Design-notes additional.pdf**.

### Chuka University past papers

The review covers three distinct 2021 exams. An alternate March copy contains the same question set. The counts below track whether a topic appeared anywhere in each paper. A paper can count under several topics.

| Topic | March | September | November | Papers |
| --- | :---: | :---: | :---: | ---: |
| OS services and system calls | ✓ | ✓ | ✓ | 3 / 3 |
| Process lifecycle, PCBs or context switches | ✓ | ✓ | ✓ | 3 / 3 |
| Threads or synchronization | ✓ | ✓ | ✓ | 3 / 3 |
| IPC and RPC | ✓ | ✓ | ✓ | 3 / 3 |
| I/O or device management | ✓ | ✓ | ✓ | 3 / 3 |
| Multiprocessing or multicore execution | ✓ | ✓ | ✓ | 3 / 3 |
| Memory management | — | ✓ | ✓ | 2 / 3 |
| Explicit CPU scheduling algorithms or scheduler types | ✓ | — | ✓ | 2 / 3 |

- [25 March 2021 main exam](https://repository.chuka.ac.ke/items/777f4409-ee4b-41eb-8261-ef44897ae956)
- [24 September 2021 main exam PDF](https://repository.chuka.ac.ke/server/api/core/bitstreams/4075335e-5a97-40a8-a9cc-3085b66ff462/content#page=1)
- [1 November 2021 resit PDF](https://repository.chuka.ac.ke/server/api/core/bitstreams/b487b051-8145-424b-8d86-ed85b7838557/content#page=1)
- [Alternate March copy](https://repository.chuka.ac.ke/bitstreams/c868665d-8b3b-4d8e-a78e-b1998daee02e/download)
- [Chuka University repository browse page](https://repository.chuka.ac.ke/browse/title?scope=2bc7f8c8-c25f-487b-843d-a624029b2538&bbm.page=1&startsWith=COSC%20428)

### UNIX/Linux and Windows references

- [Linux fork manual](https://man7.org/linux/man-pages/man2/fork.2.html) and [Linux VFS documentation](https://docs.kernel.org/filesystems/vfs.html)
- Microsoft Learn on [Windows processes and threads](https://learn.microsoft.com/en-us/windows/desktop/ProcThread/about-processes-and-threads), [virtual address spaces](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/virtual-address-spaces), [I/O request packets](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/i-o-request-packets) and [access checks](https://learn.microsoft.com/windows/win32/secauthz/interaction-between-threads-and-securable-objects)

### Distributed systems reference

- Leslie Lamport, [Time, Clocks, and the Ordering of Events in a Distributed System](https://www.microsoft.com/en-us/research/publication/time-clocks-ordering-events-distributed-system/).
