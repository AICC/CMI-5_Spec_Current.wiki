cmi5 Working Group Meeting Minutes – April 28th, 2023

**<u>Attendee List</u>**

* Bill McDonald (Working Group Leader)
* Andy Johnson(ADL)
* Florian Tolk (ADL)
* Megan Bohland (ADL)
* George Vilches ()
* Brian Miller (Rustici Software)
* Martin Koob (VideoLinkwell)
* Franklin Ludgood ()
* Lisa Toquothy ()
* Tyler Mulligan ()


**<u>Notes</u>**

**Document Style Conventions**

The group continued to apply section 1.2 style conventions to the rest of the cmi5 spec.

The following pull requests reviewed, approved, and merged :
* [Apply section1.2 to section 9.5.1 and clarify meaning in cmi5_spec.md #787](https://github.com/AICC/CMI-5_Spec_Current/pull/787)
* [Apply section1.2 to section 9.6.3.3 to 10.1 in cmi5_spec.md #784](https://github.com/AICC/CMI-5_Spec_Current/pull/784)
* [Apply Section 1.2 Style to Section 9.2 to 9.5.5.2 in cmi5_spec.md #781](https://github.com/AICC/CMI-5_Spec_Current/pull/781)
* [Apply Section 1.2 Style to Section 9.1 to Section 9.3.4 in cmi5_spec.md #780](https://github.com/AICC/CMI-5_Spec_Current/pull/780)

The following items will need follow-up pull requests issued to correct omissions:

* Apply section1.2 to section 9.6.3.3 to 10.1 in cmi5_spec.md #784 - "LMS.LaunchData" still needs code tags.

* Apply Section 1.2 Style to Section 9.1 to Section 9.3.4 in cmi5_spec.md #780 - fix the code tagged verbs for 
        * _More than one of the set of {passed,failed} verbs MUST NOT be used (in cmi5 defined statements)_



**Fetch URL Authentication Issue**

The group discussed the following issue:
  * [Issue #785 - Clarification request on ensuring remote launches are supported by vendors.](https://github.com/AICC/CMI-5_Spec_Current/issues/785)

In this issue an AU developer could not connect to fetchURL provided by the LMS because the AU was on a different domain. Ideally, the everything needed (like authentication tokens) to call the fetch url should be in the URL itself without relying on external environment factors (like same origin/cookies). Example:

* fetch=http://lms.example.com/tokenGen.htm?token=2390289x0

The group will continue to discuss this issue.


-----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/