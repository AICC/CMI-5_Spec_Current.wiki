cmi5 Working Group Meeting Minutes – May 22nd

**<u>Attendees</u>**

* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Florian Tolk (ADL)
* Marcus Birtwhislte (ADL)
* Dennis Hall (Learning Templates)
* Mark Grant (Independent) 
* Henry Ryng (INXSOL)
* Jason Haag (Veracity)
* Matty Kahler (Articulate)
* Geir Fuhre Pettersen (Conexus)
* Art Werkenthin (Risc, inc)


**<u>Notes</u>**

**cmi5 Test Suite - Review cmi5 testing working documents**

The ADL is using a new process thru TREX (Training and Readiness Accelerator) to get proposals for cmi5 Test Suite development from the vendor community. (see the following link):

* https://nstxl.org/opportunity/advanced-distributed-learning-adl-initiative-cmi5-player-and-test-suite-pts-prototype-project/

Submissions are due June 12, 2020.

The in preparation for this effort the group reviewed past working documents and curated the following list for those who might be submitting proposals:

* _cmi5 Testing Procedures - Working Draft June 2018_ 
    * https://github.com/AICC/CMI-5_Spec_Current/blob/quartz/cmi5_test_procedures.md
* _cmi5 Testing Requirements Document - Working Draft_ 
    * https://github.com/AICC/CMI-5_Spec_Current/blob/quartz/cmi5_test_requirments.md


**cmi5 Narrative LMS flow**

The group began adding talking points for the the LMS Process flow chart (one section per box) as follows:

> <u>**Import Course Structure**</u>

> * There are 3 import scenarios:
>     * ZIP file with media & manifest
>     * ZIP file with manifest only (referencing media)
>     * manifest only (referencing media)
> * Copy media (if present in Zip file) and read manifest (cmi5.xml) file
> * Get content metadata (URLs, Titles, launch parameters)
> * Get content hierarchy (content grouped in blocks)
> * Get course/block completion rules (called “moveOn” criteria)

> See Sections (_____)

> <u>**Assign Enrollment**</u>

> * Create a unique registration id for each learner enrollment in the course.
> See Sections (_____)

> <u>**Check (initial) moveOn Rules**</u>

> Upon enrollment the LMS needs to determine if any content (AU’s) has a default value for moveOn or is set to “NotApplicable”.  This will result in:
>    
> * Individual AU’s being set to “Satisfied” (moveOn rule met)
> * Entire course being set to “Satisfied” (moveOn rule met) if all AU’s Satisfied

> It should also be noted that course developers may unintentionally create courses with all default settings that are automatically (completely) satisfied on enrollment. 
> See Sections (_____)

> <u>**Determine Launch Mode**</u>

> Your LMS may have business rules for the following learner scenarios:

> * Launch content initially
> * Re-entering unfinished content
> * Reviewing Content that has previously been completed 
> * Previewing Content (without being evaluation)

> Prior to launching content, you will need to create a “state document” specific to the launch.  Based on each scenario you will need to set the launchMode (in the state document) to the correct value (Normal, Review, or Browse).  
> See Sections (_____)




----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/