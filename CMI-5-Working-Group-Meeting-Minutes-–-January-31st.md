cmi5 Working Group Meeting Minutes –  January 31st

**<u>Attendees</u>**
* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Florian Tolk (ADL)
* Jonothan Poltrak (Veracity)
* Mark Grant (Independent)
* Henry Ryng (InXSol)
* Art Werkenthin (RISC, inc)
* David Pesce (Exputo)


---

**<u>Notes</u>**

**cmi5 client library**

The group discussed adding actual HTML examples for the three cmi5 client library example scenarios described on the the gitHub IO site at:
 
   * http://aicc.github.io/CMI-5_Spec_Current/client/

The "passed/failed" HTML/JavaScript example is already complete.  Art Werkenthin will make 2 more derivatives of this to for the "Hello World" and "Simple Completed" scenarios.  When all three samples are available they will be linked to the article.

**(cmi5) jsonld - xAPI Profile**

The group reviewed the cmi5 jsonld (see below)

     *  https://github.com/adlnet/xapi-authored-profiles/blob/master/cmi5/cmi5.jsonld

and found that it was inconsistent with the cmi5 specification regarding its profile "id" (identified by xAPI context/categories).  It is portrayed as follows: 

> "id": "https://w3id.org/xapi/cmi5"

This is incorrect.  In the cmi5 specification the it defined as follows:

> 9.6.2.1 cmi5 Category Activity

> An Activity object with an "id" of "https://w3id.org/xapi/cmi5/context/categories/cmi5" in the "category" context activities list to be used in cmi5 defined statements as described in section 7.1.3.




----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/