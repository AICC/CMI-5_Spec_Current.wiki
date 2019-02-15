cmi5 Working Group Meeting Minutes – February 8th

**<u>Attendees</u>**
* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Florian Tolk (ADL)
* Art Werkenthin (RISC, Inc)
* Henry Ryng (InXsol)
* Paul Miller (LSI)
* Clayton Miller (Nextport)
* Thompson Christopher

**<u>Notes</u>**

***

**cmi5 Client JavaScript Library**

The Author sets Launch parameters using the jq() function:

```jq(function () {
// Fetch command line parameters
endPoint = parse("endpoint");
fetchUrl = parse("fetch");
registration = parse("registration");
activityId = parse("activityid");
actor = parse("actor");
});
```

Once cmi5Controller has all the launch parameters, it will then automatically:
   * Get Auth token
   * Get AgentProfile
   * Get LMS.launchdata StateDocument & Set its internal properties

Create a new instance of controller object and set props

SendStatements:

* Author should send all Statements (Initialize – is their call)
* Specific functions for cmi5 allowed is out of scope for client library – Authors can do it themselves (with the getcmi5AllowedStatement() function)

GetStateDocument(LMS.Launch Data)
 * GetMasteryScore (and etc)


----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/