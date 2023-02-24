cmi5 Working Group Meeting Minutes – February 10th, 2023

**<u>Attendee List</u>**

* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Florian Tolk (ADL)
* Megan Bohland (ADL)
* Thomas Turrell-Croft (cloudberry)
* Franklin Ludgood ()
* Christopher Thompson (National Council For Mental Wellbeing)
* Simon Hsu (Keybridge Technologies)
* Cory Norman ()
* Martin Koob (VideoLinkWell)


**<u>Notes</u>**

Add a section:

1.2 How to Read This Document

* See https://github.com/AICC/CMI-5_Spec_Current/wiki/CMI-5-Working-Group-Meeting-Minutes-%E2%80%93-January-27th%2C-2023

Update 3.0 Definitions

> * **Assignable Unit (AU):** The AU is the individual unit of tracking and management in this specification and the lowest granularity in a course structure. The AU collects data on the learner and communicates with the LMS.  The content of the AU varies in type.
> * **Learning Records Store (LRS)**: As defined in the [xAPI specification](https://opensource.ieee.org/xapi/xapi-base-standard-documentation/-/blob/main/9274.1.1%20xAPI%20Base%20Standard%20Overview.md), “A server (i.e. system capable of receiving and processing web requests) that is responsible for receiving, storing, and providing access to Learning Records.”
> * **Learning Management System (LMS)**: A computer system that could include the capabilities to register learners, launch learning presentations, analyze and report learner performance, and track learners' progress. LMS launching, reporting, and tracking roles are the focus of the cmi5 specification. The LMS is integrated with an LRS. In this document, the term “LMS” refers to an integrated entity of LMS and LRS.

Update Section 4.2 as follows:

> **4.2 Learning Management Systems (LMS)**
> The LMS MUST provide access and provide a mechanism which is able to retrieve all xAPI Resource data within the scope of this specification, including attachments and extensions.


* This clarification update is needed to address testing/compliance needs
* All statements need to be accessible (across multiple users) during tests


-----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/