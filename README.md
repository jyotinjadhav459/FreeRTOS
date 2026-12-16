# FreeRTOS
### Resource- https://www.udemy.com/course/mastering-rtos-hands-on-with-freertos-arduino-and-stm32fx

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

#### Some Examples of Hard Real-Time and Soft Real-Time 
|Industry | Hard Real-time | Soft Real-time|
| :--- | :--- | :--- |
|Aerospace|Fault Detection, Aircraft Control|Display Screen|
|Finance | ATMs |Stock Market Websites|
|Industrial| Robotics, DSP |Temperature Monitoring|
|Medical|CT Scan, MRI, fMRI|Blood Extraction, Surgical Assist|
|Communications| QoS|Audio/Video Streaming, Networking, Camcorders|


