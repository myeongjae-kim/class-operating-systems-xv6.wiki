# 1.MLFQ and Stride Scheduling Design Document

## 1-1.MLFQ
### 1-1-1.Requirements

#### 3-level feedback queue

- Round Robin
  - Time quantum
      - 1st queue: 1t
      - 2nd queue: 2t
      - 3rd queue: 4t
  - Priority boost

### 1-1-2.Design

#### 	1-1-2-1.Global Variable

The 'ticks' is the name of global variable showing how many clocks have passed. We can use this variable to check a cpu time that a process uses. Subtract the 'ticks' of the start of process job from the 'ticks' of the end of it. Then we can get the cpu time that the process uses.

The type of the 'ticks' is 'uint'. There is a probability of overflowing. If the 'ticks' of the end is smaller than 'ticks' of the start, invert the order of operands.

#### 	1-1-2-2.Proc structure

There should be a variable in a proc structure which stores the cpu time that a process uses.

Another variable is needed which holds a time quantum of the queue it is belong to. This variable is used whether a process yields or not.

The other variable is needed to sum up cpu times a process uses. This variable is used to prevent gaming.

#### 	1-1-2-3.Queues

We need three queues.

xv6 has only one queue(whose name is ptable) for process scheduling. Make three queues as using arrary. Three queues need time quantum variable respectively. Add a variable to ptable structure to indicate a time quantum of a queue. The other variable should be added to indicate a time allotment of each queue for preventing gaming. These variables should be initialized in pinit().

Each level of queue adopts Round Robin policy.

#### 	1-1-2-4.Algorithm

When a process is executed, it is belong to the queue of highest priority. If a process job is done within the time quantum of highest queue, it goes to the end of the same queue. If a process job is not done within the time quantum, it goes to the end of a queue of next priority and yields. 

If a queue of highest priority is empty, run a runnable process in the queue of second priority, If it is empty, run a runnable process in the queue of last priority. If a process job is not done within the time quantum of the last queue, the process yields and goes to the end of the same queue.

If a process uses cpu times more than the allotment of the queue, it moves to the queue of next priority, and the variable showing cpu times is initialized to zero.

If a certain time passes, do priority boost. Every process of all queues moves to the first queue.

## 1-2.Combining the stride scheduling algorithm with MLFQ

### 1-2-1.Requirements

#### 1-2-1-1.System Call

- Make the system call (i.e. cpu_share) that requests the portion of CPU andguarantees the calling process to be allocated that CPU time.

#### 1-2-1-2.CPU Share

- Total stride processes are able to get at most 80% of CPU time.
- Exceptionhandling is needed for exceeding request.
- The rest 20% of CPU time should run for the MLFQ scheduling which is the default scheduling in this project.

### 1-2-2.Design

#### 1-2-2-1.Global Variable

A large number is needed to indicate the whole cpu resource. It could be an arbitrary number.

#### 1-2-2-2.Proc sturcture

A variable to store a ticket amount is needed. The ticket amount is a cpu share that a process request. I restrict this value to an integer that could get a value from 1 to 100. Its meaning is a percentage of cpu share that a process want to get.

A variable to store a stride is needed. This is determined by dividing an arbitrary large number with the ticket amount. The  arbitrary large number is a constant.

A variable to store a count(pass value) is also needed. It is a sum of strides. The scheduler uses this variable to select a process to run.

#### 1-2-2-3.Algorithm

The MLFQ we design uses round robin algorithm. At the first and second queue, a process which uses cpu time longer than time quantum moves to a queue of lower priority. Therefore, round robin algorithm is used in the queue of lowest priority, actually.

The stride algorithm is the alternative algorithm of the round robin algorithm in the queue of lowest priority. I am going to make a fourth queue which is using stride algorithm. In the first, second and third queue, remaining processes are using a cpu time very short. They are not needed to be scheduled by stride algorithm. Furthermore, the stride algorithm is not a good choice when controlling a lot of I/O jobs.

A system call whose name is 'cpu_share' modify the value of a ticket amount variable. There should be a default ticket amount. If a process does not call 'cpu_share', it gets a default ticket amount and a default stride.

If a process overs the time quantum of the third queue, it goes to the fourth queue which is controlled by stride algorithm. This process is in the fourth queue to the end of the process regardless of the priority boost of MLFQ. If the fourth queue is empty, 100% cpu time is used to run processes in MLFQ. If the sum of required cpu share of processes in the fourth queue is under 80%, the fourth queue is selected as much as they want. If it is over 80%, exception is occured and the ratio of the MLFQs and the fourth queue is fixed to 20% and 80%. When the sum of the cpu share of processes in the fourth queue becomes under 80%, fixed ratio is released and the MLFQ gets more cpu share.

We use the stride algorithm in the fourth queue. As entering this queue, the process's pass value will be the lowest value among the pass values in the queue for preventing monopolizing the cpu. The fourth queue is a priority queue and implemented by a heap structure to select a process of minimum pass value. The process of a minimum pass value will be run.