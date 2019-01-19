# 1. MLFQ and Stride Scheduling: Specification

Below specification is from [this](https://github.com/myeongjae-kim/class-operating-systems-xv6/blob/master/reqs/Project2_CPU_scheduling.pdf) and [this](https://github.com/myeongjae-kim/class-operating-systems-xv6/blob/master/reqs/Project2_Milestone2_Specifications_Supplement.pdf) document.

## Table of Contents

- [1. Process Scheduler](#1-process-scheduler)
   - [1-1. Multilevel Feedback Queue Scheduling](#1-1-multilevel-feedback-queue-scheduling)
   - [1-2. Stride Scheduling](#1-2-stride-scheduling)
- [2. Project Milestones](#2-project-milestones)
   - [2-1. The First Milestone](#2-1-the-first-milestone)
   - [2-2. The Second Milestone](#2-2-the-second-milestone)
- [3. Implementation Specification](#3-implementation-specification)
   - [3-1. Original xv6 scheduler(default scheduler in xv6)](#3-1-original-xv6-schedulerdefault-scheduler-in-xv6)
   - [3-2. MLFQ(Multi-level feedback queue) scheduling](#3-2-mlfqmulti-level-feedback-queue-scheduling)
   - [3-3. Stride scheduling](#3-3-stride-scheduling)
   - [3-4. Required system calls](#3-4-required-system-calls)
   - [3-5. Scheduling Scenario](#3-5-scheduling-scenario)

## [1. Process Scheduler](#table-of-contents)

CPU scheduling is the basis of multiprogrammed operating systems. The CPU scheduler chooses the best candidate among available processes, and this leads the operating system to make best use of resources efficiently, thus being more productive. There is an operating system module that selects the next jobs to be admitted into the system and the next pro- cess to run. We call the module a process scheduler.In this project, our goal is improving xv6 process scheduler by implementing the process scheduler as a combination of multi-level feedback queue and stride scheduling method.

### [1-1. Multilevel Feedback Queue Scheduling](#table-of-contents)

Unlike multilevel queue scheduling algorithm where processes are permanently assigned to a queue, multilevel feedback queue scheduling allows a process to move between queues. This movement is facilitated by the characteristic of the CPU burst of the process. If a pro- cess uses too much CPU time, it will be moved to a lower-priority queue. This scheme leaves I/O-bound and interactive processes in the higher priority queues. In addition, a process that waits too long in a lower-priority queue may be moved to a higher priority queue. This form of aging (or priority boosting) also helps to prevent starvation of certain lower priority processes.

### [1-2. Stride Scheduling](#table-of-contents)

Stride scheduling is a deterministic resource proportional-share algorithm. By interpreting the stake of a resource using the concept of stride the algorithm overcomes unfairness of lottery algorithm which is the basic proportional share scheduling method.

## [2. Project Milestones](#table-of-contents)

### [2-1. The First Milestone.](#table-of-contents)

Design new scheduler with MLFQ and Stride on the abstraction level. Follow steps below, because it should be implemented incrementally.

1. First step: MLFQ
   1. 3-level feedback queue.
   2. Each level of queue adopts Round Robin policy with t, 2t, 4t time quantum  respectively.
   3. To prevent starvation, priority boost is required.
2. Second step: Combine the *stride scheduling* algorithm with MLFQ
   1. Make the system call (i.e. cpu_share) that requests the portion of CPU and guarantees the calling process to be allocated that CPU time.
   2. Total stride processes are able to get at most 80% of CPU time. Exception handling is needed for exceeding request.
   3. The rest 20% of CPU time should run for the MLFQ scheduling which is the  default scheduling in this project.
3. **Due Date:** April 4

### [2-2. The Second Milestone.](#table-of-contents)

Implement the newly designed scheduler. Observe its be-haviour and make a report.

**IMPORTANT**: Never proceed to this milestone unless your design gets confirmed by TAs or the professor.

1. For implementation detail, the additional specification will be uploaded soon.
2. **Due Date:** April 23

## [3. Implementation Specification](#table-of-contents)

### [3-1. Original xv6 scheduler(default scheduler in xv6)](#table-of-contents)

Xv6 uses RR (Round Robin) scheduling as a default scheduling algorithm. When a timer interrupt occurs, a currently running process is switched over to the next runnable process. The time interval between consecutive timer interrupts is called a tick. The default value set for the tick in xv6 is about 10ms.

### [3-2. MLFQ(Multi-level feedback queue) scheduling](#table-of-contents)

1. MLFQ consists of three queues with each queue applying the round robin scheduling.
2. The scheduler chooses a next ready process from MLFQ. If any process is found in the higher priority queue, a process in the lower queue cannot be selected until the upper level queue becomes empty.
3. Each queue has different time quantum.
   1. The highest priority queue: 5ticks
   2. Middle priorit yqueue: 10ticks
   3. The lowest priority queue: 20ticks
4. To prevent starvation, priority boosting needs to be performed periodically.
   1. The priority boosting is the only way to move the process upward.
   2. Frequency of the priority boosting: 100ticks
5. MLFQ should always occupy at least 20% of CPU share.
6. We assume that there is no gaming the scheduler situation.

### [3-3. Stride scheduling](#table-of-contents)

1. If a process wants to get a certain amount of CPU share, then it invokes a new system call to set the amount of CPU share.
2. When a process is newly created, it initially enters MLFQ. The process will be managed by the stride scheduler only if the set_cpu_share() system call has been invoked.
3. The total sum of CPU share requested from processes in the stride queue can not exceed 80% of CPU time. Exception handling needs to be properly imple- mented to handle oversubscribed requests.

### [3-4. Required system calls](#table-of-contents)
Following system calls should be newly implemented for this project, and TAs will assume all these system calls are implemented in your xv6 kernel when testing your kernel:

1. yield: yield the cpu to the next process
   1. int sys_yield(void)
2. getlev: get the level of current process ready queue of MLFQ. Returns one of the index of MLFQ (0/1/2)
   1. int sys_getlev(void)
3. set_cpu_share: inquires to obtain cpu share(%).
   1. int sys_set_cpu_share(void) - wrapper
   2. int set_cpu_share(int)

### [3-5. Scheduling Scenario](#table-of-contents)

| Event                                 | MLFQ CPU % | Stride CPU % | Total CPU % |
| ------------------------------------- | ---------- | ------------ | ----------- |
| Create Process1                       | 100        | 0            | 100         |
| Create Process2                       | 100        | 0            | 100         |
| Process2.set_cpu_share(20)            | 80         | 20           | 100         |
| Create Process3                       | 80         | 20           | 100         |
| Process2.set_cpu_share(50)            | 30         | 70           | 100         |
| Process2.set_cpu_share(30) - **FAIL** | 30         | 70           | 100         |
| Process1.exit                         | 30         | 70           | 100         |
| Process2.exit                         | 50         | 50           | 100         |
| Process3.exit                         | 100        | 0            | 100         |

