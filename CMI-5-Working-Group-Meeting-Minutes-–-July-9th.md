cmi5 Working Group Meeting Minutes  – July 9th

**<u>Attendees</u>**
* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Florian Tolk (ADL)
* Art Werkenthin (RISC, Inc)
* Brian Miller (Rustici Software)
* George Vilches (Rustici Software)
* Henry Ryng (INXSOL)
* Christopher Thompson (Medcom, Inc.)
* Megan Bowe (Making Better)
* Yifei Dong(KeyBridge Technologies)
* Simon Hsu (KeyBridge Technologies)
* Thomas Turrell-Croft (berrycloud)
* Russ Engoran ()




**<u>Notes</u>**

**cmi5 spec issues**

**Simultaneous Sessions** - The group agreed to the following clarifications to section 9.3.6 to address confusion over simultaneous AU sessions for given registration.  (pull request pending)

> **9.3.6 Abandoned**

> **LMS Obligations**
>
> If an LMS launches an AU with the same registration as an active session, the previous session with that registration MUST be abandoned.

> The LMS MUST record an "Abandoned" statement on behalf of the AU indicating an abnormal session termination. The LMS MUST NOT allow any statements to be recorded for a session after recording an "Abandoned" statement.   


**Issue #733 14.1 - media included in the zip** - The group agreed to the following clarifications to section 14.1 to address issue #733 (pull request pending)

> **14.1 Course Packages in ZIP Format**

> The two ZIP file formats MUST follow the specification defined at https://www.pkware.com/support/zip-app-note. When the ZIP file is used to package a course, it MUST contain the course structure XML file at its root directory and it MAY contain media associated with the course AUs.

> * Any entry point for an AU included in a ZIP course package SHOULD be referenced by a relative URL in the Course Structure XML.
> * Any entry point for an AU not included in a ZIP course package MUST be referenced by a fully qualified URL in the Course Structure XML.
> * A ZIP course package MAY contain a mix of fully qualified and relative URLs, provided the rules above are followed.




-----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/


-----


