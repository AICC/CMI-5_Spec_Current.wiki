cmi5 Working Group Meeting Minutes – June 1st

**<u>Attendees</u>**
* Bill McDonald (Working Group Leader)
* Andy Johnson (ADL)
* Ben Clark (Rustici)
* Art Werkenthin (RISC, Inc)
* Dennis Hall (Learning Templates)
* Jeremy Chapman (Pratt & Whitney)
* Kirk Chapman (Independent)
* Ray Lowery (Pratt & Whitney)
* Clayton Miller (NextPort)
* Charles Touron (USARMY CAC)
* Christopher Thompson (Medcom, Inc.)
* Henry Ryng (inXsol)
* Mark Grant (Independent)
* David Pesce (Exputo)
* Pankaj Agrawal (Independent)
* Laurent Virgos (Independent)


**<u>Notes</u>**

**xAPI LMS Group**

Pankaj Agrawal explained a proposal for an LMS specific xAPI profile.  Unlike cmi5 (with focuses on LMS/Learning content interoperability), this profile would be for LMS specific events (like registration, classroom events, etc).  Multiple LMS systems could share LRS's with this profile.

As with other profiles the group expressed interest in coordination to ensure that this (and other) proposed xAPI profiles are complimentary.

**cmi5 spec errata - LaunchParameters**

The group agreed to change the string value example to 

`Sample value:`
`<launchParameters>`
`Start=1,QuizMode=1,FastForward=On`
`</launchParameters>`


**cmi5 JSON examples**

Completed Move On - Completed
* LaunchParameters = normal string (name/value)

Completed or Passed Move On - Passed
* LaunchParameters = string looks like JSON (JSON parse)

Completed and Passed Move On
* LaunchParameters = (delimited) QueryString

JSON=delimited
QueryString=NameV
Standard Name/value pairs = normal one


Completed and Passed - Multiple Session to Satisfy
* Entitlement Key - with alternate

Completed and Passed Move On with Mastery Score
* Entitlement Key - without alternate

Add Agent Profile to all examples
* German
* Spanish
* En-GB


**<u>Discussion for next meeting</u>** 

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/