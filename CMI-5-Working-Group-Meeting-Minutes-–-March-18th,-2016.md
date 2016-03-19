cmi5 Working Group Meeting Minutes – March 18th, 2016

**<u>Attendees</u>**
* Bill McDonald - cmi5 working group leader
* Andy Johnson - ADL
* Art Werkenthin - RISC
* Ben Clark - Rustici Software
* Ray Lowery - Pratt & Whitney
* Bernard Bouyt - Airbus
* David Pesce - Exputo
* Christopher Thompson - Medcom Inc
* Mike Kennedy - Workday
* Henry Ryng - InXsol 


**<u>Notes<u/>**

**Issue #378 - Explicitly allow the LMS to override the "masteryScore" as defined in the course structure**

This issued is really about how Activity ID's are to be managed with cmi5.  (The question about changing the AU metadata in the course structure raise the issue about the definition of Activity ID's).  The group has struggled with this issue for several weeks and has agreed to the following approach:

1. Activity ID for launch line (comes from the LMS – LMS generates it)
   * LMS MUST NOT use the “Publisher ID” (the AU ID the from the course structure).
1. LMS writes "Publisher ID" to the state
1. AU Reads "Publisher ID" from the state
1. AU writes the "Publisher" ID Context in its statements

The rationale being that the LMS will manage the Activity ID generation, but the ID from the course structure will also be added to statements as a "reference".

As a result of this decision, the cmi5 specification will change as follows:








**All Previous CMI-5 Meeting Minutes**

https://github.com/AICC/CMI-5_Spec_Current/wiki

**CMI-5 on GitHub:**

https://github.com/AICC