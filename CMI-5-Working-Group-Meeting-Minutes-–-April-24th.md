cmi5 Working Group Meeting Minutes – April 24th

**<u>Attendees</u>**

* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Florian Tolk (ADL)
* Dennis Hall (Learning Templates)
* Mark Grant (Independent)
* Henry Ryng (INXSOL)
* Geir Fuhre Pettersen (Conexus)
* Christopher Thompson (Medcom, Inc.)

( Complete Attendee list being compiled...)

**<u>Notes</u>**

**LMS Course Process Flow**

The group continued its discussion on LMS course processing flow and related flow chart.  Adding initial course evaluation flow (on enrollment).

**cmi5 Spec Clarifications**

The group discussed possible clarifications for the following items:

1.  **Confusing terminology - "AU records statements"** - The spec indicates that the AU "records statements" in multiple places.  The word "records" is confusing because the LRS records statements.  An more appropriate term for the AU transmitting xAPI statement data would be the word "sends" (i.e. the AU "sends statements")

1.  **Inconsistent conformance language for Passed Statement** - In _Section 9.3.4 Passed_, the "AU Obligations" row does on not contain a statement limiting the number of Passed statements to one per registration. It should be consistent with _Section 9.3.3 Completed_.  So Section 9.3.4 should changed as follows:

> ... The AU MUST NOT issue multiple statements with "Passed" for the same AU within a given AU session or course registration for a given learner.

It important to note that adding such language does not change spec requirements as _Section 9.3. Verbs_ clearly states the following: 

> **_Only one "Passed" cmi5 defined statement is allowed per registration._**

----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/