cmi5 Working Group Meeting Minutes –July 10th

**<u>Attendees</u>**

* Bill McDonald (Working Group Leader)
* Florian Tolk (ADL)
* Dennis Hall (LearningTemplates)
* Art Werkenthin (RISC, Inc)
* Henry Ryng (inXSOL)
* Jason Haag (Veracity)
* Mike Hernandez (Design Interactive)
* Christopher Thompson (Medcom, Inc.)
....  Complete attendee list being compiled

**<u>Notes</u>**

**New moveOnAllowed AU metadata element / Best Practice #17**

The group reviewed the 2 proposed approaches for implementing _moveOnAllowed_ :
1. **Collection** (A list of moveOn values supported - expressed as xml elements)
2. **Attribute** (A single value that defines which of moveOn values are supported - expressed an xml AU attribute)

After some discussion the group agreed that the collection approach was the most intuitive and less prone to error.

The XSD for this proposal was further reviewed and it was determined that _**xs:sequence**_ should be replaced with _**xs:all**_ as the order of the list is not criticial.  There was also a question of whether _**xs:all**_ would require a _**minOccurs**_ attribute to enforce a rule that at least one element should be present in the _**moveOnAllowed**_ list.

> < xs:element name="moveOnAllowed" ><br> 
> < xs:complexType ><br>
>     < xs:all ><br> 
>     < xs:element name="Completed"          maxOccurs="1" minOccurs="0"/><br> 
>     < xs:element name="Passed"             maxOccurs="1" minOccurs="0"/><br> 
>     < xs:element name="CompletedOrPassed"  maxOccurs="1" minOccurs="0"/><br> 
>     < xs:element name="CompletedAndPassed" maxOccurs="1" minOccurs="0"/><br> 
>     < xs:element name="NotApplicable"      maxOccurs="1" minOccurs="0"/><br> 
>     < /xs:all ><br> 
> < /xs:complexType ><br> 
> < /xs:element ><br> 

**cmi5 Client Library Issue Tracker**

The following issue was raised ( https://github.com/AICC/CMI-5_Spec_Current/issues/606) indicating that the **_cmi5-Client-Library_** project repo did not have an issue tracker.  One has since been added (See https://github.com/adlnet/cmi5-Client-Library/issues/1 ).

**cmi5 Articles**

The gitHub.IO site ( http://aicc.github.io/CMI-5_Spec_Current/ ) lists various articles on cmi5 to help visitors understand what cmi5 and provide a conceptual overview for potential implementors.  

The group review this list and found there are more worth adding.  The following articles were suggested:

* **Make Any HTML File cmi5-Conformant**  - (Learning Solutions Magazine) https://learningsolutionsmag.com/articles/2447/make-any-html-file-cmi5-conformant
* **cmi5 and the Experience API** - (Rustici Software) https://xapi.com/cmi5/



The group will continue to curate this list for the most accurate (and relevant) cmi5 articles.

----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/