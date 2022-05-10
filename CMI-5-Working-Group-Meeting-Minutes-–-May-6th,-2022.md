cmi5 Working Group Meeting Minutes – May 6th, 2022


**<u>Attendee List</u>**

* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Florian Tolk (ADL)
* Art Werkenthin (RISC,inc)
* Brian Miller (Rustici Software)
* Henry Ryng (InXSOL)
* Geir Fuhre Pettersen (Conexus)
* James Taite (DLA Training)
* Christopher Thompson (Medcom, Inc.)
* Matt Westover (EZ Consulting)

**<u>Notes</u>**

**CATAPULT Issues**

The group discussed the following CATAPULT Issue:
* [Invalid requirement LMS manual test procedure #34](https://github.com/adlnet/CATAPULT/issues/34)

This issue was discussed at length at the cmi5 working group meeting today (5/06/2022).  To resolve this issue, the group agreed on the following actions:

1. **Provide a Publisher ID in Section 3.0 Definitions**

    > **3.0 Definitions**
    >
    > **Publisher ID** – A unique identifier for each AU and Block, and the course instance in the Course Structure that is the identifier provided by the publisher to identify the course elements.  The purpose of this ID is to identify the course elements not the publisher itself.


1. **Normalize the course ID descriptions in Section 13.1**
   > 13.1.1 Course Level Metadata  - id -  Description: A globally unique IRI to identify the course.
   
   > 13.1.2 Block Metadata - id - Description: A globally unique IRI to identify the Block. This id MUST be unique within the course structure.
   
   > 13.1.3 Objective Metadata - id- Description:  A globally unique IRI to identify the learning objective. This id MUST be unique within the course structure.
   
   > 13.1.4 AU Metadata - id - Description: A globally unique IRI to identify the AU. This id MUST be unique within the course structure.

1. **Clarify 9.6.2.3 Publisher ID Grouping Activity**

    > **9.6.2.3 Publisher ID Grouping Activity**
    > Used to identify statements about the course, block, or AU using the publisher id from the course structure.
    >
    >
    > The LMS MUST include an Activity object with an "id" property whose value is the unaltered value of the AU's "id" attribute from the course structure (See Section 13.1.4 AU Metadata – id) in the "grouping" context activities list in the "contextTemplate" as described in the State API (See Section 10) prior to launching an AU. 
    >
    >
    > The LMS MUST include the publisher id Activity in the "grouping" context activities list for all "cmi5 defined" and "cmi5 allowed" statements it makes directly in the LRS.




Pull request for the above is submitted ([Per May 6th, 2022 meeting - Publisher ID #766](https://github.com/AICC/CMI-5_Spec_Current/pull/766) ) and will be reviewed at the next meeting.

This Catapult issue will also be discussed at the next meeting:

* [Invalid requirement citation in error for 005-1-invalid-au?](https://github.com/adlnet/CATAPULT/issues/37)


-----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/