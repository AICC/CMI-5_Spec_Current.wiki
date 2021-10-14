cmi5 Working Group Meeting Minutes – October 8th

**<u>Attendees</u>**

* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Henry Ryng (InXSol)
* George Vilches (Rustici Software)
* Christopher Thompson (Medcom, Inc.)
* Yifei Dong (KeyBridge Technologies)
* Chetan Sachdev ()
* Russ Engoran ()
* Chris Horan (UK MOD)
* Paul Tyson (Oberon Technologies)
* Brian Duck ()
* Erica Cross (ECZ & Company LLC)
* Elizabeth Baron ()




**<u>Notes</u>**

The group continued its discussion for the "terminatedReason" extension (from the AU) for Terminated Statements as possible "Best Practice" and drafted the following for the "message"....

> **X.1.2 terminatedReason – message**

> **ID: **https://w3id.org/xapi/cmi5/result/extensions/terminatedReason 

> **Description:**
> A human readable message explaining why an AU was "terminated" 

> **LMS Usage:**	
> The LMS MAY use this value to report why the AU session was terminated.

> **AU Usage:** If the termintatedReason extension is provided by the AU in a Terminated Statement, the AU MUST provide a human readable message describing the reason why the AU terminated.  The description SHOULD provide additional information about the cause and possible resolutions (e.g. LMS administrator intervention required).  

> **AU Obligation:** Required (if termintatedReason extension is used)

> **LMS Obligation:** None

> **Data type:**	JSON Object

> **Value space:**	
> JSON Object in the following object structure:
> * Key: “reason”
> * Value: Object with the following at least one of the following name/value pairs:
>      * Key: RFC 5646 Language Tags
>      * Value: String

> **Sample value:**
> {"reason":  { "en":"Maximum number of attempts exceeded.", "fr":"Nombre maximum de tentatives dépassé" } }


**<u>CATAPULT</u>**

Members of the CATAPULT development team (Rustici Software) fielded questions about how to use the CTS (Content Test Suite) with DOCKER (Mac and Windows clients).  

Links to CATATPULT will be added the cmi5 project githubio site.  (https://aicc.github.io/CMI-5_Spec_Current/)


-----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/



-----

