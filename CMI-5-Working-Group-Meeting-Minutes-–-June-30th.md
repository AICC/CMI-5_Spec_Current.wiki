cmi5 Working Group Meeting Minutes – June 30th, 2017

**<u>Attendees</u>**
* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Art Werkenthin (RISC, Inc)
* Ben Clark (Rustici Software)
* Henry Ryng (InXSOL)
* Ray Lowery (Pratt & Whitney)
* Clayton Miller (NextPort Engineering)
* David Pesce (Exputo)
* Christopher Thompson (Medcom, Inc.)


**<u>Notes</u>**

**Testing Requirements Document**

The group continued work on the cmi5 testing requirements document.
[See Current Draft](https://github.com/AICC/CMI-5_Spec_Current/wiki/(Indexed)-cmi5-Conformance-Testing-Requirements-Draft)

**[Issue #543 - "langstring" not well specified ](https://github.com/AICC/CMI-5_Spec_Current/issues/543)**

The type xs:language is part of the XML XSD which references RFC 4646 (and its successors) which RFC
5656 is. So technically this is already correct.

The group agreed:

1. The party in question implemented langstring incorrectly
2. That it was not productive to define all the XML specification defined types.
3. this should be added to "common mistakes" to document the issue so that we can direct others to it

**Best Practices**

The group agreed on the following new best practice:

> **Best Practice #12 – Fetch URL Method errors**

> The fetch URL should return a 4xx HTTP error if an HTTP method other than POST is used.
 

**<u>Discussion for next week</u>** 
* Develop cmi5 Conformance Testing Requirements

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/