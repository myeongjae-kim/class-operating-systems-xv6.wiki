# 1. MLFQ and Stride Scheduling Design Document

## 1-1. MLFQ
### 1-1-1. Requirements:

#### 3-level feedback queue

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

### 1-1-2. Design

#### 1-1-2-0. #define MJ_DEBUGGING

\#define MJ_DEBUGGING is in 'param.h'. If it is defined, debugging messages are printed.

#### 	~~1-1-2-1. Static Variable~~

~~**char proc_states[NPROC]**~~
~~This array shows a status of a process regardless of its MLFQ level.~~ 

~~As the xv6 allows processes to be created maximum 64, I am not going to change the maximum number. 64 is defined as NPROC in 'defs.h'. If I make three queues, 192(=64 * 3) proc structure pointers are made. A state of a process is in proc strucutre so when the xv6 makes a new process, it should traverse whole three queue to find unused number (and this number is 0~63). This is inefficient and I have made an array of process states to solve the inefficiency. When creating or terminating a process, proc_states is used to show a state of the process pointer.~~

#### 	1-1-2-2. Proc structure

**int tick_used**
There should be a variable in a proc structure which stores the cpu time that a process uses. It is incremented at every tick and is reinitialized to zero only when priority_boost() is called. Later, this variable could be used to protect the scheduler from gaming.

**int time_quantum_used**
This variable is used to get the timing of call yield(). Like tick_used, it is increased at every tick and reinitialized to zero in priority_boost() and before yield(). It also should be initialized when a process relinquish cpu resource.

**int level_of_MLFQ**
This variable represents the level of queue a process is belong to.

These three variable is initialized in fork().

#### 1-1-2-3. System Calls

**int sys_yield()**
Call yield() which is already existing function.

**int sys_getlev(void)**
Return the variable levelOfMLFQ that is in the proc structure.

#### 	1-1-2-4. ptable(Queues)

We need three queues, but it is implemented in a one queue. The three queues will be implemeneted logically in a queue.

**struct proc proc\[NPROC\]**
The xv6 has only one queue in ptable for process scheduling. It is an array of proc structure and the name of the array is 'proc'. The 'NPROC' is already defined as 64 which means the maximum number of processes the xv6 can handle.

**int time_quantum[NMLFQ]**
This variable is needed to holds a time quantum of a queue. It is used whether a process yields or not. It is initialized in pinit().

**int get_time_quantum(int level)**
This is a function that returns a value of time_quantum[level] which is in ptable.

#### 	1-1-2-5. Algorithm

**Finding a process to be run**
To find a process to be run, the queue which name is 'proc' could be traversed up to three times(three is the number of logical queues). Find a process whose level_of_MLFQ is 0. If it cannot be found, find a process whose level_of_MLFQ is smaller or equal to 1. This procedure is repeated to the last level. 

**Moving a process to the lower level**
When a process uses whole time quantum, it should be moved to the lower level of queue. This moving could be made by increasing the value of the variable whose name is 'level_of_MLFQ' in proc structure. If a process is in last level, do nothing.

**priority_boost()**
The priority boost should be executed at every 100 ticks. When a value of the variable 'ticks' is multiples of 100, do boost. It is implemented in 'proc.c' as a function and called in 'trap.c'. In every process, the three variables whose names are 'level_of_MLFQ' and 'tick_used' and 'time_quantum_used' are set to zero. It means that all processes are in the highest level of queue, and they can use cpu time at most five ticks. 



## 1-2. Combining the stride scheduling algorithm with MLFQ

### 1-2-1. Requirements

- System Calls
  - Make the system call (i.e. cpu_share) that requests the portion of CPU andguarantees the calling process to be allocated that CPU time.
- CPU Share
  - Total stride processes are able to get at most 80% of CPU time.
  - Exceptionhandling is needed for exceeding request.
  - The rest 20% of CPU time should run for the MLFQ scheduling which is the default scheduling in this project.

### 1-2-2. Design

//TODO. rand() will be used as a selector choosing the MLFQ or the stride algorithm.

#### 1-2-2-1. Global Variable

A large number is needed to indicate the whole cpu resource. It could be an arbitrary number.

#### 1-2-2-2. Proc sturcture

A variable to store a ticket amount is needed. The ticket amount is a cpu share that a process request. I restrict this value to an integer that could get a value from 1 to 100. Its meaning is a percentage of cpu share that a process want to get.

A variable to store a stride is needed. This is determined by dividing an arbitrary large number with the ticket amount. The  arbitrary large number is a constant.

A variable to store a count(pass value) is also needed. It is a sum of strides. The scheduler uses this variable to select a process to run.

#### 1-2-2-3. Algorithm

The MLFQ we design uses round robin algorithm. At the first and second queue, a process which uses cpu time longer than time quantum moves to a queue of lower priority. Therefore, round robin algorithm is used in the queue of lowest priority, actually.

The stride algorithm is the alternative algorithm of the round robin algorithm in the queue of lowest priority. I am going to make a fourth queue which is using stride algorithm. In the first, second and third queue, remaining processes are using a cpu time very short. They are not needed to be scheduled by stride algorithm. Furthermore, the stride algorithm is not a good choice when controlling a lot of I/O jobs.

A system call whose name is 'cpu_share' modify the value of a ticket amount variable. There should be a default ticket amount. If a process does not call 'cpu_share', it gets a default ticket amount and a default stride.

If a process overs the time quantum of the third queue, it goes to the fourth queue which is controlled by stride algorithm. This process is in the fourth queue to the end of the process regardless of the priority boost of MLFQ. If the fourth queue is empty, 100% cpu time is used to run processes in MLFQ. If the sum of required cpu share of processes in the fourth queue is under 80%, the fourth queue is selected as much as they want. If it is over 80%, exception is occured and the ratio of the MLFQs and the fourth queue is fixed to 20% and 80%. When the sum of the cpu share of processes in the fourth queue becomes under 80%, fixed ratio is released and the MLFQ gets more cpu share.

We use the stride algorithm in the fourth queue. As entering this queue, the process's pass value will be the lowest value among the pass values in the queue for preventing monopolizing the cpu. The fourth queue is a priority queue and implemented by a heap structure to select a process of minimum pass value. The process of a minimum pass value will be run.