cmi5 Working Group Meeting Minutes – February 1st

**<u>Attendees</u>**
* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Trey Hayden (ADL)
* Florian Tolk (ADL)
* Art Werkenthin (RISC, Inc)
* Dennis Hall (Learning Templates)
* Henry Ryng (InXsol)
* Paul Miller (LSI)
* Patrick Selby (Lexis Nexis)
* Clayton Miller (Nextport)



**<u>Notes</u>**

***

**cmi5 Client JavaScript Library**

The group continued its discussion of the cmi5 Client library.  


<u>Cmi5Controller object</u>
* Uses Fetch URL – gets token
* Sets Object data from LMS.launchData
     * MasteryScore
     * SessionId 
* Sets All Command line values
     * Actor
     * LRS Connect (Endpoint & Fetch URL/Authentication)
     * Registration

The function setStateDocument(r) will be moved to the Cmi5Controller to set Cmi5Controller properties from LMS.LaunchData document.  It will set the following properties:

* Context Activities
* Context Extensions
     * SessionId
* MasteryScore
* ReturnURL
* launchMode
* launchMethod
* moveOn
* EntitlementKey
* launchparameters



----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/