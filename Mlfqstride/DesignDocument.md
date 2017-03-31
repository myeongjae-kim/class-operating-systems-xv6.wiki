# 1.MLFQ and Stride Scheduling Design Document

## 1-1.MLFQ
### 1-1-1.Requirements

#### 3-level feedback queue

- Round Robin
  - Time quantum
      - 1st queue:     1t
      - 2nd queue:    2t
      - 3rd queue:    4t
  - Priority boost

#### 1-1-2.Design

##### Global Variable

The 'ticks' is the name of global variable showing how many clocks have passed. We can use this variable to check a cpu time that a process uses. Subtract the 'ticks' of the start of process job from the 'ticks' of the end of it. Then we can get the cpu time that the process uses.

The type of the 'ticks' is 'uint'. There is a probability of overflowing. If the 'ticks' of the end is smaller than 'ticks' of the start, invert the order of operands.

##### Proc structure

There should be a variable in a proc structure which stores the cpu time that a process uses.

Another variable is needed which holds a time quantum of the queue it is belong to. This variable is used whether a process yields or not.

A variable to sum up cpu times a process uses is needed. This variable is used to priority boost.

##### Queues

We need three queues. 

xv6 has only one queue(ptable) for process scheduling. Make three queues as using arrary. There queues need time quantum variable respectively. Add a variable to ptable structure to indicate a time quantum of a queue. The variables should be initialized in pinit(), and we can use a for loop to double time quantum.

##### Algorithm

When a process is executed, it is belonged to highest priority queue. //TODO



## 1-2.Combining the stride scheduling algorithm with MLFQ