cmi5 Working Group Meeting Minutes – January 15th, 2016

**<u>Attendees</u>**

* Bill McDonald - cmi5 Working Group Leader
* Bernard Bouyt - Airbus
* Andy Johnson – ADL (Leader for this particular meeting)
* Ben Clark – Rustici Software
* Brian Miller – Rustici Software
* Ray Lowery - Pratt & Whitney
* David Pesce - Exputo
* Mike Kennedy - Workday
* Christopher Thompson - Medcom Inc
* Charles Touron - ATSC 
* Anthony Altieri - American Red Cross
* Patrick Selby - LexusNexis




**<u>Notes<u/>**

**cmi5 Specification Changes**

The following pull requests were reviewed and applied:

**Issue #297 - cmi5 Statement Sequencing Issues (Per Oct 23 Meeting)**

The group agreed on the following change to the timestamp property definition to indicate that there can be duplicate timestamp entries. 

> **9.7 Timestamp**

> To ensure statement ordering requirements are met, all statements MUST include a timestamp property per the xAPI specification. All timestamps MUST be recorded in UTC time.  Timestamps are not required to be unique in statements within a session.  The time recorded should indicate when the condition actually occurred.




**All Previous CMI-5 Meeting Minutes**

https://github.com/AICC/CMI-5_Spec_Current/wiki

**CMI-5 on GitHub:**

https://github.com/AICC