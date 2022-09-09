cmi5 Working Group Meeting Minutes – Sept 9th, 2022

**<u>Attendee List</u>**

* list pending..


**<u>Notes</u>**

The group continued its discussion on group actor support for cmi5 and reviewed sections of the cmi5 specification that would be impacted.

The following changes to the cmi5 specification would be needed to support group actors:
* 3.0 Definitions -
* 9.2 Actor -
* 8.1.3 actor -
* 10.0 xAPI State Data Model - 
* 11.0 xAPI Agent Profile Data Model - 
* Actor Examples - 

Currently, most (if not all) LRS’s will the allow calls to the document API’s to use a group actor with an IFI and will ignore the member list if present.   (Event though the xAPI spec may have some ambiguity about group actors with document APIs, these changes could be implemented and reasonably expected to work)

**cmi5 Specification clarification**

Section _10.0 xAPI State Data Model_ should change "State API PUT Properties:” should be “State API parameters:”.  As the method (PUT or POST) is not called out as a requirement and is not relevant. 


-----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/