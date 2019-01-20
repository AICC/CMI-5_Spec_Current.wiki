CMI 5 Working Group Meeting Minutes – January 18th

**<u>Attendees</u>**
* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Art Werkenthin (RISC, Inc)
* _Rest of Attendee list currently being compiled ...._


**<u>Notes</u>**

***

**cmi5 Client JavaScript Library**

The group began work on a cmi5 Client JavaScript library based on the _*cmi5 AU simulator*_ created by Art Werkenthin.  The project will be Open Source and licensed under the Apache 2.

**<u>Repo Folder Organization</u>**
 * Root folder 
    * **ReadMe.md** - API documentation and links to narratives & examples
    * **Narrative.md** – Cookbook assembly instructions for making a cmi5 AU
 * Scripts folder
     *  **cmi5Wrapper.js** - wrapper library for cmi5 calls
     *  **cmi5Controller.js** - main cmi5 library
     *  **xapiwrapper.min.js** - Minified ADL xAPI wrapper library
     *  Other ADL supporting libraries (if required)
           * verbs.js (adl)
           * xapistatement.js (adl)
  * Examples Folder (one example per subfolder)
           * Generic "Hello World" cmi5 AU
           * One per each scenario in "the cookbook"
           * Art Werkenthin's AU pages demonstration

The GitHub repository will be owned by the ADL is located here:

*  [https://github.com/adlnet/cmi5-Client-Library](https://github.com/adlnet/cmi5-Client-Library)


----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/