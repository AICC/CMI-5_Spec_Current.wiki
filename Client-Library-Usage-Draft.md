One HTML Example for each scenario.
-   Hello World
-   Simple Completed
-   Passed/Failed

**[How to use]{.underline}. (Hello world -- Scenario \#1)**

In this scenario, we will implement the bare minimum for a cmi5 enabled AU (content).  Launch and exit.

1.  **Include a reference to the ADL wrapper library.** This is
    available from the ADL Github site - See
    <https://github.com/adlnet/xAPIWrapper/tree/master/dist> ).

> *\<script src=\"Scripts/xapiwrapper.min.js\"\>\</script\>*

2.  **Include a reference to cmi5Controller.js.** This is available from
    the ADL Github site - See
    <https://github.com/adlnet/cmi5-Client-Library/tree/master/Examples/Scripts>

> \<script src=\"Scripts/cmi5Controller.js\"\>\</script\>

3.  **Include a reference to cmi5Wrapper.js.** See
    <https://github.com/adlnet/cmi5-Client-Library/tree/master/Examples/Scripts>

> \<script src=\"Scripts/cmi5Wrapper.js\"\>\</script\>

4.  **Parse launch parameters passed on the URL Launch line and set
    properties of the cmi5 controlle**r.

    cmi5Controller.setEndPoint(parse(\"endpoint\"));

    cmi5Controller.setFetchUrl(parse(\"fetch\"));

    cmi5Controller.setRegistration(parse(\"registration\"));

    cmi5Controller.setActivityId(parse(\"activityid\"));

    cmi5Controller.setActor(parse(\"actor\"));

5.  **Call the *cmi5Controller.startUp()* method.** Two call back
    functions are passed:

    a.  **cmi5Ready**\...\...This function is called once the controller
        has fetched the authorization token, read the State document and
        the agent Profile.

    b.  **startUpError**\...This function is called if the *startUp()*
        method detects an error.

6.  **Create the "cmi5Ready" function.**

    c.  Set Object Identifiers for your AU with
        *cmi5Controller.setObjectProperties(*langstring, actitityType,
        name, description*)*

    -   The langstring used by the AU ( Example: \"en-US\" )

    -   The actitityType (Example:
        \"http://adlnet.gov/expapi/activities/assessment\")

    -   The name of the AU (Example: "ADL AU Example 1\")

    -   The description of the AU (Example : \"This is a simple of an
        AU.\")

    d.  Issue the initialized Statement

    e.  SendStatement(\"Initialized\");

7.  **Create the "startUpError" function**.

    f.  Set your error handling according to your preferences (console,
        alert, etc)

8.  **Add reference to FinishAU() in your UI for learner exit event.**

**[How to use]{.underline}. (Simple Completed -- Scenario \#2)**

Steps 1 -- 7 (Same as Scenario \#1)

8.  When learner finishes all activities - Send Completed Statement --

> *SendStatement(\"Completed\");*

9.  Add reference to FinishAU() in your UI for learner exit event.

**[How to use]{.underline}. (Pass/Failed -- Scenario \#3)**

In this scenario, the learner will be assessed in a scored activity. The
activity has a MasteryScore associated with it from the course
structure.

***Steps 1 -- 7 (Same as Scenario \#1)***

8.  Get the MasteryScore

> var score = cmi5Controller.getMasteryScore();

9.  Assess Learner (Learner performs assessment activity)

10. Judge Score -- Based on Score , Send Statement:

> *if (score \>= cmi5Controller.getMasteryScore()) {*
>
> *SendStatement(\"Passed\", score);*
>
> *} else {*
>
> *SendStatement(\"Failed\", score);*
>
> *}*

11. Add reference to FinishAU() in your UI for learner exit event.
