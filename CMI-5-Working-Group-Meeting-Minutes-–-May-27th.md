cmi5 Working Group Meeting Minutes – May 27th

**<u>Attendees</u>**

* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Florian Tolk (ADL)
* Marcus Birtwhislte (ADL)
* Dennis Hall (Learning Templates)
* Mark Grant (Independent) 
* Henry Ryng (INXSOL)
* Art Werkenthin (Risc, inc)

Complete attend list being currently being compiled...


**<u>Notes</u>**

**cmi5 Player and Test Suite (PTS) Prototype Project**

The group briefly reviewed the "Tasks and Deliverables Summary" in the project RFS (Request for Solution) :

* https://nstxl.org/wp-content/uploads/2020/04/RFS-ADL-CMI5-11-May-2020-Final-1.pdf


**cmi5 Adoption**

Growth Engineering requested to be added to the cmi5 adoption list (for an authoring tool).

See - http://aicc.github.io/CMI-5_Spec_Current/adoption/


**cmi5 Narrative LMS flow**

The group added talking points for the the LMS Process flow chart (one section per box) as follows:

> <u>**Evaluate AU Output**</u>

> LMS Evaluates Statements from the AU session for conformance to the rules (as they are sent to the LRS)

> * Check for Initialize/Terminate
> * Validate cmi5 defined statement rules
> * Valid cmi5 allowed statement requirements
> * Check for Post terminate statements

> LMS detects AU exit (e.g. return URL / Window Close)

> <u>**AU Satisfied (verify MoveOn criteria)**</u>

> LMS checks if moveOn criteria was met for the AU (As defined in the course structure).

> <u>**Block Satisfied (verify MoveOn criteria)**</u>\

> LMS checks other AUs and Block within the current block to determine if the block is satisfied (per the moveOn criteria defined in the course structure).  
> This includes traversing the hierarchy for nested blocks.


----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/