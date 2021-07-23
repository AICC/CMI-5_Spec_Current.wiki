cmi5 Working Group Meeting Minutes  – July 16th

**<u>Attendees</u>**
* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Art Werkenthin (RISC, Inc)
* Brian Miller (Rustici Software)
* George Vilches (Rustici Software)
* Henry Ryng (INXSOL)
* Christopher Thompson (Medcom, Inc.)
* Megan Bowe (Making Better)
* Yifei Dong(KeyBridge Technologies)
* Simon Hsu (KeyBridge Technologies)
* Thomas Turrell-Croft (berrycloud)
* Russ Engoran ()
* Geir Fuhre Pettersen (Conexus)




**<u>Notes</u>**

The group discussed and resolved the following issues:

**[#735 - Implications of trimming whitespace from course structure](https://github.com/AICC/CMI-5_Spec_Current/issues/735)**
* After some discussion, it was agreed that the examples should be changed to be consistent with the "simple-cmi5.xml" course structure example in the spec
* See Pull Request (https://github.com/AICC/CMI-5_Spec_Current/pull/723)


**[#734 - languagePreference refers to the wrong xAPI spec section](https://github.com/AICC/CMI-5_Spec_Current/issues/734)**
* In section 11.1, the spec incorrectly states: 
> The languagePreference MUST be a comma-separated list of RFC 5646 Language Tags as indicated in the xAPI specification (Section 5.2).
* The xAPI specification does NOT specify a comma separated list in 5.2. So the group agreed to remove "as indicated in the xAPI specification (Section 5.2)" which keep the function requirement the same while eliminating the incorrect statement about xAPI Section 5.2.
* See Pull Request (https://github.com/AICC/CMI-5_Spec_Current/pull/736)
* It is expected that languagePreference will be functionally updated in future versions of the spec.




-----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/


-----


