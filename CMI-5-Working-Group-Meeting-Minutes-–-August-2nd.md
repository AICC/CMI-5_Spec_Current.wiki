cmi5 Working Group Meeting Minutes – August 2nd

**<u>Attendees</u>**
* Bill McDonald (Working Group Leader)
* Florian Tolk (ADL)
* Mark Grant (Independent)
* Christopher Thompson (Medcom, Inc.)
* Henry Ryng (InXSol)
* Dennis Hall (Learning Templates)
* - Full Attendee list pending...

**<u>Notes</u>**

**cmi5 vs TinCan "Package" comparison document**

The group discussed the differences between the "tincan.xml" and "cmi5.xml" manifest files. (which is not currently in the comparison table).   With exception of the XSD, documentation regarding specific usage of tincan.xml elements is not very detailed.  See Rustici Document _[Incorporating a TinCan LRS into an LMS](http://scorm.com/wp-content/assets/tincandocs/Incorporating-a-Tin-Can-LRS-into-an-LMS.pdf?_ga=2.243301701.1371999490.1564960126-327530084.1563913446)_


Based on the discussion, it appears that the major differences between the two are as follows:

* tincan.xml defines only one launchable learning learning activity (i.e. an AU) - cmi5.xml allows for multiple AU's
* tincan.xml can contain references to content resources (i.e. files that are part of the learning content) - cmi5.xml only contains the entry point for each AU
* tincan.xml can contain a "flat list" of learning activity definitions (only one being launchable) - cmi5.xml has a hierarchical ("block" or folder) structure with multiple, launch able, learning activities (i.e. AU's).

The group agreed that more research on the tincan.xml file documentation and current practices for its usage was needed to more precisely define the differences.


**cmi5 Specification Errata**

In _Section 9.5.2 Duration_ , "cmi5" is misspelled as "cmi". 

> **9.5.4 Duration**

> The "duration" property is an ISO 8601 formatted time value required in certain statements as defined in this section. Other cmi defined statements MAY include the duration property.


**cmi5 introductory statements**

The group continued it discussion on "elevator pitches" for cmi5.


***



----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/