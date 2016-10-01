cmi5 Working Group Meeting Minutes – September 30th, 2016

**<u>Attendees</u>**

* Bill McDonald - cmi5 working group leader
* Benard Bouyt - Airbus
* Andy Johnson - ADL
* Art Werkenthin - RISC
* Ben Clark - Rustici Software
* Brian Miller - Rustici Software 
* Henry Ryng - inXsol
* Christopher Thompson - Medcom Inc
* David Pesce - Exputo
* Dennis Hall - Learning Templates
* Ray Lowery - Pratt & Whitney
* Charles Touron - ATSC
* Billy White - Thrivist

 
**<u>Notes</u>**

This week the group continued to discuss cmi5 conformance testing.

1.       The content MUST use the returnUrl when it is provided in the state (and we always provide it).  (Section 10 of the spec) Here is an example of the State value for LMS.LaunchData from my session this morning:
```javascript
{
        "contextTemplate": {
                        "contextActivities": {
                                        "grouping": [{
                                                        "objectType": "Activity",
                                                        "id": "vendorX://presentations/ED5D5005-8081-4279-8634-44D806BD3B35/presentation"
                                        }]
                        },
                        "extensions": {
                                        "https://w3id.org/xapi/cmi5/context/extensions/sessionid": "97"
                        },
                        "launchMode": "Normal",
                        "masteryScore": 0.8,
                        "moveOn": "CompletedAndPassed",
                        "launchMethod": "AnyWindow",
                        "returnURL": "https%3a%2f%2fwww2.virtualtrainingassistant.com%2fdemo%2fLearnerConnection%2fMenu8.aspx%3f%26Page%3dcmi5Return%26k%3dWlNjcEN3NUJTMFU9"
                        }
}
'''
2. The publisher’s value for activity ID is required in the context grouping, not the activity ID supplied by the LMS.  This is the one place where the publisher’s value is used.  You can see the correct publisher’s ID in the State document above.  

3. In cmi5, the LMS has the ability to override the mastery score.  I modified the AU lesson in the LMS to set the passing score to 60.  Here is the new State value of LMS.LaunchData

```javascript
{
                "contextTemplate": {
                                "contextActivities": {
                                                "grouping": [{
                                                                "objectType": "Activity",
                                                                "id": "vendorX://presentations/ED5D5005-8081-4279-8634-44D806BD3B35/presentation"
                                                }]
                                },
                                "extensions": {
                                                "https://w3id.org/xapi/cmi5/context/extensions/sessionid": "98"
                                },
                                "launchMode": "Normal",
                                "masteryScore": 0.6,
                                "moveOn": "CompletedAndPassed",
                                "launchMethod": "AnyWindow",
                                "returnURL": "https%3a%2f%2fwww2.virtualtrainingassistant.com%2fdemo%2fLearnerConnection%2fMenu8.aspx%3f%26Page%3dcmi5Return%26k%3dNkV3VjBra1BWSVk9"
                }
}
  
```
     
The AU failed to respect the masteryScore as required in section 10 of the spec.  

The passing score of 80 appears to be hard-coded in the AU.

**All Previous CMI-5 Meeting Minutes**

https://github.com/AICC/CMI-5_Spec_Current/wiki

**CMI-5 on GitHub:**

https://github.com/AICC/CMI-5_Spec_Current