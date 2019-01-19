# 2. Light-weight Process: Specification

Below specification is from [this](https://github.com/myeongjae-kim/class-operating-systems-xv6/blob/master/reqs/Operating_Systems_Project3.pdf) document.

## Table of Contents

- [1. Overview](#1-overview)
   - [1-1. Light-weight process](#1-1-light-weight-process)
   - [1-2. POSIX thread](#1-2-posix-thread)
- [2. Implementation Specifications](#2-implementation-specifications)
   - [2-1. Simplified Pthread](#2-1-simplified-pthread)
   - [2-2. The First Milestone: Basic LWP Operations - Create, Join and Exit](#2-2-the-first-milestone-basic-lwp-operations---create-join-and-exit)
   - [2-3. The Second Milestone: Interaction with other services in xv6](#2-3-the-second-milestone-interaction-with-other-services-in-xv6)
- [3. Test Cases](#3-test-cases)

## [1. Overview](#table-of-contents)

### [1-1. Light-weight process](#table-of-contents)

   A process is a computer program running on a computer. It is an independent execu- tion object that is a target of a scheduler. Processes have independent resources for execution, such as address spaces and file descriptors. A light-weight process(shortly LWP) is a little different. A LWP is a process that shares resources such as address space with other LWPs, and allows multitasking to be done at the user level. The pur- pose of this project is to improve the multitasking capabilities of xv6 by implementing an abstraction of LWP.

### [1-2. POSIX thread](#table-of-contents)

   POSIX threads (abbreviated as Pthread) are light-weight processes initially imple- mented in UNIX and the management of pthreads is done through standard pthread APIs provided for writing software allowing parallel execution. Pthread is a com- monly used library on all UNIX-like operating systems. When we write code for a parallel application on Linux, we generally use pthread. This pthread is an imple- mentation of LWP mentioned above. The behavior of pthread will be a good refer- ence for implementing LWP in xv6. In addition, the tests for evaluation follow the behavior of these pthreads unless stated otherwise.

## [2. Implementation Specifications](#table-of-contents)

### [2-1. Simplified Pthread](#table-of-contents)

The goal of this project is to create LWP similar to pthread for xv6. Same as pthread, but with a simplified version, each LWP shares only their address space but other resources. Each LWP shares its address space, but **it must have a separate stack for independent execution**. Also, in the case of pthread, it is possible to set the stack size, detach status, scheduling policy, etc. through attributes. However, in this project, it is just aimed to create a joinable LWP with the same properties as the normal process.

### [2-2. The First Milestone: Basic LWP Operations - Create, Join and Exit](#table-of-contents)

**-Due Date:** May 16

The operations below are provided to users through system calls.

1. **Create**: You must provide a method to create threads within the process. From that point on, the execution routine assigned to each thread starts.

   `int thread_create(thread_t * thread, void * (*start_routine)(void *), void *arg);`

   1. thread - returns the thread id.
   2. start_routine - the pointer to the function to be threaded. The function has a single argument: pointer to void.
   3. arg: the pointer to an argument for the function to be threaded. To pass multiple argument, send a pointer to a structure.
   4. ret_val: On success, thread_create return 0. On error, it returns a non-zero value.

2. **Exit**: You must provide a method to terminate the thread in it. As the main function do, you call the thread_exit function at the last of a thread routine. Through this function, you must able to return a result of a thread.

   `void thread_exit(void *retval);`

   1. retval: Return value of the thread.

3. **Join**: You must provide a method to wait for the thread specified by the ar- gument to terminate. If that thread has already terminated, then this returns immediately. In the join function, you have to clean up the resources allocated to the thread such as a page table, allocated memories and stacks. You can get the return value of thread through this function.

   `int thread_join(thread_t thread, void **retval);`

   1. thread: the thread oid allocated on thread_create.
   2. retval: the pointer for return value.
   3. ret_val : On success, this function returns 0. On error, it returns a non-zero value.

### [2-3. The Second Milestone: Interaction with other services in xv6](#table-of-contents)

**-Due Date:** May 30

1. Interaction with system calls in xv6

   A newly created LWP must interact properly with the services already provided by the operating system. Therefore, it is necessary to consider how to operate when calling other system calls in the multithreaded environment by LWP that you make. In particular, we will mainly evaluate operations related to process and it follows operations of pthread unless otherwise noted. The system calls to consider include exit, fork, exec, sbrk, kill, pipe, sleep, etc. The specific behavior is described in the test case section below.

2. (Advanced) Interaction with the schedulers that you implemented in Project 2: MLFQ and Stride.

   A newly created LWP should be able to interact properly with the schedulers you made in Project 2. There can be a lot of ways to interact with two schedulers. We propose one variation among them and you have to follow this specification. The details are described in the test case section below.

## [3. Test Cases](#table-of-contents)

The test program will be updated in the next specification. Below is the detail de- scriptions how to operate for each test case. These descriptions are based on pthread and if there is no description for a specific situation, follow behaviors of pthread.

1. **Basic Operations**: The behaviors of the LWPs spawned by the system callsshould share their address space, have their own context and stack, and be ableto generate a race condition if they share a resource. You also need to be ableto manage LWPs through the create, join, and exit system calls presented in thisproject.
2. **Exit**: When a LWP calls the exit system call, all LWPs are terminated and allresources used for each LWP must be cleaned up and the kernel can reuse it at alater time. Also, no LWP should survive for a long time after the exit system callis executed.
3. **Fork**: Even if multiple LWPs call the fork system call at the same time, a newprocess must be created according to the fork’s behavior and the address spaceof the LWP must be copied normally. You should also be able to wait for the childprocess normally by the wait system call. Note the parent-child relationshipbetween processes after the fork.
4. **Exec**: If you call the exec system call, the resources of all LWPs are cleaned upso that the image of another program can be loaded and executed normally inone LWP. At this time, the process executed by the exec must be guaranteed tobe executed as a general process thereafter.
5. **Sbrk**: When multiple LWPs simultaneously call the sbrk system call to extendthe memory area, memory areas must not be allocated overlapping with eachother, nor should they be allocated a space of a different size from the requestedsize. The area expended by it must be shared among LWPs.
6. **Kill**: If more than one LWP is killed, all LWPs must be terminated and the re-sources for each LWPs in that process must be cleaned up. After the kill to aLWP is called, no LWP should survive for a long time.
7. **Pipe**: All LWPs must share a pipe and when reading or writing and data should be synchronized and not be duplicated.
8. **Sleep**: When a specific LWP executes a sleep system call, only the requestedLWP should be in the sleeping state for the requested time. If a LWP is termi-nated, sleeping LWP also has to be terminated.
9. **Other corner cases**: We will also conduct tests for other corner cases as well as the tests mentioned above. As there are many corner cases like creating a threadin a thread, please mimic the behavior of pthread well. The more defensive your code, the higher your score.
10. **Interaction with the schedulers that you made in Project 2**: LWPs are sched-uled by MLFQ scheduler like the normal process by default. If a LWP calls set_cpu_share function, all threads belonging the same process are scheduled by Stride scheduler and share the time slice for that process. When a process is already being scheduled by Stride scheduler, subsequent threads spawned in the pro- cess will share the time slice for the process.

