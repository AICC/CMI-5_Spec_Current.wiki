cmi5 Working Group Meeting Minutes – April 7th, 2017

**<u>Attendees</u>**

* Bill McDonald - cmi5 working group leader
* Andy Johnson - ADL
* Ben Clark - Rustici Software
* Art Werkenthin - RISC, Inc.
* Dennis Hall - Learning Templates
* David Pesce - Exputo
* Clayton Miller - NexPort Engineering
* Giovanni Sorrentino – E-CO e-Learning Studio
* Charles Touron – USARMY CAC



**<u>Notes</u>**

**cmi5 adoption/promotion**

The group discussed maintenance of the cmi5 adopters page (http://aicc.github.io/CMI-5_Spec_Current/adoption/) and agreed not to place vendor press release links on it.
The discussion was prompted by the discovery of a press release this week from an LMS vendor announcing cmi5 support.
The group will instead reach out to vendors making such announcements and ask if they would like to be added.


**New Best Practices**

The group agreed to add the following best practices:

> **Best Practice #9**  - If an AU sends a statement that doesn’t conform to cmi5, the LMS should reject it (see section 6.3 of cmi5 specification) and return an HTTP error 403.

> **Best Practice #10** - LMS Administrators should use caution when changing the moveOn property: the AU may not have the capability of sending statements required by any moveOn value that was not in the original course structure. It is recommended that all changes to course structures after import be tested prior to learner assignment.

**SCORM vs cmi5 Comparison Document**

The group developed detailed sections for the following items in the detailed comparisons table:

* Content Package
* Objectives
* Remediation
* Prerequisites

See [new draft sections here](https://github.com/AICC/CMI-5_Spec_Current/wiki/cmi5-vs-SCORM-Comparison-Document)

And changed the description language for _Prerequisites_ as follows:

> With SCORM, prerequisites can be implemented by "simple sequencing" logic rules. cmi5 has the notion of "MoveOn" criteria for the completion of individual AU’s.



**<u>Discussion for next week</u>** 
* Expanded Definitions of SCORM vs cmi5

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/
