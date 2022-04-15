cmi5 Working Group Meeting Minutes – April 15th, 2022


**<u>Attendee List</u>**
* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Florian Tolk (ADL)
* Henry	Ryng (InxSOL)
* Russ Engoran()
* Martin Koob (VideoLinkWell)
* Basheeruddin Mohammed ()
* Brian Miller (Rustici Software)
* George Vilches ()
* Yifei Dong (Keybridge Technologies)
* Thomas Turrell-Croft (berrycloud)


**<u>Notes</u>**

**Catapult – Issues**

The group discussed  [catapult Issue #34 - Invalid requirement LMS manual test procedure ](https://github.com/adlnet/CATAPULT/issues/34) - more input is needed from the submitter.   

**xAPI (JSON LD) Profile for cmi5**

The group continued it discussion of xAPI Profile Spec changes need to Accommodate cmi5:

#1 - New “Determining Properties” needs to be added to meet deficiencies:

 * context.contextActivities.category.id
 * MoveOn 
 * (context) extensions - e.g. https://w3id.org/xapi/cmi5/context/extensions/sessionid


#2 - support multiple context categories (in the profile spec already ?)

#3 – Modify the rule below:

> Learning Record Providers authoring Statements that conform to matching Profile-described Statement Templates and Patterns SHOULD include the most up-to-date conformant Profile version as a category context activity with id equal to the version's id in those Statements, and Statements containing a Profile version as a category context activity MUST conform to any matching Statement Templates and Patterns that Profile version describes.

* In addition, allow patterns to be included in conformance rules.
* Allow conformance that does not include context.contextActivities.category



Develop a (new) conformance specification for the xAPI Profile users (data conformance to a profile)


-----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/