cmi5 Working Group Meeting Minutes – January 22nd, 2016  (DRAFT)


**<u>Attendees</u>**

* Bill McDonald - cmi5 Working Group Leader
* Bernard Bouyt - Airbus
* Andy Johnson – ADL
* Jason Haag - ADL
* Ben Clark – Rustici Software
* Ray Lowery - Pratt & Whitney
* David Pesce - Exputo
* Art Werkenthin – RISC inc
* Dennis Hall - Learning-Templates.com 
* Anthony Altieri - American Red Cross





**<u>Notes<u/>**

**Closed Issue #323 - cmi5 Learner Preferences Empty/Unknown/Unset Value** 

Section "4.3 Optional JSON Values" already addresses the issue.


**Issue #358 - Should the precision of the `masteryScore` be explicit?**

Change the following sections to add more specific level of precision:

9.6.3.2 masteryScore
 
> Value space:	Decimal value between 0 and 1.  With 3 decimal places of precision.

13.1.4 AU Metadata

> Value space: Decimal number.  With 3 decimal places of precision.


**Issue #360 -Specify AU must be unique in course structure**

Change the description of AU Id to specify that all AU Id's must be unique in a course structure

13.1.4 AU Metadata

> **id**

> **Required:** Yes

> **Data type:** IRI

> **Description:** A globally unique IRI that the AU uses to identify itself to the LMS in xAPI requests to the LRS.  The id MUST be unique within a course structure.


**All Previous CMI-5 Meeting Minutes**

https://github.com/AICC/CMI-5_Spec_Current/wiki

**CMI-5 on GitHub:**

https://github.com/AICC