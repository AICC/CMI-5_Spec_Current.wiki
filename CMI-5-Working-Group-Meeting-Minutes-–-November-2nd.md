cmi5 Working Group Meeting Minutes October 26th

**<u>Attendees</u>**
* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* (Attendee list pending)

**<u>Notes</u>**

***

**cmi5 AU design Narrative**

The group continued to develop the outline for the cmi5 AU design narrative.  We discussed which topics would be actually demonstrated in code/exercises and which topics would only be mentioned/discussed.

<u>Demonstrated Topics</u>
1. cmi5's benefits
    * Extensible data model
    * Sharing data between AU’s
1. How to connect to an LRS with a cmi5 launch
    * Fetch/authentication
    * LRS Connect String
1. How to create well-formed cmi5 statements
    * Context
1.	Understand the core and optional features
    * Core
         * Session Concept
         * Initialize/Terminate
    * Optional
         * Understand the difference between cmi5 allowed and cmi5 defined
         * Why cmi5 allowed statements are useful
1. Know the best practices
    * Best Practice #2 – LMS should always implement the “returnURL” (HAVE AU Implement)
    * Best Practice #4 – AU Mastery Score
    * Best Practice #6 – Always specify a moveOn criterion in the course structure for each AU
    * Best Practice #8 – In the absence of returnURL, the AU should close browser window to exit.
    * Best Practice #11 – Use “progressed” verb for indicating progress during a session.
    * Best Practice #12 – Provide registration id in all statements.


Discussed Topics

----

**cmi5 Objectives**

The group discussed the best practice for tracking learning objectives using cmi5.  While cmi5 does have learning objectives in the course structure, the specification is silent on how to track completion and/or mastery of learning objectives in the LRS.  

The group agreed that the LMS should communicate objectives to AU using State Document (context template) and that this should be considered a best practice and a potential new feature in the next cmi5 spec release.
----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/