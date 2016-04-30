cmi5 Working Group Meeting Minutes – April 29th, 2016

**<u>Attendees</u>**
* Bill McDonald - cmi5 working group leader
* Bernard Bouyt - Airbus
* David Delgado - Incaem
* Andy Johnson - ADL
* Jason Haag - ADL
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

**Issue #446 - <url> elements in complex example include newlines in value #446<url> elements in complex example include newlines in value**

The group agreed to require the LMS to remove leading/trailing whitespace for data in the course structure (on import).

> **13.1 Course Structure Data Model**
>
> All leading/trailing whitespace MUST be removed by the LMS on import of the course structure for all of the data elements defined in this section

**Issue #444 - LaunchMethod not included in AU metadata in samples, includes default in course structure**

The group agreed to change the following section:

> **13.1.4 AU Metadata**
>
> **LaunchMethod**
>
> Required: No
>
> Data type: string 
>
> Default Value:"AnyWindow"

**Issue  #443 - Satisfied session id in case of NotApplicable moveOn**

The group agreed to make the following changes, but still had some unresolved issues.  The concern over whether this is clear enough to indicate that the LMS is using a session id from an AU launch that triggered satisfied statements.

Ben Clark agreed to follow-up additional comments on this issue. 


> **9.6.1 registration**
>
> The value for the registration property used in the context object MUST be the value provided by the LMS. The LMS MUST generate this value and pass it to the AU via the launch URL. At the time of registration, the LMS MUST evaluate MoveOn criteria in the course structure. For example, Blocks with MoveOn criteria of "Not Applicable" in the course structure would be evaluated and could generate Satisfied statements at this time.
>
> For all Satisfied statements triggered outside of an AU launch session, the LMS MUST generate a unique session id and use it for all of those statements.

**Issue #408 - Define Activity Type for Blocks and Course Structure**

This issue will be resolved pending the creation of the following activity type ids (by Jason Haag - ADL):

* https://w3id.org/xapi/cmi5/activitytype/block
* https://w3id.org/xapi/cmi5/activitytype/course


**All Previous CMI-5 Meeting Minutes**

https://github.com/AICC/CMI-5_Spec_Current/wiki

**CMI-5 on GitHub:**