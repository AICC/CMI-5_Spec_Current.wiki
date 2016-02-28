cmi5 Working Group Meeting Minutes – February 26th, 2016

**<u>Attendees</u>**

* Bill McDonald - cmi5 Working Group Leader
* Andy Johnson - ADL
* Art Werkenthin - RISC
* Mike Kennedy - Workday
* Christopher Thompson - Medcom Inc
* Patrick Selby - LexisNexus
* Dennis Hall - Learning-Templates.com
* Ray Lowery - Pratt & Whitney
* David Pesce - Exputo
* Henry Ryng - inXsol


**<u>Notes<u/>**

**Release Focus**

There was a general concern raised that there are too many functional changes being proposed for the "Quartz" cmi5 release (which supposed to be first formal release of cmi5).  The group agreed to focus the next set of edits on existing issues, errata, and clarifying language in order to facilitate a more rapid release of Quartz. 

**Issue #378 - Explicitly allow the LMS to override the "masteryScore" as defined in the course structure**

The group agreed to continue to table this issue as is it has significant scope implications.  

**Issue #388 - masteryScore is missing from example json in 9.6**

The group agreed to change section "9.6 Content" as follows to add masterScore and launchMode the JSON example:

```javascript
   "context": {
     "registration": "<registration value provided by LMS>",
     "contextActivities": {
        "category": {[
          {"id": "https://w3id.org/xapi/cmi5/context/categories/moveon"},
          {"id": "https://w3id.org/xapi/cmi5/context/categories/cmi5"}
        ]}
     },
     "extensions" {
       "https://w3id.org/xapi/cmi5/context/extensions/sessionid": "<the value of session ID provided by the LMS>",
       "https://w3id.org/xapi/cmi5/context/extensions/masteryScore": 0.50,
       "https://w3id.org/xapi/cmi5/context/extensions/launchMode" : "Normal"
      }
   }
```

**Issue #392 - "Waived" uses session language what does that look like?** 

The group agreed to Section 9.3.7 Waived as follows:

> **LMS Obligations**	
> The LMS MUST use this verb in a statement recorded in the LRS when it determines that the AU may be waived. A statement containing a "Waived" verb MUST include a "reason" in the extension property of the Statement Result. (See Section 9.5.5.2) The LMS MUST generate a unique session id for the statement containing a "Waived" verb and MUST NOT issue any other statements (except for statements with the “Satisfied” verb) using that session id.  The LMS MUST NOT issue multiple statements with "Waived" for the same AU within a course registration.


**All Previous CMI-5 Meeting Minutes**

https://github.com/AICC/CMI-5_Spec_Current/wiki

**CMI-5 on GitHub:**

https://github.com/AICC