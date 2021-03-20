cmi5 Working Group Meeting Minutes – March 12th

**<u>Attendees</u>**

**<u>Attendees</u>**
* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Art Werkenthin (RISC, inc)
* Henry Ryng (InXSOL)
* David Pesce (Exputo)
* Megan Bowe (Making Better)
* Simon Hsu (KeyBridge Technologies)
* Yifei	Dong (KeyBridge Technologies)
* Jack Bowden ()
* Carsten König ()
* Russ Engoran (Mosaic)

**<u>Notes</u>**

**cmi5 Course Sequencing**

The group continued its discussion of the course sequencing features for the course structure.  The group discussed the benefits of the following uses of the proposed collateralCredit property:

Option 1: 
  * Property: Block or AU
  * List: AU only

Option 2
  * Property: AU only
  * List: AU only


The group determined that "Option 1" was preferable as it provided more flexibility.   Based on this discussion, the group updated the description for collateralCredit as follows:

> **collateralCredit**

> **Required:** No

> **Data type:** collateralCreditReference

> **Description:** The purpose of this optional property is to communicate the intention of the course author to the LMS how to approach scenarios such as "testing out" or instances for use of waived regarding this AU (or Block). The LMS MAY choose to implement the author’s recommendations. If implemented, this property defines a List of AUs (that MUST be in the course structure) that the LMS MUST issue Waived statements for when this AU (or Block) is Satisfied.  LMS should use reason of "Tested Out" or "Equivalent AU".   LMS's MAY provide additional information (such as the AU/Block id) within the "waived" Statement as an LMS defined extension.

> **Value space:** List of ids from other AU’s in the course

> Sample value:

> `<collateralCredits> `

> `<collateralCredit idref ="example.com/xyz123"></collateralCredit>  `

> `<collateralCredit idref ="example.com/xyz456"></collateralCredit>  `

> `<collateralCredit idref ="example.com/abc123"></collateralCredit>  `

> `</collateralCredits> `

 


-----
-----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/


-----

***




