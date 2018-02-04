**\_Disclaimers/Limits\_**

Because compliance cannot be verified – it does not mean that an LMS (or AU) is not cmi5 conformant.

_Failure to import course structures ( __with over 1000 AU&#39;s__ ) due to size/capacity of the system does not indicate failure of compliance with cmi5_.  (

Test suite AU failure to execute due to software/environment conflicts…

**LMS**

- (TestSuite) Create Test Course Structure(s)
  - Multiple course structures
    - ZIP Package vs XML only
    - Mix of Relative and Fully Qualified URLS
    - One for size test 1000 + AU&#39;s
      -
    - Smaller one for Completion (Satisfied Test)
      - Large enough to test all MoveOn Criteria
        - Blocks, AU&#39;s
- (Human) Import that structure(s) into the LMS (admin user)
- (Human) Register the learner (admin User)
- (Human) Access the course as a learner
  - Selected AU&#39;s (not all)
- (Machine) AU&#39;s (Testsuite) inspect LMS/LRS data
- (Human) Procedure for learner to follow thru the course(s).
  - Initial entry
  - Re-entry of AU&#39;s
- (Human) Modify course structure (admin user) and verify effect as a learner
  - Eg, MasteryScore, MoveOn, etc

**AU (Content) - Individually**

- (Human) add a reference (URL) to AU to inspect
- (Human) Launch _the_ AU and Interact with AU
- (Human) Re-entry to AU&#39;s
  - Launch in different modes
    - Review, Normal, Browse
- (Machine) Testsuite will inspect AU xapi data

**AU (Content) – Course Structure (on or more)**

- (Machine) Testsuite (LMS) – import/validate a course structure
- (Human) Launch _each_ AU in the course and Interact with AU
- (Human) Re-entry to AU&#39;s
  - Launch in different modes
    - Review, Normal, Browse
-  (Machine) Testsuite will inspect AU xapi data



**Course Structure/Package**

- (Machine) Inspect XML
  - XSD validation
  - Relative pathing &amp; Fully Qualified URL
- (Machine) Inspect Package
  - Inspect ZIP
  - File existence validation (ZIP)
    - Content
    - XML file
  - ZIP format (32/64)

# Testing Procedures

**Small course testing**

- **** (Human) Import that structure(s) into the LMS (admin user)
- **** (Human) Register multiple learners (admin User) – User 1, 2, 3….
- **** (Human) Access the course as a learner 1
  - **oo** Launch AU&#39;s in order
    - **** Do Not Launch (AU5 – Not applicable)
  - **oo** Complete all AU&#39;s with minimum MoveOn Criterial
  - **oo** Single Entry
  - **oo** Final Check AU (Assess results)
    - **** Run AU x after course complete (check for all satisfied)
    - **** A wait period should be established
    - **** AU x is Not Applicable
    - **** AU x is a test suite specific tool (not Normal AU scenario)
    - **** Alternate Credentials to Access to LRS for LMS issued statements.
      - **** AUx may not have sufficient access to query the LRS for statements issued by other AU&#39;s – So alternate credentials would need to be provided _(e.g. AUx will need to have a login form for alternate access- for &quot;deep queries&quot;)_
- **** (Human) Access the course as a learner 2
  - **oo** Launch AU&#39;s in order
  - **oo** Complete all AU&#39;s with MoveOn Criteria
  - **oo** Multiple Entry
  - **oo** Final Check AU (Assess results
    - **** Run AU x after course complete (check for all satisfied)
    - **** A wait period should be established
    - **** AU x is Not Applicable
    - **** Alternate Credentials to Access to LRS for LMS issued statements.
- **** (Human) Access the course as a learner 3
  - **oo** Launch AU&#39;s in any order
  - **oo** Multiple Entry (Re-launching - Exiting and Re-entering AU)
  - **oo** Complete all AU&#39;s except AU6
    - **** Partially Complete AU6 and re-enter
    - **** Complete AU6
  - **oo** Final Check AU(Assess results
    - **** Run AU x after course complete (check for all satisfied)
    - **** A wait period should be established
    - **** AU x is Not Applicable
    - **** Alternate Credentials to Access to LRS for LMS issued statements.

**Large course testing**

- **** (Machine) AU&#39;s (Testsuite) inspect LMS/LRS data
- **** (Human) Procedure for learner to follow thru the course(s).
  - **oo** Initial entry
  - **oo** Re-entry of AU&#39;s
- **** (Human) Modify course structure (admin user) and verify effect as a learner
  - **oo** Eg, MasteryScore, MoveOn, etc
- **** Final Check AU(Assess results)

&lt;?xml version=&quot;1.0&quot; encoding=&quot;utf-8&quot;?&gt;

&lt;courseStructure xmlns=&quot;https://w3id.org/xapi/profiles/cmi5/v1/CourseStructure.xsd&quot;&gt;

  &lt;course id=&quot;http://course-repository.example.edu/identifiers/courses/02baafcf&quot;&gt;

    &lt;title&gt;

      &lt;langstring lang=&quot;en-US&quot;&gt;Intro to Web Based Content&lt;/langstring&gt;

    &lt;/title&gt;

    &lt;description&gt;

      &lt;langstring lang=&quot;en-US&quot;&gt;

        This course will introduce you into the basics integrating xAPI with web

        based content.

      &lt;/langstring&gt;

    &lt;/description&gt;

  &lt;/course&gt;

&lt;block id=&quot; [http://www.example.com/identifiers/aublock/005430bf-b3ba-45e6-b47b-d629603d83d8](http://www.example.com/identifiers/aublock/005430bf-b3ba-45e6-b47b-d629603d83d8)&quot; &gt;

&lt;au id= [http://course-repository.example.edu/identifiers/courses/02baafcf/aus/4c07](http://course-repository.example.edu/identifiers/courses/02baafcf/aus/4c07)

     launchMethod=&quot;OwnWindow&quot;

     masteryScore=&quot;0.8501&quot;

     moveOn=&quot;Passed&quot;

     activityType=&quot;http://adlnet.gov/expapi/activities/media&quot;

&gt;

    &lt;title&gt;

      &lt;langstring lang=&quot;en-US&quot;&gt;Guess a Number&lt;/langstring&gt;

    &lt;/title&gt;

    &lt;description&gt;

      &lt;langstring lang=&quot;en-US&quot;&gt;

        This game uses xAPI to track the start and stop as well as the player&#39;s

        guesses.

      &lt;/langstring&gt;

    &lt;/description&gt;

    &lt;url&gt;./game.html&lt;/url&gt;



&lt;launchParameters&gt;xyz123&lt;/launchParameters&gt;

&lt;entitlementKey&gt;xyz-123-9999&lt;/entitlementKey&gt;

  &lt;/au&gt;

&lt;/block&gt;

&lt;/courseStructure&gt;



- Rollup discussion – Blocks with Blocks only as children

**Small Course Structure test (LMS)**

- Created by testsuite (Static or generated)
- Zip File with content
- Mix of relative and fully qualified URL&#39;s
- Nested Blocks
- Mixed Blocks -  Blocks with AU&#39;s and Block Children
- Blocks with Block children only

**Block1**

AU0

- launchMethod=&quot;OwnWindow&quot;
- moveOn=&quot; Completed &quot;
- &lt;Fully Qualified url&gt;
- &lt;launchParameters&gt;
- &lt;entitlementKey&gt;

**Block1.1**

AU1

- launchMethod=&quot;OwnWindow&quot;
- masteryScore=&quot;0.8501&quot;
- moveOn=&quot;Passed&quot;
- &lt;Relative url&gt;
- &lt;launchParameters&gt;
- &lt;entitlementKey&gt;

AU2

- launchMethod=&quot;OwnWindow&quot;
- moveOn=&quot; Completed &quot;
- &lt;Relative url&gt;
- &lt;launchParameters&gt;
- &lt;entitlementKey&gt;

AU3

- launchMethod=&quot;OwnWindow&quot;
- masteryScore=&quot;0.8501&quot;
- moveOn=&quot;CompletedAndPassed &quot;
- &lt;Relative url&gt;
- &lt;launchParameters&gt;
- &lt;entitlementKey&gt;

AU4

- launchMethod=&quot;OwnWindow&quot;
- masteryScore=&quot;0.8501&quot;
- moveOn=&quot;CompletedOrPassed &quot;
- &lt;Relative url&gt;
- &lt;launchParameters&gt;
- &lt;entitlementKey&gt;

AU5

- launchMethod=&quot;OwnWindow&quot;
- moveOn=&quot;NotApplicable&quot;
- &lt;Relative url&gt;
- &lt;launchParameters&gt;
- &lt;entitlementKey&gt;

**Block1.1.1**

**Block1.1.1.1**

AU6

- launchMethod=&quot;OwnWindow&quot;
- moveOn=&quot; Completed&quot;
- &lt;Fully Qualified url&gt;
- &lt;launchParameters&gt;
- &lt;entitlementKey&gt;

**AUx**

- launchMethod=&quot;OwnWindow&quot;
- moveOn=&quot;NotApplicable&quot;
- &lt;Relative url&gt;
- &lt;launchParameters&gt;
- &lt;entitlementKey&gt;

**Large Course Structure test (LMS) Test**

- Created by testsuite (Static or generated)
- Has 1001 AU&#39;s
- Fully Qualified URL
- Zipped and XML only

**Block1**

AU1

- launchMethod=&quot;OwnWindow&quot;
- moveOn=&quot; Completed &quot;
- &lt;url&gt;
- &lt;launchParameters&gt;
- &lt;entitlementKey&gt;

…

AU1 1001

- launchMethod=&quot;OwnWindow&quot;
- moveOn=&quot; Completed &quot;
- &lt;url&gt;
- &lt;launchParameters&gt;
- &lt;entitlementKey&gt;
-



# Testing Procedures

**Small course testing**

- **** TestSuite Generates a test course structure (XML)
  - **oo** (Initially) Static one to start
  - **oo** _(Later)_ a parameter driven generation of course structure.
- **** (Human) Import that structure(s) into the LMS (admin user)
- **** (Human) Register multiple learners (admin User) – User 1, 2, 3….
- **** (Human) Access the course as a learner 1
  - **oo** Launch AU&#39;s in order
    - **** Do Not Launch (AU5 – Not applicable)
  - **oo** Complete all AU&#39;s with minimum MoveOn Criterial
  - **oo** Single Entry
  - **oo** Final Check AU
    - **** Run AU x after course complete (check for all satisfied)
    - **** A wait period should be established
    - **** AU x is Not Applicable
    - **** Alternate Credentials to Access to LRS for LMS issued statements.
- **** (Human) Access the course as a learner 2
  - **oo** Launch AU&#39;s in order
  - **oo** Complete all AU&#39;s with MoveOn Criterial
  - **oo** Multiple Entry
  - **oo** Final Check AU
    - **** Run AU x after course complete (check for all satisfied)
    - **** A wait period should be established
    - **** AU x is Not Applicable
    - **** Alternate Credentials to Access to LRS for LMS issued statements.
- **** (Human) Access the course as a learner 3
  - **oo** Launch AU&#39;s in any order
  - **oo** Multiple Entry (Re-launching - Exiting and Re-entering AU)
  - **oo** Complete all AU&#39;s except AU6
    - **** Partially Complete AU6 and re-enter
    - **** Complete AU6
  - **oo** Final Check AU
    - **** Run AU x after course complete (check for all satisfied)
    - **** A wait period should be established
    - **** AU x is Not Applicable
    - **** Alternate Credentials to Access to LRS for LMS issued statements.

**Large course testing**

- **** TestSuite Generates a test course structure (XML)
  - **oo** (Initially) Static one to start
  - **oo** _(Later)_ a parameter driven generation of course structure.
- ****  (Machine) AU&#39;s (Testsuite) inspect LMS/LRS data
- **** (Human) Procedure for learner to follow thru the course(s).
  - **oo** Initial entry
  - **oo** Re-entry of AU&#39;s
- **** (Human) Modify course structure (admin user) and verify effect as a learner
  - **oo** Eg, MasteryScore, MoveOn, etc

# Detail Procedure

**Small course testing**

- **** TestSuite Generates a test course structure (XML)
  - **oo** (Initially) Static one to start
  - **oo** _(Later)_ a parameter driven generation of course structure.
- **** (Human) Import that structure(s) into the LMS (admin user)
- **** (Human) Register multiple learners (admin User) – User 1, 2, 3….
- **** (Human) Access the course as a learner 1
  - **oo** Launch AU0
    - **** _Inspect URL (for all N/V pairs)_
    - **** _Get Auth Token (fetch)_
    - **** _Inspect State API_
    - **** _Issue Initialized Statement_
    - **** Send Complete Statement
    - ****
    - **** Do Not Launch (AU5 – Not applicable)
  - **oo** Complete all AU&#39;s with minimum MoveOn Criterial
  - **oo** Single Entry
  - **oo** Final Check AU
    - **** Run AU x after course complete (check for all satisfied)
    - **** A wait period should be established
    - **** AU x is Not Applicable
    - **** Alternate Credentials to Access to LRS for LMS issued statements.
- **** (Human) Access the course as a learner 2
  - **oo** Launch AU&#39;s in order
  - **oo** Complete all AU&#39;s with MoveOn Criterial
  - **oo** Multiple Entry
  - **oo** Final Check AU
    - **** Run AU x after course complete (check for all satisfied)
    - **** A wait period should be established
    - **** AU x is Not Applicable
    - **** Alternate Credentials to Access to LRS for LMS issued statements.
- **** (Human) Access the course as a learner 3
  - **oo** Launch AU&#39;s in any order
  - **oo** Multiple Entry (Re-launching - Exiting and Re-entering AU)
  - **oo** Complete all AU&#39;s except AU6
    - **** Partially Complete AU6 and re-enter
    - **** Complete AU6
  - **oo** Final Check AU
    - **** Run AU x after course complete (check for all satisfied)
    - **** A wait period should be established
    - **** AU x is Not Applicable
    - **** Alternate Credentials to Access to LRS for LMS issued statements.

# Individual AU Test (Simple)

Scope:

- Simple Launch (Initial and re-entrant)

Setup:

- Course Structure
- Fully qualified URL to content
- LaunchData= AU specific parameters
- Moveon=Completed

1. **1.** _Add setup data – import course Structure_
2. **2.** _Register Learner in course, etc._
3. **3.**** Action: Launch AU**
  - **oo** _Result: LaunchConsole (LMS)_
    - **** _Launched Statement Issued_
    - **** _Write State API Document LMS.launchdata_
    - **** _Redirect Browser to AU URL +cmi5 Query string_
  - **oo** _Result: AU_
    - **** _Parse Query String_
    - **** _Call Fetch URL – Retrieve Authentication Token_
      - **** _Call Fetch URL 2 __nd__ Time to verify Error Issued_
    - **** _Read State API Document LMS.launchdata (verify structure)_
      - **** _Verify Launch Data Parameters from course structure are the same_
    - **** _Write Initialized Statement (success)_
    - **** _Present AU UI to learner (with results of checks)_
      - **** _OK/Failed list_
4. **4.**** Action: Exit AU  (Button)**
  -
    - **** _Write AU specific State API Document (state Id = AUtest, Registration, ActivityId, Actor)_
    - **** _Write Terminated Statement (Success)_
    - **** _Return To LMS (Use Return URL if provided or Close The AU window)_
5. **5.**** Action: **** (re) Launch AU**
  - **oo** _Result: LaunchConsole (LMS)_
    - **** _Launched Statement Issued_
    - **** _Write State API Document LMS.launchdata_
    - **** _Redirect Browser to AU URL +cmi5 Query string_
  - **oo** _Result: AU_
    - **** _Parse Query String_
    - **** _Call Fetch URL – Retrieve Authentication Token_
    - **** _Read State API Document LMS.launchdata (verify structure)_
      - **** _Verify Launch Data Parameters from course structure are the same_
    - **** _Write Initialized Statement (success)_
    - **** _Read AU-Specific State API Document. (Verify contents same)_
    - **** _Present AU UI to learner (with results of checks)_
      - **** _OK/Failed list_
      - **** _Previous Statements_
6. **6.**** Action: Send &quot;Completed&quot; (Button)**
  - **oo** _Result: AU_
    - **** _Write Completed Statement (Success)_
7. **7.**** Action: Exit AU  (Button)**
  - **oo** _Result: AU_
    - **** _Write Terminated Statement (Success)_
    - **** _Return To LMS (Use Return URL if provided or Close The AU window)_
  - **oo** _Result: LaunchConsole (LMS)_
    - **** _Satisfied Statement Issued – At Course Level_
    - **** _Verify Abandon Statement not issued for each session_
      - **** _After a reasonable period of time_

# Individual AU Test (One Entrance - Passed)

Scope:

- Simple Launch (ne launch pass)

Setup:

- Course Structure
- Fully qualified URL to content
- LaunchData= AU specific parameters
- Moveon=Passed

1. **1.** _Add setup data – import course Structure_
2. **2.** _Register Learner in course, etc._
3. **3.**** Action: Launch AU**
  - **oo** _Result: LaunchConsole (LMS)_
    - **** _Launched Statement Issued_
    - **** _Write State API Document LMS.launchdata_
    - **** _Redirect Browser to AU URL +cmi5 Query string_
  - **oo** _Result: AU_
    - **** _Parse Query String_
    - **** _Call Fetch URL – Retrieve Authentication Token_
      - **** _Call Fetch URL 2 __nd__ Time to verify Error Issued_
    - **** _Read State API Document LMS.launchdata (verify structure)_
      - **** _Verify Launch Data Parameters from course structure are the same_
    - **** _Write Initialized Statement (success)_
    - **** _Present AU UI to learner (with results of checks)_
      - **** _OK/Failed list_
4. **4.**** Action: Send &quot;Pass&quot; (Button)**
  - **oo** _Result: AU_
    - **** _Write Passed Statement (Success)_
5. **5.**** Action: Exit AU  (Button)**
  -
    - **** _Write AU specific State API Document (state Id = AUtest, Registration, ActivityId, Actor)_
    - **** _Write Terminated Statement (Success)_
    - **** _Return To LMS (Use Return URL if provided or Close The AU window)_
  - **oo** _Result: LaunchConsole (LMS)_
    - **** _Satisfied Statement Issued – At Course Level_
    - **** _Verify Abandon Statement not issued for each session_
      - **** _After a reasonable period of time_

# Individual AU Test (Abandoned – AU crash After Launch)

Scope:

- Simple Launch (Abandoned – AU crash After Launch)

Setup:

- Course Structure
- Fully qualified URL to content
- LaunchData= AU specific parameters
- Moveon=Completed

1. **6.** _Add setup data – import course Structure_
2. **7.** _Register Learner in course, etc._
3. **8.**** Action: Launch AU**
  - **oo** _Result: LaunchConsole (LMS)_
    - **** _Launched Statement Issued_
    - **** _Write State API Document LMS.launchdata_
    - **** _Redirect Browser to AU URL +cmi5 Query string_
  - **oo** _Result: AU_
    - **** _Parse Query String_
    - **** _Call Fetch URL – Retrieve Authentication Token_
      - **** _Call Fetch URL 2 __nd__ Time to verify Error Issued_
    - **** _Read State API Document LMS.launchdata (verify structure)_
      - **** _Verify Launch Data Parameters from course structure are the same_
    - **** _Write Initialized Statement (success)_
    - **** _Present AU UI to learner (with results of checks)_
      - **** _OK/Failed list_
4. **9.**** Action: Close AU (Abnormally Exit)**
5. **10.**** Action: Re-Launch AU (new session)**
  - **oo** _Result: LaunchConsole (LMS)_
    - **** _Abandoned Statement Issued_
    - **** _Launched Statement Issued_
    - **** _Write State API Document LMS.launchdata_
    - **** _Redirect Browser to AU URL +cmi5 Query string_
  - **oo** _Result: AU_
    - **** _Parse Query String_
    - **** _Call Fetch URL – Retrieve Authentication Token_
      - **** _Call Fetch URL 2 __nd__ Time to verify Error Issued_
    - **** _Read State API Document LMS.launchdata (verify structure)_
      - **** _Verify Launch Data Parameters from course structure are the same_
    - **** _Write Initialized Statement (success)_
    - **** _Present AU UI to learner (with results of checks)_
      - **** _OK/Failed list_
    - ****
6. **11.**** Action: Exit AU  (Button)**
  -
    - **** _Write AU specific State API Document (state Id = AUtest, Registration, ActivityId, Actor)_
    - **** _Write Terminated Statement (Success)_
    - **** _Return To LMS (Use Return URL if provided or Close The AU window)_
  - **oo** _Result: LaunchConsole (LMS)_
    - **** _Verify No Satisfied Statement_
    - **** _Verify Abandon Statement not issued for second session_
      - **** _After a reasonable period of time_

# Individual AU Test (2 AU Course - Abandoned)

Scope:

- Simple Launch (abandoned)

Setup:

- Course Structure – 2 AUs
- Fully qualified URL to content
- LaunchData= AU specific parameters
- Moveon=Completed, Completed

1. **1.** _Add setup data – import course Structure_
2. **2.** _Register Learner in course, etc._
3. **3.**** Action: Launch AU 1**
  - **oo** _Result: LaunchConsole (LMS)_
    - **** _Launched Statement Issued_
    - **** _Write State API Document LMS.launchdata_
    - **** _Redirect Browser to AU URL +cmi5 Query string_
  - **oo** _Result: AU_
    - **** _Parse Query String_
    - **** _Call Fetch URL – Retrieve Authentication Token_
      - **** _Call Fetch URL 2 __nd__ Time to verify Error Issued_
    - **** _Read State API Document LMS.launchdata (verify structure)_
      - **** _Verify Launch Data Parameters from course structure are the same_
    - **** _Write Initialized Statement (success)_
    - **** _Present AU UI to learner (with results of checks)_
      - **** _OK/Failed list_
4. **4.**** Action: Close AU 1 (Abnormally Exit)**
5. **5.**** Action: Launch AU2 (new session)**
  - **oo** _Result: LaunchConsole (LMS)_
    - **** _Abandoned Statement Issued (for AU1 session)_
    - **** _Launched Statement Issued (AU2 Session)_
    - **** _Write State API Document LMS.launchdata_
    - **** _Redirect Browser to AU URL +cmi5 Query string_
  - **oo** _Result: AU_
    - **** _Parse Query String_
    - **** _Call Fetch URL – Retrieve Authentication Token_
      - **** _Call Fetch URL 2 __nd__ Time to verify Error Issued_
    - **** _Read State API Document LMS.launchdata (verify structure)_
      - **** _Verify Launch Data Parameters from course structure are the same_
    - **** _Write Initialized Statement (success)_
    - **** _Present AU UI to learner (with results of checks)_
      - **** _OK/Failed list_
    - ****
6. **6.**** Action: Exit AU  (Button)**
  -
    - **** _Write AU specific State API Document (state Id = AUtest, Registration, ActivityId, Actor)_
    - **** _Write Terminated Statement (Success)_
    - **** _Return To LMS (Use Return URL if provided or Close The AU window)_
  - **oo** _Result: LaunchConsole (LMS)_
    - **** _Verify No Satisfied Statement_
    - **** _Verify Abandon Statement not issued for second session_
      - **** _After a reasonable period of time_

# Individual AU Test (Terminate – Then write more)

Scope:

- )

Setup:

- Course Structure (1 AU)
- Fully qualified URL to content
- LaunchData= AU specific parameters
- Moveon=Completed

1. **1.** _Add setup data – import course Structure_
2. **2.** _Register Learner in course, etc._
3. **3.**** Action: Launch AU**
  - **oo** _Result: LaunchConsole (LMS)_
    - **** _Launched Statement Issued_
    - **** _Write State API Document LMS.launchdata_
    - **** _Redirect Browser to AU URL +cmi5 Query string_
  - **oo** _Result: AU_
    - **** _Parse Query String_
    - **** _Call Fetch URL – Retrieve Authentication Token_
      - **** _Call Fetch URL 2 __nd__ Time to verify Error Issued_
    - **** _Read State API Document LMS.launchdata (verify structure)_
      - **** _Verify Launch Data Parameters from course structure are the same_
    - **** _Write Initialized Statement (success)_
    - **** _Present AU UI to learner (with results of checks)_
      - **** _OK/Failed list_
4. **4.**** Action: AU Terminate Button (Issue Terminate)**
  - **oo** _Result: AU_
    - **** _Issue Terminate Statement_
    - **** _Then – Issue Completed Statement (after reasonable time –as defined in se)_
5. **5.**** Action: Re-Launch AU (new session)**
  - **oo** _Result: LaunchConsole (LMS)_
    - **** _Abandoned Statement Issued_
    - **** _Launched Statement Issued_
    - **** _Write State API Document LMS.launchdata_
    - **** _Redirect Browser to AU URL +cmi5 Query string_
  - **oo** _Result: AU_
    - **** _Parse Query String_
    - **** _Call Fetch URL – Retrieve Authentication Token_
      - **** _Call Fetch URL 2 __nd__ Time to verify Error Issued_
    - **** _Read State API Document LMS.launchdata (verify structure)_
      - **** _Verify Launch Data Parameters from course structure are the same_
    - **** _Write Initialized Statement (success)_
    - **** _Present AU UI to learner (with results of checks)_
      - **** _OK/Failed list_
    - ****
6. **6.**** Action: Exit AU  (Button)**
  -
    - **** _Write AU specific State API Document (state Id = AUtest, Registration, ActivityId, Actor)_
    - **** _Write Terminated Statement (Success)_
    - **** _Return To LMS (Use Return URL if provided or Close The AU window)_
  - **oo** _Result: LaunchConsole (LMS)_
    - **** _Verify No Satisfied Statement_
    - **** _Verify Abandon Statement not issued for second session_
      - **** _After a reasonable period of time_



**\_Disclaimers/Limits\_**

Because compliance cannot be verified – it does not mean that an LMS (or AU) is not cmi5 conformant.

Test suite AU failure to execute due to software/environment conflicts…

**&quot;**** Reasonable Time&quot; set by TestSuite parameters****.  (Procedure will specify)**

Rationale: How long a learner user would expect to wait for LMS corrective action due to AU failure - up to 3 seconds