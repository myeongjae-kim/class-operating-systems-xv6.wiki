# 1.MLFQ and Stride Scheduling Design Document

## MLFQ
### Requirements

#### 3-level feedback queue

- Round Robin
  - Time slice
    - 1st queue:	1t
    - 2nd queue:	2t
    - 3rd queue:	4t
  - Priority boost

#### Design

There should be a variable in proc structure which stores the cpu time that the process use.



## Combining the stride scheduling algorithm with MLFQ