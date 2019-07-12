cmi5 Working Group Meeting Minutes – June 21st

**<u>Attendees</u>**
* Andy Johnson (ADL)
* Florian Tolk (ADL)
* Scott Martin (ADL)
* Christopher Thompson (Medcom, Inc.)
* Dennis Hall (Learning Templates)
* Henry Ryng (InXSol)
* Art Werkenthin (RISC, Inc)
* David Pesce (Exputo)

**<u>Notes</u>**

***

The group discussed the cmi5 Use case of an integrated app.  As long as the LRS endpoint is the same as the LMS, the LMS is responsible for the AU as follows: 
* moveOn Value = "Passed" : If the LMS receives a statement with the verb "Passed", then the LMS will consider the AU satisfied. 
* moveOn Value = "Completed" : If the LMS receives a statement with the verb "Completed", then the LMS will consider the AU satisfied. 
* moveOn Value = "CompletedAndPassed" : If the LMS receives statements with the verbs "Completed" and "Passed", then the LMS will consider the AU satisfied. 
* moveOn Value = "CompletedOrPassed" : If the LMS receives a statement with either of the verbs "Completed" or "Passed", then the LMS will consider the AU satisfied. 
* moveOn Value = "NotApplicable": The LMS will consider the AU satisfied. 
This means the LMS is responsible for the contents of the LRS in relation to AU satisfaction, thus an “outside” source, as long as within cmi5 Statements, can influence a cmi5 course.  Example, cmi5 registration is handed off to an app, then the app sends cmi5 completion statements after a learner has completed a task.  The cmi5 course would then react to it once the learner is within the course again. 


----

**<u>All Previous cmi5 Meeting Minutes</u>** 

https://github.com/AICC/CMI-5_Spec_Current/wiki

**<u>cmi5 on GitHub:</u>** 

http://aicc.github.io/CMI-5_Spec_Current/