cmi5 Working Group Meeting Minutes – August 5th, 2022

**<u>Attendee List</u>**

* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Florian Tolk (ADL)
* Christopher Thompson (Medcom, Inc.)
* Brian Miller (Rustici Software)
* George Vilches (Rustici Software)
* Martin Koob (Video Linkwell)
* Jack Bowden (US Army)
* Yifei	Dong (Keybridge Technologies)
* James Taite (DLA)
* Henry Ryng (inXsol)
* Vineet Mahesh (inXsol)
* Vadim Bachmutsky (Amazon)



**<u>Notes</u>**

**Group Actor Support for cmi5**

The group discussed how the cmi5 specification could be changed to support group actors.  Currently cmi5 actors are restricted to "agent" actors (individual learners) only and there is need to track group activities (e.g. "classes") in LMS systems.

cmi5 spec changes that would make group actors possible/useful:
1. Allow actor to be a group (launch and cmi5 defined)
2. Allow actor to be different than the launch actor for cmi5 allowed statements

Implications:
1. Needs to be simultaneous
2. A “course” is either "all group" or all individual (agent) since the registration is tied to the course and the actor.

Possible Scenario - Group of people doing the same activity:
* Actor provided as group (on launch line) – used for all cmi defined statements
* cmi5 allowed statements –  can be sent for each agent/individual's specific actions
* Statements can be grouped together by Registration for easier reporting.
* xAPI 2.0 – will have “contextAgents” and “contextGroups” which will make cmi5 group actor support more useful.

-----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/