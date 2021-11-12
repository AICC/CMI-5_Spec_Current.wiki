cmi5 Working Group Meeting Minutes – November 5th, 2021

**<u>Attendees</u>**

* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Florian Tolk (ADL)
* Art Werkenthin (RISC, Inc)
* Henry Ryng (InXSol)
* George Vilches (Rustici Software)
* Christopher Thompson (Medcom, Inc.)
* Yifei Dong (KeyBridge Technologies)
* Simon Hsu (KeyBridge Technologies)
* Russ Engoran ()
* Paul Tyson (Oberon Technologies)
* Brian Duck ()
* Carsten König ()
* Geir Fuhre Pettersen (Conexus)
* Erica Coss (ezconsulting)
* Matt Westover (ezconsulting)


**<u>Notes</u>**

**xAPI Profile Server/Specification**

The group continued its discussion of updating the cmi5 profile with the goal of making it reflect the cmi5 specification as closely as possible with the xAPI Profile specification.  (Noting that xAPI profile specification cannot fully express the cmi5 specification in a xAPI profile)

The group began be making edits to add missing verbs to the profile.  **[See this profile working draft from the meeting](https://github.com/AICC/CMI-5_Spec_Current/blob/gh-pages/working-docs/cmi5-json-ld-profile-2021-11-05.json)**

The group then discussed the following approach to defining the cmi5 xAPI profile:

1. Define General Restrictions Template (All Statements)
2. Define cmi5 Allowed Statements Template
    * Restrict out cmi5 defined ("https://w3id.org/xapi/cmi5/context/categories/cmi5")
3. Define specific cmi5 template for each of cmi5 defined verbs (9)
   * Specify "https://w3id.org/xapi/cmi5/context/categories/cmi5" must be included

There was considerable discussion and debate over whether there should be more (10) templates or fewer templates that would be "composable".  

How the "10 templates" approach would work was fairly clear, but how "composable templates" could work was not entirely understood and warrants more discussion.  

The role of Patterns combined with Templates were discussed as a possible approach to the composable templates.

-----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/



-----