cmi5 Working Group Meeting Minutes  - November 20th, 2015

**<u>Attendees</u>**

* Bill McDonald - cmi5 Working Group Leader
* Andy Johnson – ADL 
* Ray Lowery - Pratt & Whitney
* Ben Clark – Rustici Software
* Art Werkenthin – RISC inc
* Andrew McGarrity - Thrivist
* Dennis Hall - Learning-Templates.com
* David Pesce – Exputo
* Patrick Selby - LexisNexis

**<u>Notes<u/>**


**cmi5 Specification Changes**

**Issue #390 - Section 7.0 repeated/confusing requirements**

Change section 13.1.4 AU Metadata - (Description of _URL_) as follows:

>Description:
>* A relative or fully qualified URL that references the launch point of the AU.
>* To accommodate "non-browser" applications, an application specific protocol may be used in the url:

 ```<scheme>://<URL to content>```
>* Regardless of the value of <scheme>, the remaining portion of the URL MUST conform to RFC1738 - Uniform Resource Locators (URL).
>* If the url includes a query string, the values from that query string MUST be merged with the cmi5 parameters at launch time (see Section 8.1.1 of the cmi5 Runtime Environment).

Change Section 7.0 AU Requirements to be more "normative".  Eliminate MUST statements and remove duplication.

>7.0 AU Requirements
AU’s requirements to conform to this specification are as follows:
>1. Implement the runtime launch interface as defined in Section 8 - Content Launch Mechanisms.

>2. Implement runtime communication defined in the xAPI Specification.

>3. Implement State API requirements in this specification are defined in Section 10.

>4. Implement Profile API requirements in this specification are defined in Section 11.

>5. Implement Statement API requirements as defined in the following sub section.

Remove section 7.1 AU State API Requirements (as it is redundant)


**<u>Next Meeting:</u>**

_**Please note that there will be no meeting on November 27th, 2015 due to the (US) Thanksgiving Holiday.**_

Next Meeting: Dec 4th, 2015 – 10:30 am US Eastern Time

**<u>Previous Minutes</u>**

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub</u>**

https://github.com/AICC