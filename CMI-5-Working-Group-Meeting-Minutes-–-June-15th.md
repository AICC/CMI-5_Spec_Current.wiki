cmi5 Working Group Meeting Minutes – June 15th

**<u>Attendees</u>**
* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Art Werkenthin (RISC, Inc)
* Ray Lowery (Pratt & Whitney)
* Clayton Miller (NextPort)
* Christopher Thompson (Medcom, Inc.)
* Henry Ryng (inXsol)
* Mark Grant (Independent)


**<u>Notes</u>**

**cmi5 spec errata**

The group agreed on the following spec errata changes:

* Pull Request - [Extra quotes removed #577](https://github.com/AICC/CMI-5_Spec_Current/pull/577) - From entitlement data example

**cmi5 JSON Samples**

The group determined that each sample scenario must have a **cmi5LearnerPreferences** Agent Profile document with varying (valid) values.

LMS Launch Data described will be renamed to "LMS.LaunchData" to be consistent with the name of State document. 

**<u>cmi5 JSON Samples - working drafts</u>**

**// Completed Move On - Completed**

 `},`
  `"launchMode": "Normal",`
  `"returnURL": "http://10.211.55.3/ScormEngineInterface/defaultui/cmi5-deliver.aspx?configuration=&registration=ApiRegistrationId%7css2!InstanceId%7c0",`
  `"launchMethod": "AnyWindow",`
  `"launchParameters": "Start=1,QuizMode=1,FastForward=On",`
  `"moveOn": "Completed",`
  `"entitlementKey":{courseStructure: "xyz-123-9999", alternate: "abc-456-1111"}`
`}`

**// Completed or Passed Move On - Passed**

  `},`
  `"launchMode": "Normal",`
  `"returnURL": "http://10.211.55.3/ScormEngineInterface/defaultui/cmi5-deliver.aspx?configuration=&registration=ApiRegistrationId%7css1-1!InstanceId%7c0",`
  `"launchMethod": "AnyWindow",`
  `"launchParameters": "{\"Start\":1,\"QuizMode\":1,\"FastForward\":\"On\"}",`
  `"moveOn": "CompletedOrPassed",`
  `"entitlementKey":{courseStructure: "xyz-456-9999"}`
`}`


**// Completed and Passed Move On**

  `},`
  `"launchMode": "Normal",`
  `"returnURL": "http://10.211.55.3/ScormEngineInterface/defaultui/cmi5-deliver.aspx?configuration=&registration=ApiRegistrationId%7css1!InstanceId%7c0",`
  `"launchMethod": "AnyWindow",`
  `"launchParameters": "Start=1&QuizMode=1&FastForward=On",`
  `"moveOn": "CompletedAndPassed"`
`}`


**cmi5LearnerPreferences - Agent Profile**

`{`
  `"languagePreference": "en-US,fr-FR,fr-BE",`
  `"audioPreference": "on"`
`}`

`{`
  `"languagePreference": "de",`
  `"audioPreference": "off"`
`}`

`{`
  `"languagePreference": "en-US",`
  `"audioPreference": "on"`
`}`

`{`
  `"languagePreference": "zh-CN,zh-TW",`
  `"audioPreference": "on"`
`}`



**<u>Discussion for next meeting</u>**
 
Continue Updates on cmi5 JSON examples

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/