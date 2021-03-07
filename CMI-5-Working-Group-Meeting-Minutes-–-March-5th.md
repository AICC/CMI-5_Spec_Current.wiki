cmi5 Working Group Meeting Minutes – March 5th

**<u>Attendees</u>**
* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Art Werkenthin (RISC, inc)
* Brian Miller (Rustici Software)
* Megan Bowe (Making Better)
* Simon Hsu (KeyBridge Technologies)
* Jack Bowden ()
* Carsten König ()


**<u>Notes</u>**

**cmi5 Course Sequencing**

**cmi5 Course Structure Data Types**

The group continued its discussion about "data types" in Section 13.1 not being explicitly defined in terms of the XSD  (referenced in the cmi5 spec at - https://w3id.org/xapi/profiles/cmi5/v1/CourseStructure.xsd).  

The group agreed to the following (clarifying) correction to be added to _Section 13.1 Course Structure Data Model_

> ### 13.1 Course Structure Data Model

> All leading/trailing whitespace MUST be removed by the LMS on import of the course structure for all of the data elements defined in this section.

> The following Data Types are used in the cmi5 course structure data model, see the cmi5.xsd (section 13.2) for specific format:

>    * **decimal** – XSD definition:  "xs:decimal"
>    * **IRI** – XSD definition:  "xs:anyURI"
>    * **string** –  XSD definition: "xs:string"
>    * **langstring** – XSD definition : <xs:element name="langstring" maxOccurs="unbounded" minOccurs="1"/>
>    * **objectiveReference** – XSD definition : <xs:element name="objectives" type="referencesObjectivesType" minOccurs="0"/>


See Pull Request - https://github.com/AICC/CMI-5_Spec_Current/pull/611 

-----
-----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/


-----

***




