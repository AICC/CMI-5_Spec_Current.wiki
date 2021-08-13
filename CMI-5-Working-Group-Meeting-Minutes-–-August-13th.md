cmi5 Working Group Meeting Minutes – August 13th

**<u>Attendees</u>**

* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Florian Tolk (ADL)
* Art Werkenthin (RISC,inc)
* David Pesce (Exputo)
* Henry Ryng (InXSol)
* George Vilches (Rustici Software)
* Christopher Thompson (Medcom, Inc.)
* Megan Bowe (Making Better)
* Yifei Dong(KeyBridge Technologies)
* Thomas Turrell-Croft (berrycloud)
* Russ Engoran ()
* Geir Fuhre Pettersen (Conexus)
* Carsten König ()

**<u>Notes</u>**

**Pull Requests**

The group approved the following pull requests (best practices and spec clarifications):
* [#748 - Adjust best practice 15](https://github.com/AICC/CMI-5_Spec_Current/pull/748)
* [#747 - Update to best practice #1](https://github.com/AICC/CMI-5_Spec_Current/pull/747)
    * This was discussed at length with a change made to retain the use of the "parent" property.
    * The Objectives use case doesn't explictly fit the properties (parent,  grouping, category, other)
    * An xAPI search of objectives data could be done with “related activities” 
* [#746 - Add AU initialize behavior to the Conceptual Model](https://github.com/AICC/CMI-5_Spec_Current/pull/746)
* [#744 - Remove xAPI section reference for Activity Profile API.](https://github.com/AICC/CMI-5_Spec_Current/pull/744)
* [#742 - Polish sample heading](https://github.com/AICC/CMI-5_Spec_Current/pull/742)
* [#741 - Fix language preferences in samples](https://github.com/AICC/CMI-5_Spec_Current/pull/741)

The group discussed Pull Request  [#749](https://github.com/AICC/CMI-5_Spec_Current/pull/749) at length, it proposed a change to the "reason" extension making it a "language map" and the addition "error" extentsion.  And alternative aproach was proposed where "reason" would be as follows:
* "Reason" (a machine readable code) + "Reason Explanation" (Human readable with a Language Map)

This approach could serve a structure for more statments beyond Wavied (like Abandoned, and other unforseen use cases)

Since this is new functionality it will be considerded for a future release of the spec after more discussion.

-----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/


-----


