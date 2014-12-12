CMI 5 Working Group Meeting Minutes - December 12th, 2014

**<u>Attendees</u>**
* William A. McDonald – Boeing Flight Services
* Bernard Bouyt - Airbus
* Andy Johnson – ADL
* Peter Berking – ADL
* Tyler Mulligan - ADL
* Art Werkenthin - RISC
* Ben Clark – Rustici Software
* Dan Lopez – ApprenNet
* Rich Benak -  
* Pankaj Agrawal – Next Software Solutions


**<u>Notes</u>**

**GotoMeeting Conferencing Problems**

We are now using the ADL sponsored GotoMeeting Webinar.  There have been issues with multiple registration links for each meeting instance.  We think this has been resolved.  

The new registration link is as follows:
* Registration URL: https://attendee.gotowebinar.com/register/1993062001035414786
* Webinar ID: 104-365-515

If you have difficulty accessing next week’s webinar, please re-register with this link


**CMI-5 Runtime Changes**

Section 10.0
* Change to contextTemplate
* add moveOn element to State API document created by the LMS


> moveOn

> Description: The launch method from the Course Structure. Used by the LMS when launching the AU (in a web-browser environment) to tell the AU whether it has redirected the existing web-browser window to the AU's URL or spawned a new browser window for the AU.

> LMS Required: Yes

> AU Required: No

> LMS Usage: LMS must include a value from the course structure moveOn value for the AU.

> AU Usage: AU may get the moveOn value from the LMS.LaunchData state document and may use the value to modify its behavior.

> Data type: String

> Value space: moveOn values as defined in CMI-5 Course Structure specification (7.1.4 AU Metadata)

> Sample value: "Passed"


**CMI-5 Course Structur**e

7.1.1 Course Metadata

Change 
courseIdentifier to "courseId"


Group agreed that it was time to talk about defining a course ware package.
Courseware Package


**PENS (Package Exchange Notification Service)**

Ben Clark proposed that the CMI-5 group update the AICC document for PENS to include a new package type for CMI-5. A new github repository will be added for this effort.

Tools suggested to convert PENS word document to Markdown
* https://github.com/benbalter/word-to-markdown
* http://stackoverflow.com/questions/1043768/quickly-convert-rtf-doc-files-to-markdown-syntax-with-php


**<u>Next Meeting</u>**

Dec 19th, 2014 – 10:30am US Eastern Time

