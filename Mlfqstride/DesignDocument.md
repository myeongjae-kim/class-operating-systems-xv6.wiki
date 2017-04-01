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

#### 	Global Variable

The 'ticks' is the name of global variable showing how many clocks have passed. We can use this variable to check a cpu time that a process uses. Subtract the 'ticks' of the start of process job from the 'ticks' of the end of it. Then we can get the cpu time that the process uses.

The type of the 'ticks' is 'uint'. There is a probability of overflowing. If the 'ticks' of the end is smaller than 'ticks' of the start, invert the order of operands.

#### 	Proc structure

There should be a variable in a proc structure which stores the cpu time that a process uses.

Another variable is needed which holds a time quantum of the queue it is belong to. This variable is used whether a process yields or not.

The other variable is needed to sum up cpu times a process uses. This variable is used to prevent gaming.

#### 	Queues

We need three queues.

xv6 has only one queue(whose name is ptable) for process scheduling. Make three queues as using arrary. Three queues need time quantum variable respectively. Add a variable to ptable structure to indicate a time quantum of a queue. The other variable should be added to indicate a time allotment of each queue for preventing gaming. These variables should be initialized in pinit().

Each level of queue adopts Round Robin policy.

#### 	Algorithm

When a process is executed, it is belong to the queue of highest priority. If a process job is done within the time quantum of highest queue, it goes to the end of the same queue. If a process job is not done within the time quantum, it goes to the end of a queue of next priority and yields. 

If a queue of highest priority is empty, run a runnable process in the queue of second priority, If it is empty, run a runnable process in the queue of last priority. If a process job is not done within the time quantum of the last queue, the process yields and goes to the end of the same queue.

If a process uses cpu times more than the allotment of the queue, it moves to the queue of next priority, and the variable showing cpu times is initialized to zero.

If a certain time passes, do priority boost. Every process of all queues moves to the first queue.

## 1-2.Combining the stride scheduling algorithm with MLFQ

### 1-2-1.Requirements

#### System Call

- Make the system call (i.e. cpu_share) that requests the portion of CPU andguarantees the calling process to be allocated that CPU time.

#### CPU Share

- Total stride processes are able to get at most 80% of CPU time.
- Exceptionhandling is needed for exceeding request.
- The rest 20% of CPU time should run for the MLFQ scheduling which is the default scheduling in this project.

### 1-2-2.Design

#### Global Variable

A large number is needed to indicate the whole cpu resource. It could be an arbitrary number.

#### Proc sturcture //TODO

a variable to store a ticket amount.

a variable to store a stride.

a variable to store a count(pass value).