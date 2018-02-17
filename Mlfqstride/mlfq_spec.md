# 1. MLFQ and Stride Scheduling: Specification

Below specification is from [this](https://github.com/hrzon/Class_OperatingSystems_xv6/blob/master/reqs/Project2_CPU_scheduling.pdf) and [this](https://github.com/hrzon/Class_OperatingSystems_xv6/blob/master/reqs/Project2_Milestone2_Specifications_Supplement.pdf) document.

## 1. Process Scheduler

CPU scheduling is the basis of multiprogrammed operating systems. The CPU scheduler chooses the best candidate among available processes, and this leads the operating system to make best use of resources efficiently, thus being more productive. There is an operating system module that selects the next jobs to be admitted into the system and the next pro- cess to run. We call the module a process scheduler.In this project, our goal is improving xv6 process scheduler by implementing the process scheduler as a combination of multi-level feedback queue and stride scheduling method.

### 1-1. Multilevel Feedback Queue Scheduling

Unlike multilevel queue scheduling algorithm where processes are permanently assigned to a queue, multilevel feedback queue scheduling allows a process to move between queues. This movement is facilitated by the characteristic of the CPU burst of the process. If a pro- cess uses too much CPU time, it will be moved to a lower-priority queue. This scheme leaves I/O-bound and interactive processes in the higher priority queues. In addition, a process that waits too long in a lower-priority queue may be moved to a higher priority queue. This form of aging (or priority boosting) also helps to prevent starvation of certain lower priority processes.

### 1-2. Stride Scheduling

Stride scheduling is a deterministic resource proportional-share algorithm. By interpreting the stake of a resource using the concept of stride the algorithm overcomes unfairness of lottery algorithm which is the basic proportional share scheduling method.

## 2. Project Milestones

1. **The First Milestone**. Design new scheduler with MLFQ and Stride on the abstraction level. Follow steps below, because it should be implemented incrementally.
   1. First step: MLFQ
      1. 3-level feedback queue.
      2. Each level of queue adopts Round Robin policy with t, 2t, 4t time quantum  respectively.
      3. To prevent starvation, priority boost is required.
   2. Second step: Combine the *stride scheduling* algorithm with MLFQ
      1. Make the system call (i.e. cpu_share) that requests the portion of CPU and guarantees the calling process to be allocated that CPU time.
      2. Total stride processes are able to get at most 80% of CPU time. Exception handling is needed for exceeding request.
      3. The rest 20% of CPU time should run for the MLFQ scheduling which is the  default scheduling in this project.
   3. **Due Date:** <span style="color: red;">April 4</span>

2. **The Second Milestone.** Implement the newly designed scheduler. Observe its be-haviour and make a report.

   <span style="color: red">**IMPORTANT**: Never proceed to this milestone unless your design gets confirmed by TAs or the professor.</span>

   1. For implementation detail, the additional specification will be uploaded soon.
   2. **Due Date:** <span style="color: red;">April 23</span>