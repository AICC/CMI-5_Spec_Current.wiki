cmi5 Working Group Meeting Minutes – August 20th

**<u>Attendees</u>**

* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Florian Tolk (ADL)
* Art Werkenthin (RISC,inc)
* David Pesce (Exputo)
* Henry Ryng (InXSol)
* Brian Miller (Rustici Software)
* George Vilches (Rustici Software)
* Christopher Thompson (Medcom, Inc.)
* Megan Bowe (Making Better)
* Yifei Dong(KeyBridge Technologies)
* Thomas Turrell-Croft (berrycloud)
* Russ Engoran ()


**<u>Notes</u>**

**"reason" Extension**

The group continued its discussion of updating the "reason" extension for use cases where AU's were not satisfiable.

It was determined that a different extension ("new reason") should be created with a different IRI since repurposeing existing IRI woulbe problematic in xAPI. 

It was generally agreed that the purpose of this “new reason” is for the AU to tell the LMS why it issued a Terminated statement.

The new extension discussed would have an object with "code" + a "message" (human readable in a language map) explaining why the AU terminated. It was suggested that the codes specify general catgegories of potential issues with out being too specific.
 
Proposed Codes:
* 0 - Normal Exit
* 100 - Abnormal AU termination due to the AU's operation ("It's not you, its me")
* 200 - Abnormal AU termination due to the LMS's operation ("It's you, not me") 

The group did not come to consensus on  the categories or issues/codes and agreed to the continue the discussion in subsequent meetings.


-----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/


-----


