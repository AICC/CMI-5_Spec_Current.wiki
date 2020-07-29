cmi5 Working Group Meeting Minutes – July 24th

**<u>Attendees</u>**

* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Marcus Birtwhistle (ADL)
* Dennis Hall (LearningTemplates)
* Art Werkenthin (RISC, Inc)
* Henry Ryng (inXSOL)
* Jason Haag (Veracity)
* Christopher Thompson (Medcom, Inc.)

**<u>Notes</u>**

**New moveOnAllowed AU metadata element / Best Practice #17**

The group continued to work on moveOnAllowed and drafted the following for Best Practice #17 :

> **Best Practice #17 – AU should Define supported moveOn Values in the Course structure.**

> The LMS administrator may change the value of moveOn after course structure import. This is the moveOn value that the LMS passes to the AU in the state document.   Since an AU design might not be able to support all possible moveOn values, the ones that can be supported should be documented in the course structure file by adding a moveOnAllowed element to the AU’s element with the following structure (see XSD below):

> > < xs:element name="moveOnAllowed" ><br> 
> > < xs:complexType ><br>
> >     < xs:all minOccurs="1"><br> 
> >     < xs:element name="Completed"          maxOccurs="1" minOccurs="0"/><br> 
> >     < xs:element name="Passed"             maxOccurs="1" minOccurs="0"/><br> 
> >     < xs:element name="CompletedOrPassed"  maxOccurs="1" minOccurs="0"/><br> 
> >     < xs:element name="CompletedAndPassed" maxOccurs="1" minOccurs="0"/><br> 
> >     < xs:element name="NotApplicable"      maxOccurs="1" minOccurs="0"/><br> 
> >     < /xs:all ><br> 
> > < /xs:complexType ><br> 
> > < /xs:element ><br> 


> The element names (above) reflect the moveOn values (as currently defined in the cmi5 specification) supported by the AU.  The XSD for cmi5.xml is extensible and the addition of the “moveOnAllowed” element to the “au” element does not invalidate the course structure.  This will not be a breaking change and can be implemented now without consequence. 
> By documenting the supported moveOn values in this manner the LMS may be able to notify LMS admins if they change moveOn values incorrectly for a given AU.  (Or a human could read the cmi5.xml and understand what moveOn values are valid for a given AU)






----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/