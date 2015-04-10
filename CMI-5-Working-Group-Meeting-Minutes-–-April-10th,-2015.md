CMI 5 Working Group Meeting Minutes – April 10th, 2015


**<u>Attendees</u>**

* William A. McDonald – Boeing Flight Services
* Ben Clark – Rustici Software
* Art Werkenthin - RISC
* Andy Johnson – ADL
* Jason Haag - ADL 
* Tyler Mulligan – ADL
* Marcus Birtwhistle - ADL
* Henry Ryng  - INXSOL
* Chris Amyot - ICOM Productions
* Severin Neumann – eLearning AG
* Ray Lowery – Pratt & Whitney
* Chris Handorf – Pearson
* David Pesce - Exputo

If I missed anyone, please let me know…

**<u>Notes</u>**


**Course Structure XSD**

**Objectives**

"Orphaned" Objectives (objectives that are not referenced by any AU or block) have no required LMS behavior associated with them.
(They are outside the scope of this specification).

Objectives have many-to-many relationship with AU's and Blocks

Each AU or Block element may have a collection of Objective ID's.

As previously discussed, objectives’ definitions (titles, descriptions) will be centralized in a Objectives element in the cmi5.xsd.

**New Course level metadata element for “Language”.**

"Language" will specify which languages will be supported by the course. 
All of the languages specified in this element must be present in langstrings for each course element (AU and Blocks).
The LMS will be expected to display the language specific titles and descriptions for course elements based on the learner’s language preference (if specified in the LMS’s user profile).

```
<Language>
  <"en-US">
  <"es-MX">
<Language/>

<AU>
<title>
   <langstring lang="en-US">This is an au title</langstring>
   <langstring lang="es-MX">Se trata de un título del au</langstring>
</title>
.
.
.
</AU>
```


**<u>Next Meeting</u>**

Apr 15th, 2015 – 10:00 am US Eastern Time (as part of the CMI-5 working group meeting in Washington, DC next week)
