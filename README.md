# FreeRTOS
#### Resource- https://www.udemy.com/course/mastering-rtos-hands-on-with-freertos-arduino-and-stm32fx

#### Myth
The Real-Time Computing is equivalent to fast computing 
#### Truth
The Real-Time Computing is equivalent to predictable computing 

#### Real-Time deals with guarantees, not with raw speed.
#### Having more processors, more RAM, faster bus interfaces does not make a system real time. A real time system deals with guarantees not with promises.

#### What is Real time ?
A Real time system is one in which the correctness of the
computations not only depends upon the logical
correctness of the computation, but also upon the time at
which the result is produced . If the timing constraints are
not met, system failure is said to have occurred.

#### What is Real time ? 

<img width="690" height="332" alt="image" src="https://github.com/user-attachments/assets/fcf8db11-3751-4a5a-b97a-f209b508d00d" />

You can observe in image that the response time of the Real Time Application (RTA) is almost firm for every execution iteration.
But in a Non Real-Time application(NRTA) the response time have drastic changes in each execution iteration.

#### What are Real time Applications(RTAs) ?
- RTAs are not fast executing applications.
- RTAs are time deterministic applications, that means, their response time to events is almost constant.
- There could be small deviation in RTAs response time, in terms of ms or seconds which will fall into the category of soft real time applications.
- Hard real time functions must complete within a given time limit. Failure to do so will result in absolute failure of the system.
- Time Deterministic – Response time to events is always almost constant .
- You can always trust RTAs in terms of its timings in responding to
events

#### Some Examples of Hard Real-Time and Soft Real-Time 
|Industry | Hard Real-time | Soft Real-time|
| :--- | :--- | :--- |
|Aerospace|Fault Detection, Aircraft Control|Display Screen|
|Finance | ATMs |Stock Market Websites|
|Industrial| Robotics, DSP |Temperature Monitoring|
|Medical|CT Scan, MRI, fMRI|Blood Extraction, Surgical Assist|
|Communications| QoS|Audio/Video Streaming, Networking, Camcorders|

#### What is a Real-Time Operating System ?
It’s a OS , specially designed to run applications with very precise timing and a high degree of reliability.
To be considered as "real-time", an operating system must have a known
maximum time for each of the critical operations that it performs. Some of
these operations include
- Handling of interrupts and internal system exceptions
- Handling of Critical Sections.
- Scheduling Mechanism , etc.

#### Examples of RTOS and GPOS
- GPOS
      Linux, Windows, iOS, Android.
- RTOS
      VxWorks, QNX, FreeRTOS, Integrity.

#### RTOS vs GPOS: Task Scheduling

##### GPOS
- In the case of a GPOS – task scheduling is not based on “priority” always!
- GPOS is programmed to handle scheduling in such a way that it manages to achieve high throughput.
- Throughput means – the total number of processes that complete their execution per unit time
- Some times execution of a high priority process will get delayed inorder to serve 5 or 6 low priority tasks. High throughput is achieved by serving 5 low priority tasks than by serving a single high priority one.
- In a GPOS, the scheduler typically uses a fairness policy to dispatch threads and processes onto the CPU.
- Such a policy enables the high overall throughput required by desktop and server applications, but offers no guarantees that high-priority, time critical threads or processes will execute in preference to lower-priority threads.
  
##### RTOS
- Where as in RTOS – scheduling is always priority based.
- Most RTOS use pre-emptive task scheduling method which is based on priority levels.
- On the other hand in RTOS, Threads execute in the order of their priority. If a high-priority thread becomes ready to run, it will take over the CPU from any lower-priority thread that may be executing.
- Here a high priority thread gets executed over the low priority ones. All “low priority thread execution” will get paused. A high priority thread execution will get override only if a request comes from an even high priority threads.

#### Does that mean , RTOS are very poor in throughput ?
- RTOS may yield less throughput than the General Purpose OS, because it always favors the high Priority task to execute first , but that does not mean, it has very poor throughput !
- A Quality RTOS will still deliver decent overall throughput but can sacrifice throughput for being deterministic or to achieve time predictability .
##### For the RTOS, achieving predictability or time deterministic nature is more important than throughput, but for the GPOS achieving higher throughput for user convenience is more important 

#### RTOS vs GPOS: Task Switching Latency 
- In Computing , Latency means “The time that elapses between a stimulus and the response to it”.
- Task switching latency means, that time gap between “A triggering of an event and the time at which the task which takes care of that event is allowed to run on the CPU” 

<img width="1127" height="532" alt="Screenshot 2026-12-18 155216" src="https://github.com/user-attachments/assets/9edee1d2-e4a7-41e4-941d-76158a76acb9" />
