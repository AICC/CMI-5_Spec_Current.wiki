cmi5 Working Group Meeting Minutes – June 9th, 2017

**<u>Attendees</u>**
* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Dennis Hall (Learning Templates)
* Henry Ryng (InXSOL)
* Ray Lowery (Pratt & Whitney)
* Christopher Thompson (


**<u>Notes</u>**

***
The group discussed the following issues:

**[Issue #549 - Are multiple overlapping launched sessions in one registration allowed?](https://github.com/AICC/CMI-5_Spec_Current/issues/549)** 

The short answer to this question is "No".  If the same AU is launched (with the same registration) before its previous launch session is closed, the LMS must issue an Abandoned statement.  See specification reference below:

> **9.3.6 Abandoned LMS Obligations**

> In the absence of a "Terminated" statement, the LMS MUST make the determination if an AU abnormally terminated a session by monitoring new statement or state API requests made for the same learner/course registration for a different AU. The LMS MUST record an "Abandoned" statement on behalf of the AU indicating an abnormal session termination. After recording an "Abandoned" statement, the LMS MUST NOT allow any additional statements to be recorded for that session.

This issue was closed.



**[Issue #550 -  Should no-fail-after-pass be per registration?](https://github.com/AICC/CMI-5_Spec_Current/issues/550)**


***



***
**<u>Discussion for next week</u>** 
* Discuss the addition of definitions Registration, Session, and Activity
* Develop cmi5 Conformance Testing Requirements

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/