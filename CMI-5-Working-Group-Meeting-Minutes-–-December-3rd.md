cmi5 Working Group Meeting Minutes – November 19th

**<u>Attendees</u>**

* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Henry Ryng (InXsOL)
* George Vilches (Rustici Software)
* Christopher Thompson (Medcom, Inc.)
* Russ Engoran ()
* Paul Tyson (Oberon Technologies)
* Brian Duck ()
* Geir Fuhre Pettersen (Conexus)
* Matt Westover (ECZ & Company)
* Thomas Turrell-Croft (berrycloud)
* Martin Koob (VideoLinkWell)
* Jack Bowden (US Army University)


**<u>Notes</u>**

**cmi5 xAPI Profile**

The group resumed its discussion of a cmi5 xAPI profile definition and determined that the issue should be deferred to a threaded discussion the following Github Issue: 
* [Composable Templates and Statement Template Satisfaction (via Statement Template Validator)](https://github.com/AICC/CMI-5_Spec_Current/issues/760)

The following xAPI Profile topics were discussed:

* Composable vs Multiple Statement Templates
* xAPI Profile functional gap - A way to specify "one or more" or "all templates" or logic for specifying which combination of templates are required.
     * Zero or more – one or more.
* 2 Different use cases for xAPI profiles:
   1. Requirements definition
   2. Runtime Validation
* IEEE xAPI Profile Spec Working Group
* Project Persephone – xAPI template validator – opensource software
   * https://github.com/yetanalytics/project-persephone
* Curb xAPI profile – until new release of cmi5 ?
* xAPI Profile spec questions…
   1. Q1 - should there be way for a template statement validator to answer yes or no to does this statement meet validation one of set of statement templates? (does it match one of template groups - cmi5 defined or cmi5 allowed)
   2. Q2 - Is there way for pattern to specify a specific set of templates?  (a collection)
cmi5 Example (to enable composability):
        * One statement template for (base) cmi5 statements
        * One statement Template for cmi5 allowed
        * One statement Template for cmi5 define

**Project CATAPULT**
* A number of PRs have been identified are in process

**cmi5 Adoption**
* At I/ITSEC there were a number of simulation vendor expressing interest in cmi5 deployment.

**Next Meeting**

* The group will discuss a new cmi5 spec draft to explicitly define the "derived requirements" identified in testing requirements.

-----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/



-----