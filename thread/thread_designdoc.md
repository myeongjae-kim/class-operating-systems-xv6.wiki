# 2. Light-weight Process Design Document

## Table of Contents

1. [Basic LWP Operations-Create, Join and Exit](#2-1-basic-lwp-operations-create-join-and-exit)

   1. [Requirements](#2-1-1-requirements)
   2. [Design](#2-1-2-design)
      1. [Debugging flag](#2-1-2-1-debugging-flag)
      2. [Idea](#2-1-2-2-idea)
      3. [Variables](#2-1-2-3-variables)
      4. [Functions](#2-1-2-4-functions)
      5. [Problems and solutions](#2-1-2-5-problems-and-solutions)

2. [Interaction with other services in xv6](#2-2-interaction-with-other-services-in-xv6)

   1. [Requirements](#2-2-1-requirements)

   2. [Design](#2-2-2-design)

      1. [Debugging flag](#2-2-2-1-debugging-flag)
      2. [Idea](#2-2-2-2-idea)

   3. [Variables](#2-2-2-3-variables)

   4. [Functions](#2-2-2-4-functions)

   5. [Problems and solutions](#2-2-2-5-problems-and-solutions)

   6. [Implementation](#2-2-2-6-implementation)

      ​

## [2-1. Basic LWP Operations-Create, Join and Exit](#table-of-contents)

### [2-1-1. Requirements](#table-of-contents)

- Each Light-weight process(LWP) shares only its address space but other resources.
- A LWP must have a separate stack for independent execution.
- System Call
  - int thread_create(thread_t * thread, void * (*start_routine)(void *), void *arg)
      - Copy the master thread but use same address space.
      - If a call succeedes,  it returns 0. Otherwise, reutrns 1.
  - void thread_exit(void *retval)
      - It makes a thread die.
      - The argument 'retval' is saved to 'thread_return' in proc. This value will be read in thread_join
  - int thread_join(thread_t thread, void **retval)
      - Clear resource which is used to run a thread.
      - If a call succeeds, it return 0. Otherwise, returns 1.
      - The 'retval' has a value of 'thread_return' in proc structure.
  - int gettid()
      - It returns a thread id.

### [2-1-2. Design](#table-of-contents)

#### [2-1-2-1. Debugging flag](#table-of-contents)

\#define THREAD_DEBUGGING is in 'param.h'. If it is defined, debugging messages are printed.

#### [2-1-2-2. Idea](#table-of-contents)

**thread_create()**

The thread_create() is a combination of fork() and exec(). It makes a LWP by copying a master thread but does not make a new address space. It also changes 'eip' register to run a designated function on a LWP.

A LWP is a process that uses a same address space with its master thread. It is created by calling thread_create(). Threads are considered as a process in the shoes of OS. It takes a space of 'ptable.proc' like other processes. Its implementation could be easy if LWPs have a separate stack. I will give a separate stack space to every LWPs using 'allocuvm()'. 

There is a case that a master thread dies before the end of other threads. In this case, page table should not be freed until all threads dies. I will use a page table referencing counter to select the timing to free a page table.

**thread_exit()**

A thread dies when it calls thread_exit(). If a thread would like to return a value, thread_exit() should be called. The codes are same with exit() except that it saves return value of a thread at 'thread_return' in struct proc. This value is received by thread_join().

**thread_join()**

The thread_join is like wait(). It waits its threads and clear the resource of threads. It takes the return value which is saved in 'proc->thread_return' and saves it at '*retval' which is the arguemnt of thread_join().

If 'thread_join()' has been called, a master thread waits until its thread dies. Every thread has its unique thread ID. thread_join() finds a thread ID, which is its function argument, in 'ptable.proc'. If a zombie thread is not found, thread_join() calls sleep() to wait until its thread calls thread_exit() . The channel value is the address of the master thread. When a thread dies, it calls wakeup().

#### [2-1-2-3. variables](#table-of-contents)

**types.h**

The 'thread_t' is defined in 'types.h'. It is an unsigned int.

**proc.c**

'int next_thread_id': It is in proc.c. It is increased whenever a new thread is generated. This value will be an tid of a thread.

'struct spinlock thread_lock': It is a global variable in proc.c. It is initialized with 'ptable.lock'.

'int pgdir_ref[NPROC]': It is an array of page table referencing counters.

'int pgdir_ref_next_idx': It is used to allocate a pgdir referencing counter to process.

**struct proc in 'proc.h'**

'int tid': It is in every proc struct. It is initialized in allocproc().

'int pgdir_ref_idx': It is used to find a counter in 'pgdir_ref'.

'void* thread_return': It is a variable which saves the value of a thread return.

#### [2-1-2-4. functions](#table-of-contents)

**proc.c**

int clear_proc(struct proc *p): it clears the resource of its argument. This is called in wait() and thread_join(). The codes are originally in wait(), but thread_join() should use the same codes, so I made a function for maintainability.

void allocate_new_pgdir_idx(struct proc* p): It allocates a new pgdir index to a proc struct. This is called when a new thread or process are created.

void check_pgdir_counter_and_call_freevm(struct proc *p): It decrease the pgdir counter of an argument. If a value of the counter is 1, it makes the counter 0 and call freevm().

Every increasing or decreasing a pgdir counter needs locking to prevent a data from racing.

#### [2-1-2-5. problems and solutions](#table-of-contents)

**Problem:** the page table should not be deallocated when at least one thread or process is using the table.

**Solution:** The thread stack will be created by calling allocuvm(). A page table referencing counter is an array in 'proc.c', so every thread can reach the same array. We can see how many threads are referencing the page table.

A new page table is generated by 'copyuvm()'. When this funciton is called, a new page table referencing counter should be made and its value is 1. In thread_create(), it does not call 'copyuvm()', but copies the pgdir address of its parent. In this case, a page table referencing counter should be increased. 

There is another case of making a new page table. In exec(), the new pgdir is generated and its old pgdir is deallocated by calling freevm(). The freeuvm() can be called only when the page table referencing counter is 1. The counter of the pgdir should be decreased, and new counter should be made and increased. 

**Problem:** Memory leaks during the 'steresstest' in 'threadtest.c'.

**Solution:** Remove the stack that a thread has used for memory management. The thread_join() should call 'deallocuvm()'. Then the 'sz' variable of a master thread should be updated. If the 'sz' of the master thread is bigger than new 'sz', which is a return value of 'deallocuvm()', the value of the master thread's 'sz' should be changed to new 'sz'. If not, it does not needed to be changed because there is a empty space between the 'sz' of the master thread and new 'sz'.

## [2-2. Interaction with other services in xv6](#table-of-contents)

### [2-2-1. Requirements](#table-of-contents)

- Exit (When a LWP calls 'exit()')
  - All LWPs are terminated and all resource used for each LWP must be cleaned up.
  - No LWP should survive for a long time after the exit system call is executed.
- Fork (When a LWP calls 'fork()')
  - A new process's parent must be a master thread, not a thread which calls 'fork()'
  - A thread which calls 'fork()' also should be copied to new process.
  - Even if there are more threads, only the thread, which calls 'fork()', is copied to new process.
  - Parent process should be able to wait for the child process normally.
- Exec (When a LWP calls 'exec()')
  - All LWPs are cleaned up so that the image of another program can be loaded and executed normally in one LWP.
  - A LWP which calls 'exec()' will be a general process after the end of 'exec()'.
- Sbrk (When multiple LWPs simultaneously call the sbrk system call to extend the memory area)
  - Memory area must not be allocated overlapping with each other.
  - Memory area should not be allocated a space of a different size from the requested size.
- Kill (When more than one LWP is killed)
  - All LWPs must be terminated and the resources for each LWPs in that process must be clean up.
  - After the kill to a LWP is called, no LWP should survive for a long time.
- Sleep (When a LWP executes a sleep system all)
  - Only the requested LWP(not a master thread) should be in the sleeping state for the requested time.
  - If a LWP is terminated, sleeping LWP also has to be terminated.
- Other cornse cases
- Interaction with the schedulers that you made in Project 2
  - set_cpu_share()
    - All threads belonging the same process are scheduled by Stride scheduler and share the time slice for that process.
    - When a process is already being scheduled by Stride scheduler, subsequent threads spawned in the process will share the times slice for the process.
  - When a thread in Stride scheduler dies, its cpu share is returned to a master thread.

### [2-2-2. Design](#table-of-contents)

#### [2-2-2-1. Debugging flag](#table-of-contents)

\#define THREAD_DEBUGGING is in 'param.h'. If it is defined, debugging messages are printed.

#### [2-2-2-2. Idea](#table-of-contents)

**Exit**

The exit() has three cases.

1. A process without any process calls exit().
2. A master thread(a process) calls exit().
3. A normal thread(not a master thread) calls exit().

Check whether current process is a thread or not. If it is a process, just execute the original codes. If it is a thread, check whether it is a master thread or a normal thread.

A variable which counts how many a master thread has threads is needed. This variable is used to check whether a process has threads or not. The 'int num_of_threads' in proc structure is the variable. Increase the value whenever a thread is added. Decrease the value whenever a thread dies.

The master thread should wait until all of its threads die.

**fork**

When a thread calls fork(), a new process and a new thread should be generated. The new process(a master thread)'s parent should be the parent of the fork() calling thread. The new thread is copied from the fork() calling thread.

First, a new thread is generated by normal fork(). Before the state changing, check whether current proc is a thread or not. If it is a thread, give a new pid and tid. The new pid will be a pid of a new master thread.

Second, make a new process(master thread). It should be copied from the parent of the exit() calling thread. The new process should be same with an old process except pid, tid, pgdir, and pgdir_ref_counter.

When the wait() is called in a thread, this thread wait a forked thread, not a process.

'struct proc* proc_forked_in_thread' is needed to wait the new thread.

**exec**

It works well without any change. I saw the codes of exec() and there is no special section for concurrency.

**sbrk**

There should be a space between thread stacks to use sbrk().

**kill**

It works well without any change. I saw the codes of kill() and there is no special section for concurrency.

**pipe**

In the 'struct file', there is a counter 'ref' that shows how many processes or threads reference the file. When calling 'fileopen()', 'fileclose()', and 'filedup()', a lock is needed to prevent racing.

**sleep**

It works well without any change. I saw the codes of sleep() and there is no special section for concurrency.

**stride algorithm**

There is a two case of calling 'set_cpu_share()'. The first case is that a process calls 'thread_create()' after it has been moved to stride queue. The second case is that a proess calls 'thread_create()' before moving to stride queue. 

Both cases, the process and new threads have same 'cpu_share' value, which is 1/n of original 'cpu_share' value. A variable which saves the original cpu_share is needed. This variable does not change until 'set_cpu_share()' is called again.

In the first case, threads are generated in the stride queue. So what we need to change is thread_create(). Check whether a process is in a stride queue or not when calling thread_create(), and call set_cpu_share() to give a thread cpu_share.

In the second case, threads are generated in the MLFQ. So what we need to change is set_cpu_share(). If a master thread, which is a process having threads, calls set_cpu_share(), we should give cpu_share to other threads.

#### [2-2-2-3. variables](#table-of-contents)

**struct proc in 'proc.h'**

'int num_of_threads': It shows the number of threads that a master thread has.

'int original_cpu_share': This is for stride algorithm. It is the sum of all cpu_share of threads.

#### [2-2-2-4. functions](#table-of-contents)

**proc.h**

'struct proc* proc_forked_in_thread' is needed to wait the new thread.

**proc.c**

void common_exit(struct proc* proc): It is made for exit(). A lot of functions need this code flow so I made it a function.

void remove_thread_stack(struct proc* p): It is made for exit(). It frees the stack a thread have used.

int clear_proc(struct proc *p): It clears the resource the argument proc uses.

#### [2-2-2-5. problems and solutions](#table-of-contents)

**Problem: fork() for threads is not implemented.**

This is the hardest part of the homework. I did all things except fork().

**Problem: When a thread calls exit(), it should control the pipe of a master thread.(exittest2)**

Solution: I did not close the open files when calling exit() in a thread. When I dealt with it, the problem was solved.

**Problem: When a thread calls sbrk(), the remap panic occurred.**

Solution: I give a space which is made by 'allocuvm()' to threads for stack space. It uses 'proc->sz' for the base, and its size is '2 * PGSIZE(which is defined as  4096)'.

When in the first implementation of threads, I did not give a free space between thread stacks. Then an error occurred when a thread calls sbrk(). I changed codes in 'thread_create()' to give free space between thread stacks. After calling allocuvm(), I increased a master thread's 'sz', and the amount is 'PGSIZE * (1024 - 2)', so every thread takes a space whose amount is 4MB.

**Problem: In the end of 'stridetest1', trap #14 panic is occurred.**

Solution: There was a bug in a heapifying algorithm. If a last element in the heap(the stride queue) is removed, null pointer referencing is occurred. I fixed it and the algorithm works well.

#### [2-2-2-6. Implementation](#table-of-contents)

**Exit**

The exit() has three cases.

1. A process without any process calls exit().
2. A master thread(a process) calls exit().
3. A normal thread(not a master thread) calls exit().

I made a function whose name is 'common_exit()'. What this function does is that close all open files, and delete a process in stride queue only if a process or a thread is in stride queue, and pass abandoned children to init. These codes are executed regardless of above cases.

I made another function whose name is 'clear_proc()'. The codes of the function is clear resources that a process or a thread have used. These codes are originally in wait(), but these are needed when implementing the second and third case.

When a process who has threads calls 'exit()', which is the second case, all threads should be removed. In the 'exit()', all threads die and its resource is cleared.

When a threads calls 'exit()', which is the third case, all threads including the master thread should be removed. In the 'exit()', all threads die and its resource is cleared. There is a sequence. First, all threads without 'exit()' calling thread is removed. Second, the master thread is removed. Finally, the 'exit()' calling thread is removed.

**fork**

I cannot implement 'fork()'. This is very hard to implement for the 'exit()' I implemented.

A thread calls 'fork()' and 'wait()'. A thread should wait a new generated process. In the third case of 'exit()', a master thread(a process) dies and is removed before the end of the 'exit()' calling thread. Here is the point of problem.

**exec**

It works well without any change. I checked how the pthread of linux works, and my xv6 works same.

**sbrk**

There should be a space between thread stacks to use sbrk(). I give 4MB space to every threads, and I passed the test. I learned that the linux gives at least 4MB space to every threads, and a thread generally uses just hundreds bytes. It is enough for thread. 

**kill**

It works well without any change. I saw the codes of kill() and there is no special section for concurrency.

**pipe**

There is a 'ftable.lock' in file system. Whenever a 'ref' is modified, there is already locking code, so I did nothing.

**sleep**

It works well without any change. I saw the codes of sleep() and there is no special section for concurrency.

**stride algorithm**

There is a two case of calling 'set_cpu_share()'. 

1. A process calls 'thread_create()' after it has been moved to stride queue. 
2. A proess calls 'thread_create()' before moving to stride queue. 

In the first case, threads are generated in the stride queue, so what we need to change is thread_create(). In the end of the 'thread_create()' check whether a process in the stride queue. If a process is in a stride queue, move a new thread from the MLFQ to the stride queue. A funciton whose name is 'set_cpu_share_in_thread_create()' is called for this purpose.

A master thread's 'cpu_share' is preserved in 'original_cpu_share' of proc structure. Each thread including the master thread has cpu_share which is 1/n of 'original_cpu_share. The 'n' of '1/n' is the number of threads. After calling 'set_cpu_share_in_thread_create()', change all threads' 'cpu_share'.

In the second case, threads are generated in the MLFQ. So what we need to change is set_cpu_share(). If a master thread, which is a process having threads, calls set_cpu_share(), we should give 'cpu_share' to other threads. I made a new function whose name is 'set_cpu_share_other_threads()'. This function finds all threads and move them from the MLFQ queue to the stride queue by giving them 'cpu_share' which is '1/n' of 'original_cpu_share'.

