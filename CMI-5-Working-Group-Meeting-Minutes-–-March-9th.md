cmi5 Working Group Meeting Minutes – March 9th

**<u>Attendees</u>**
* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Ben Clark (Rustici Software)
* Henry Ryng (InXSOL)
* Charles Touron (USARMY CAC)
* Clayton Miller (NextPort)
* Ray Lowery (Pratt & Whitney)
* Dennis Hall (Learning Templates)

**<u>Notes</u>**

**cmi5 conformance testing**
The group continued to map cmi5 testing requirements reference numbers to the draft testing scenarios.  The following scenarios were mapped.

1. Individual AU Test (Simple) Simple Launch (Initial and re-entrant) (completed)
    * cmi5_8.1_1 Learning Management System (LMS): The AU MUST be launched by the LMS using either a new browser window or redirecting the existing browser window to a new location.
    * cmi5_8.1_3 Learning Management System (LMS): The AU MUST be launched by the LMS with a launch URL containing query string parameters (endpoint, fetch, actor, registration, and activityId).
    * cmi5_8.1_4 endpoint - Learning Management System (LMS): The AU MUST be launched by the LMS with a launch URL containing a "endpoint" name/value pair in the query string containing the endpoint to the LRS.
    * cmi5_8.1_6 fetch - Learning Management System (LMS): the LMS MUST place the fetchname/value pair in the query string.
    * cmi5_8.1_8 actor - Learning Management System (LMS): The LMS MUST populate the actor with a valid value.
    * cmi5_8.1_10 registration - Learning Management System (LMS): The LMS MUST place a UUID value for registration id in the query string.
    * cmi5_8.1_12 activityId- Learning Management System (LMS): The LMS MUST generate an activityId for the AU and place its value in the query string.
    * cmi5_8.1_13 activityId- Learning Management System (LMS): The activityId generated MUST NOT match the AU's id (publisher id) from the course structure
    * cmi5_9.6.3.1_1 Learning Management System (LMS): The LMS MUST generate a unique string identifier ("session id") for each AU launch session.
    * cmi5_9.6.3.1_2 Learning Management System (LMS): The LMS MUST record the session ID in context template of LMS.launchdata in the State API (per Section 10) prior to launching an AU.
    * cmi5_9.6.3.7_1 Learning Management System (LMS): LMS MUST add launchParameters as an extension of context in a Launched statement when launchParameters is provided in LMS.launchdata. 
    * cmi5_9.6.3.6_1 Learning Management System (LMS): LMS MUST add moveOn as an extension of context in a Launched statement when moveOn is provided in LMS.launchdata.
    * cmi5_10_5 Learning Management System (LMS): LMS MUST include a value for launchParameters in LMS.LaunchData State document.

2.	Individual AU Test (One Entrance - Passed) - Simple Launch (one launch pass)
    * (Same Scenario #1)
3.	Individual AU Test (Abandoned – AU crash After Launch)  Simple Launch (Abandoned – Single AU crash After Launch)
    * (See scenario #1 plus the following)

    * **cmi5_9.4._5** Learning Management System (LMS): For abandoned (cmi5 defined) statements issued by the LMS, the Object's "id" property must match the ActivityId provided by the LMS for the AU abandoned.
    * **cmi5_9.5.4.2_1** Learning Management System (LMS): The duration property MUST be included in "Abandoned" statements.
    * **cmi5_9.3_9** Learning Management System (LMS): LMS MUST NOT issue more than one abandoned (cmi5 defined) statement for a session id.
    * **cmi5_9.3.6_1** Learning Management System (LMS): The LMS MUST record an "abandoned" (cmi5 defined) statement on behalf of an given AU if the previous session (with the same learner/course registration) of that AU did not include a "terminated" statement(cmi5 defined).
    * **cmi5_9.3_9** Learning Management System (LMS): LMS MUST NOT issue more than one abandoned (cmi5 defined) statement for a session id.


**<u>Discussion for next meeting</u>** 

The group will revisit the existing test scenarios and add the applicable cmi5 testing requirements reference numbers to each test scenario.  (e.g."cmi5_8.1_1", "cmi5_8.1_3", etc.) 

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/