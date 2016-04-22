cmi5 Working Group Meeting Minutes – April 22nd, 2016

**<u>Attendees</u>**
* Bill McDonald - cmi5 working group leader
* Andy Johnson - ADL
* Art Werkenthin - RISC
* Ben Clark - Rustici Software
* Brian Miller - Rustici Software
* Dennis Hall - eLearning Templates
* Ray Lowery - Pratt & Whitney
* Henry Ryng - inXsol
* David Pesce - Exputo
* Patrick Selby - LexisNexis
* Christopher Thompson - Medcom Inc
* Mike Kennedy - Workday
* Giovanni Sorrentino - E-CO e-Learning Studio


**<u>Notes<u/>**

**Release Schedule**

The group reaffirmed its commitment to the issue April 30 freeze and June 1 release


**All Previous CMI-5 Meeting Minutes**

https://github.com/AICC/CMI-5_Spec_Current/wiki

**CMI-5 on GitHub:**

https://github.com/AICCcmi5 Working Group Meeting Minutes – April 15th, 2016

**<u>Attendees</u>**
* Bill McDonald - cmi5 working group leader
* Andy Johnson - ADL
* Art Werkenthin - RISC
* Ben Clark - Rustici Software
* Brian Miller - Rustici Software
* Dennis Hall - eLearning Templates
* Ray Lowery - Pratt & Whitney
* Henry Ryng - inXsol
* David Pesce - Exputo
* Christopher Thompson - Medcom Inc
* Mike Kennedy - Workday

**<u>Notes<u/>**

**Release Schedule**

The group reaffirmed its commitment to a June 1 release.
Pull requests will be drafted before weekly meetings.  Pull requests with 3+ member consensus will be merged before meeting.

**Issue #437 - The LMS MUST NOT issue multiple statements with "Satisfied"**
The group agreed to change section 9.3.9 as follows:

> **9.3.9 Satisfied**
>
> The LMS SHOULD NOT issue multiple statements with "Satisfied" for the same AU within a given AU session or course registration for a given learner.

This issue was corrected and merged immediately following the meeting.

**Issue #432 - Multiple Passed/Failed, Completed within a Registration for an AU and MoveOn**

After much discussion, the group agreed to resolve this issue in the following manner.

(All specification language for the following will have the "MUST" compliance level) : 

1. Passed & completed are Registration specific. (only one completed & passed statement per registration is allowed)
1. Failed is session specific (only one failed statement per session)
1. Failed Statements not allowed after a Passed statement is issued (within the same registration)
1. AU Violations of these rules are either Rejected or Voided by the LMS.

***

**All Previous CMI-5 Meeting Minutes**

https://github.com/AICC/CMI-5_Spec_Current/wiki

**CMI-5 on GitHub:**

https://github.com/AICC