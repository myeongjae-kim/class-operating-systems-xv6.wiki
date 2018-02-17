# 1. MLFQ and Stride Scheduling Design Document

## Table of Contents

1. [MLFQ](#1-1-mlfq)
   1. [Requirements](#1-1-1-requirements)
      1. [3-level feedback queue](#3-level-feedback-queue)
   2. [Design](#1-1-2-design)
      1. [Debugging flags](#1-1-2-1-debugging-flags)
      2. [Proc structure](#1-1-2-2-proc-structure)
      3. [System Calls](#1-1-2-3-system-calls)
      4. [ptable(Queues)](#1-1-2-4-ptablequeues)
      5. [Algorithm](#1-1-2-5-algorithm)
2. [Combining the stride scheduling algorithm with MLFQ](#1-2-combining-the-stride-scheduling-algorithm-with-mlfq)
   1. [Requirements](#1-2-1-requirements)
   2. [Design](#1-2-2-design)
      1. [Global Variable](#1-2-2-1-global-variable)
      2. [Proc structure](#1-2-2-2-proc-sturcture)
      3. [ptable](#1-2-2-3-ptable)
      4. [System calls](#1-2-2-4-system-calls)
      5. [Variables in scheduler()](#1-2-2-5-variables-in-scheduler)
      6. [Algorithm](#1-2-2-6-algorithm)



## [1-1. MLFQ](#table-of-contents)

### [1-1-1. Requirements:](#table-of-contents)

#### [3-level feedback queue](#table-of-contents)

- Round Robin
  - Time quantum (a one tick is 10ms in the xv6)
      - 1st queue: 5 ticks
      - 2nd queue: 10 ticks
      - 3rd queue: 20 ticks
  - Priority boost
      - Every 100 ticks
- Assuming that there is no *gambling the scheduler* situation.
- System Call
  - int sys_yield(void)
  - int sys_getlev(void)

### [1-1-2. Design](#table-of-contents)

#### [1-1-2-1. Debugging flags](#table-of-contents)

\#define MJ_DEBUGGING and \#define STRIDE_DEBUGGING are in 'param.h'. If it is defined, debugging messages are printed.

#### 	[1-1-2-2. Proc structure](#table-of-contents)

**Every variable newly declared in proc structure should be reinitialized same as already declared variable in wait().**

**int tick_used**

There should be a variable in a proc structure which stores the cpu time that a process uses. It is incremented at every tick and is reinitialized to zero only when priority_boost() is called. Later, this variable could be used to protect the scheduler from gaming.

**int time_quantum_used**

This variable is used to get the timing of call yield(). Like tick_used, it is increased at every tick and reinitialized to zero in priority_boost(). The difference is that it is also initialized before yield(). Furthermore, it should be initialized when a process relinquish cpu resource.

**int level_of_MLFQ**

This variable represents the level of queue a process is belong to.

These three variable is initialized in allocproc().

#### [1-1-2-3. System Calls](#table-of-contents)

**int sys_yield()**

Call yield() which is already existing function.

**int sys_getlev(void)**

Return the variable 'level_of_MLFQ' that is in the proc structure.

#### 	[1-1-2-4. ptable(Queues)](#table-of-contents)

We need three queues, but it is implemented in a one queue. The three queues will be implemeneted logically in a queue.

**struct proc proc\[NPROC\]**

The xv6 has only one queue in ptable for process scheduling. It is an array of proc structure and the name of the array is 'proc'. The 'NPROC' is already defined as 64 which means the maximum number of processes the xv6 can handle.

**int MLFQ_time_quantum[NMLFQ]**

This variable is needed to holds a time quantum of a queue. It is used whether a process yields or not. It is initialized in pinit().

**int MLFQ_tick_used**

This variable is used to call priority_boost(). A value becomes equal or more than a hundred, priority_boost() is called, and it is reinitialized.

**int queue_level_at_most**

This variable indicates a maximum leve of running process. The level equal or lower than this variable could be run.

**int min_of_run_proc_level**

This variables shows the highest level of run processes.

##### Below three functions are used to access the variable in table.

**int get_time_quantum(int level)**

This function returns a time quantum of argument level. If a process is in stride queue, it returns 1.

**int get_MLFQ_tick_used(void)**

This function returns a value of 'ptable.MLFQ_tick_used'.

**void increase_MLFQ_tick_used(void)**

This function add one to 'ptable.MLFQ_tick_used'.

#### 	[1-1-2-5. Algorithm](#table-of-contents)

My algorithm is basically same with xv6's. I use a same process array which name is 'ptable.proc'. I implemented MFLQ logically. Every process has an integer variable 'level_of_MLFQ'. It indicates a level of queue that a process belong to.

In scheduler function, an integer variable 'queue_level_at_most' in ptable is used. In this variable, smaller value has higher priority than bigger value. The variable's meaning is that processes in the MLFQ can be selected to the level of a value in the 'queue_level_at_most'. This variable is initialized to the last level right before starting of searching. It is reinitialized when searching of last priority queue is end.

Another integer variable used in scheduler function is 'min_of_run_proc_level'. It means the MLFQ level of process which is run during one traverse of proc array. This is initialized to the value of last level like 'queue_level_at_most' but has a difference. It is reinitialized when searching of each level queue is end.

These two variable('queue_level_at_most', 'min_of_run_proc_level') are used to choose a process in right level to be run.

**Finding a process to be run**

To find a process to be run, scheduler searchs from the start of 'ptable.proc' array to the end of it. An initial value of 'queue_level_at_most' is the last value. Any process could be selected to be run. 

When a selected process which has smaller value in its 'level_of_MLFQ', the value is assigned to 'queue_level_at_most' and 'min_of_run_proc_level'. No process whose priority is lower than the selected process can run in this searching. In the end of searching, scheduler checks the value of 'min_of_run_proc_level' which has same value with 'queue_level_at_most'. Here are three cases.

1. min_of_run_proc_level == 0
   - A process of highest prioirty was run. We should not increase a value of 'queue_level_at_most' because of the probability of process existing in the highest level.
2. min_of_run_proc_level == 1
   - A process of second prioirty was run. We should not increase a value of 'queue_level_at_most' because of the probability of process existing in the highest level. 
   - Also, there is probability that new process is added to the highest queue. It is okay because we can run processes that has higher priority value than 'queue_level_at_most'. The value of 'queue_level_at_most' is 1 in this context.
3. min_of_run_proc_level == 2
   - It indicates two things.
     - First, There is no process in the proc array to be run.
     - Second, There are only process whose priority is lowest in the proc array.
   - In both cases, what we have to do is same. Increase 'queue_level_at_most' to make the search restarting. You can think that "Why do we restart the searching? Is there any problem when we do not increase the value of 'queue_level_at_most' and stay in while loop?". Yes it has. Try it. we cannot escape the OS initializing. The reason is not obvious because of my superficial understanding of OS. Whatever, we should break the while loop and do it again.

**Moving a process to a lower level**

When a process uses whole time quantum, it should be moved to the lower level of queue. This moving could be made by increasing the value of the variable 'level_of_MLFQ' in proc structure. If a process is in last level, do nothing.

**Going to next level queue**

The initial value of 'queue_level_at_most' is the last level and its value is changed when a process whose 'level_of_MLFQ' is smaller than 'queue_level_at_most'. If 'queue_level_at_most' is zero, there is no way to run processes in lower priority. At the end of a searching, searching is restarted and 'queue_level_at_most' is reinitialized to the last level. If there is no process which has higher priority than the process you want to run, the process you want will run.

**A new process is generated**

If a new process is generated, it has highest priority. So change the values of both two variable'min_of_run_proc_leve' and 'queue_level' to zero. The new process can have cpu resource before one traverse of the proc array.

**priority_boost()**

The priority boost should be executed when MLFQ_tick_used is equal or larger than a hundred. The priority boost is implemented in 'proc.c' as a function and called in 'trap.c'. In every process, the three variables whose names are 'level_of_MLFQ' and 'tick_used' and 'time_quantum_used' are set to zero. It means that all processes are in the highest level of queue, and they can use cpu time at most five ticks. 

My MLFQ algorithm is quite complicating because I did not use physical queues. I expect that, however, my xv6 is faster than other xv6s that using physical queue because I did not use insert, find and delete function when controlling queues.

## [1-2. Combining the stride scheduling algorithm with MLFQ](#table-of-contents)

### [1-2-1. Requirements](#table-of-contents)

- System Calls
  - Make the system call (i.e. cpu_share) that requests the portion of CPU andguarantees the calling process to be allocated that CPU time.
- CPU Share
  - Total stride processes are able to get at most 80% of CPU time.
  - Exception handling is needed for exceeding request.
  - The rest 20% of CPU time should run for the MLFQ scheduling which is the default scheduling in this project.

### [1-2-2. Design](#table-of-contents)

#### [1-2-2-1. Global Variable](#table-of-contents)

**\#define NSTRIDE 10000**
A large number is needed to indicate a large number which will be divided by required cpu share. It is defined in 'param.h'

#### [1-2-2-2. Proc sturcture](#table-of-contents)

**Every variable newly declared in proc structure should be reinitialized in wait() same as already declared variable.**

**int cpu_share**

A variable to store a ticket amount is needed. The ticket amount is a cpu share that a process request. I restrict this value to an integer that could get a value from 1 to 80. Its meaning is a percentage of cpu share that a process want to get. If its value is zero, the process is in MLFQ. If its value is not zero, the process is in the stride queue.

**int stride**

A variable to store a stride is needed. This is determined by dividing an arbitrary large number with the ticket amount. The arbitrary large number is a constant.

**int stride_count**

A variable to store a count(pass value) is also needed. It is a sum of strides. The scheduler uses this variable to select a process to run.

These variable are initialized in allocproc().

#### [1-2-2-3. ptable](#table-of-contents)

**struct proc* stride_queue[NPROC + 1]**

This is an array for implementing a heap. Key value is proc->stride_count.

**int sum_cpu_share**

A variable that store a sum of required cpu share is needed. It is initialized in pinit().

**int stride_queue_size**

The value in this variable is a current size of the stride queue.

**int stride_time_quantum**

The value in this variable is an average of MLFQ_time_quantum array.

**int stride_tick_used**

The value in this variable is an average of MLFQ_time_quantum array.

**int set_sum_cpu_share(int sum_cpu_share)**

If argument is smaller than zero or bigger than eighty, it returns -1. Otherwise, it returns zero.

#### [1-2-2-4. System Calls](#table-of-contents)

**int set_cpu_share(int)**

This system call is implemented in 'proc.c'. The parameter must be between one and eighty. A value of the parameter will be a value of 'cpu_share' in proc structure. Add a parameter to the variable 'sum_cpu_share' in ptable. An exception occurs at following situation:

- A value of the parameter is smaller than one or bigger than eighty.
- A value of 'sum_cpu_share' is bigger than eighty.

When the exception occurs, this function returns -1.

If parameter is valid, it inserts a process to the stride queue. The queue is priority queue and implemented by a heap using array of proc structure pointers. The key value is proc->stride_count. The inserted process will be the root of the heap.

If the function is normal state, reutrn zero.

When a process in the stride queue, deletion is executed in exit() funtion.

#### [1-2-2-5. Variables in scheduler()](#table-of-contents)

**int choosing_stride_or_MLFQ**

If this variable's value is one, the procedure of choosing the stride queue or MLFQ is executed. If zero, select chosen queue again. Normally, it is the MLFQ when the value of choosing_stride_or_MLFQ is zero.

**int stride_is_selected**

We select the stride queue or the MLFQ when above variable(choosing_stride_or_MLFQ) has one. The variable 'stride_is_selected' has one if the stride queue is selected.

**struct proc* p_mlfq**

By the scheduling algorithm I made, the status of the MLFQ can be effected by the procedure of the stride queue. This variable prevent the MLFQ from being affected. It backs up variable 'p' before being affected by the stride queue to restore 'p' to old value.

**int before_MLFQ_used_tick**

If a process in the MLFQ is so fast that it does not use at least one cpu clock, we cannot control the cpu resource because a process in the stride queue use a one clock. In this situation, the cpu resource is concentrated to a process in the stride queue. This variable back-ups the value of MLFQ_tick_used to check whether a process uses at least a one clock or not.

#### [1-2-2-6. Algorithm](#table-of-contents)

**Basic Algorithm**

The MLFQ we design uses round robin algorithm. A queue managed by the stride algorithm(I will call it the stride queue) will be a highway of processes. A process goes to the stride queue when the system call set_cpu_share() is called. A programmer making a user program on my xv6 can use the system call when a large amount of cpu resource is needed.

As entering the stride queue, the process's pass value will be the lowest value among the pass values in the queue for preventing a process from monopolizing the cpu. The stride queue is a priority queue and implemented by heap structure to select a process of minimum pass value. The process of a minimum pass value will run.

- Priority queue insert: set_cpu_share()

- Priority queue increase key: scheduler()
- Priority queue delete: wait()

**In scheduler()**

Select MLFQ or the stride algorithm. If sum_cpu_share is zero, select MLFQ. If not, call rand() and divide a reutrn value of rand() with a hundred, and get a remainder. This remainder will be stored in the variable 'queue_selector'. If the remainder is smaller than sum_cpu_share, the stride algorithm will be selected. If not, MLFQ will be selected. This procedure is in select_stride_or_MLFQ().

When the stride_queue is selected, it finds a process to be run in the stride queue. We use the heap, so we do not need to find a process if we need only a process of minimum stride_count. The process of a minimum stride_count is the root of heap. The reason we find a process to be run is that a status of a process should be 'RUNNABLE'.

If a process is found, run it. After the running, the status of MLFQ has been changed because the variable 'p' is affected by the stride queue. The old value of 'p' will be restored.

**In exit()**

When a process is done, the pointer of the process should be removed in the stride queue. This is executed in exit().

------

The scheduler is pretty fast when the first of implementation, but I refactored my codes for readibility, or made functions to reduce the complexity of the scheduler code. Then it slightly slowed down. The fast version is in branch whose name is [xv6_stride_MLFQ_fast(not_refactored)](https://hconnect.hanyang.ac.kr/2017_ELE3021_13064/2017_ELE3021_2012027390/tree/xv6_stride_MLFQ_fast_(not_refactored)).
