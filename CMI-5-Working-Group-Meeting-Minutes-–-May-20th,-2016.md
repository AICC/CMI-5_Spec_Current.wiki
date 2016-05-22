cmi5 Working Group Meeting Minutes – May 20th, 2016

**<u>Attendees</u>**
* Bill McDonald - cmi5 working group leader
* Andy Johnson - ADL
* Ben Clark - Rustici Software
* Brian Miller - Rustici Software
* Art Werkenthin - RISC 
* David Merryweather - MacMillan
* David Pesce - Exputo
* Dennis Hall - eLearning Templates
* Henry Ryng - inXsol
* Giovanni Sorrentino - E-CO e-Learning Studio


**<u>Notes<u/>**

**Issue #424 - Explicitly allow the LMS to override the masteryScore, LaunchParameters, and moveOn**

Per May 20th Meeting,  Will add the following to pull request #470 to resolve outstanding issues raised:

>**10.0 xAPI State Data Model**
>
> **masteryScore**
> 
> **LMS Usage:**	
> 
> If a masteryScore is present in the course structure the LMS MUST provide a masteryScore in the State API document. The masteryScore value written in the State API Document MAY be different than the one in the course structure (e.g. based on administrative rules defined by the LMS).

> **moveOn**
> 
> **LMS Usage:**	
> 
> The LMS must provide a moveOn value in the state API document. The moveOn value written in the State API Document MAY be different than the one in the course structure (e.g. based on administrative rules defined by the LMS)


> **launchParameters**
>
> **LMS Usage:**	
> The LMS MUST provide a launchParameters value in the state API document. The launchParameters value written in the State API Document MAY be different than the one in the course structure (e.g. based on administrative rules defined by the LMS).

> **9.6.3.2 masteryScore**
>
> **Description:**
> "masteryScore" as provided in the LMS Launch Data for AU plus registration used to determine the pass/fail result based on score.
> 

**Issue #447 - Launch URL should be recorded in Launched statement**




**All Previous CMI-5 Meeting Minutes**

https://github.com/AICC/CMI-5_Spec_Current/wiki

**CMI-5 on GitHub:**

https://github.com/AICC/CMI-5_Spec_Current