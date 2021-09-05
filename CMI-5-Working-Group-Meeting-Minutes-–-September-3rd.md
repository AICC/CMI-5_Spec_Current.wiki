cmi5 Working Group Meeting Minutes – September 3rd

**<u>Attendees</u>**

* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Art Werkenthin (RISC, Inc)
* Henry Ryng (InXSol)
* Brian Miller (Rustici Software)
* George Vilches (Rustici Software)
* David Pesce (Exputo)
* Christopher Thompson (Medcom, Inc.)
* Thomas Turrell-Croft (berrycloud)
* Megan Bowe (MakingBetter)
* Russ Engoran ()



**<u>Notes</u>**

The  group continued its discussion for "new" reason extension (from the AU) for Terminated Statements.

 AU (Premature Termination – “I need admin intervention” ) Reasons:

General Error Code Ranges:
   * 0 – everything is fine!
   * 100 - Does not require LMS admin intervention - Recoverable (learner resolvable)
   * 200 - Does Requires LMS admin intervention - Unrecoverable (LMS Admin Intervention - resolvable)
          * Must (LMS admin must deal with) LMS - 200
          * May (Learner may deal with) AU - 100

* **cmi5 Spec Related (200)**
      * Instructional
            * MoveOn Incorrectly (Incompatible with AU) – Passed, Completed, etc.  (200)
            * MasteryScore – Can’t be obtainable value or lower than  (200)
      * Technical
            * LaunchMethod (Window/ Frame Set not Compatible (200)
            * LaunchParameters (200)
      * Business Rules
            * EntitlementKey (200)
* **AU Design/Other**
      * Instructional
            * Too Many Attempts (200)
            * Cheating Detection (200)
            * Prerequisites not met (100)
      * Business
            * Time Restriction (100)
            * Place Restriction (Geography) (100)
            * Payment Required (100)
            * Language Not Available (Accessibility not Available) (100)
            * User not Qualified/Does not meet restrictions (100)
            * Role (something that the AU knows about the user’s profile) (100)
            * User (Regulatory/professional) License (100)
            * Age / (User Profile) Restriction (Must be over 18)  - (100)
      * Technical
            * Assets Not Available (Can’t reach a Video, etc.) (100 / 200)
            * Dependencies not Available (Browser, OS, hardware, Systems etc.) (100)
            * Runtime Error (100)
            * File Corruption  (100)
            * Permissions Error (100)




-----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/


-----

