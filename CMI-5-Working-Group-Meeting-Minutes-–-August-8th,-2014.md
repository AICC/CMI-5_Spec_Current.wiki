CMI 5 Working Group Meeting Minutes – August 8th, 2014


**Attendees**

* William A. McDonald – Boeing Flight Services
* Ray Lowery – Pratt & Whitney
* Art Werkenthin – RISC Technology
* Ben Clark – Rustici Software
* Andy Johnson – ADL
* Tyler Mulligan - ADL
* Chris Handorf – Pearson 


(Please let know if anyone was missed)
**Notes**

<u>Course Structure Changes</u>

2.0 References
Reference 1.0.1 of XAPI  

7.1.1 Course Level Meta-data
CourseIdentifier - define as IRI (consistent with XAPI)

7.1.4 AU Meta Data

ActivityID - define as IRI (consistent with XAPI)

entitlementKey: alternate

Description: Entitlement data or key from some other source as agreed upon between the LMS and the AU. The EntitlementKey values may be used by the AU to determine if the launching LMS system is entitled to use the AU. This is an alternative method from "entitlementKey: courseStructure" that is dynamically obtained (for example: key obtained just prior to launch of an AU).
Change LaunchParameters to LaunchData

7.1.3 Objectives Meta Data

ObjectiveID - define as IRI (consistent with XAPI)

Runtime Data Model

10.0 XAPI State Data Model
Change "ContentSpecific" to "LaunchData"

Add LaunchData to Example

```javascript
{
   "Context_Template": {
         "extensions": {
            "http://www.aicc.org/cmi-5/extensions/session": <LMS generated Session ID>
         }
   },
   "launchMethod": <"NewWindow" or "ExistingWindow">,
   "returnURL": <URL value>,
   "launchData": "<launchData value from Course Structure>",
   "entitlementKey": {
       "courseStructure": "<Entitlement data or key from Course Structure>",
       "alternate": "<alternateEntitlementKey>"
   }
}
```

**<u>Next Meeting</u>**

Next week (August 15) there will be no CMI-5 meeting – We will resume meeting on August 22nd at our regular time (7:30am US Pacific Time)


All Previous CMI-5 Meeting Minutes (Prior to June 6th): http://aicccmi5.wikispaces.com/AICC+CMI5+Specification
All Previous CMI-5 Meeting Minutes (After June 6th):  https://github.com/AICC/CMI-5_Spec_Current/wiki
CMI-5 on GitHub:  https://github.com/AICC
