
### Individual AU Test (Simple)

Scope:

- Simple Launch (Initial and re-entrant)

Setup:

- Course Structure
- Fully qualified URL to content
- LaunchData= AU specific parameters
- Moveon=Completed

Procedure:

1. Add setup data – import course Structure
2. Register Learner in course, etc.
3. **Action: Launch AU**
      * _Result: LaunchConsole (LMS)_
           * Launched Statement Issued
           * Write State API Document LMS.launchdata
           * Redirect Browser to AU URL +cmi5 Query string
      * _Result: AU_
           * Parse Query String_
           * Call Fetch URL – Retrieve Authentication Token
           * Call Fetch URL 2nd Time to verify Error Issued
           * Read State API Document LMS.launchdata (verify structure)
           * Verify Launch Data Parameters from course structure are the same_
           * Write Initialized Statement (success)
           * Present AU UI to learner (with results of checks)
           * OK/Failed list
4. **Action: Exit AU  (Button)**
      * Write AU specific State API Document (state Id = AUtest, Registration, ActivityId, Actor)_
      * Write Terminated Statement (Success)_
      * Return To LMS (Use Return URL if provided or Close The AU window)
5. **Action: (re) Launch AU**
      * _Result: LaunchConsole (LMS)_
           * Launched Statement Issued
           * Write State API Document LMS.launchdata
           * Redirect Browser to AU URL +cmi5 Query string
      * _Result: AU_
           * Parse Query String
           * Call Fetch URL – Retrieve Authentication Token
           * Read State API Document LMS.launchdata (verify structure)
      * Verify Launch Data Parameters from course structure are the same
           * Write Initialized Statement (success)
           * Read AU-Specific State API Document. (Verify contents same)
           * Present AU UI to learner (with results of checks)
      * OK/Failed list
      * Previous Statements
6. **Action: Send &quot;Completed&quot; (Button)**
      * _Result: AU_
           * Write Completed Statement (Success)
7. **Action: Exit AU  (Button)**
      * _Result: AU_
           * Write Terminated Statement (Success)
           * Return To LMS (Use Return URL if provided or Close The AU window)
      * _Result: LaunchConsole (LMS)_
           * Satisfied Statement Issued – At Course Level
           * Verify Abandon Statement not issued for each session
           * After a reasonable period of time

### Individual AU Test (One Entrance - Passed)

Scope:

- Simple Launch (One Entrance - Passed)

Setup:

- Course Structure
- Fully qualified URL to content
- LaunchData= AU specific parameters
- Moveon=Passed

Procedure:

1. **Add setup data – import course Structure**
2. **Register Learner in course, etc.**
3. **Action: Launch AU**
      * _Result: LaunchConsole (LMS)_
           * _Launched Statement Issued_
           * _Write State API Document LMS.launchdata_
           * _Redirect Browser to AU URL +cmi5 Query string_
      * _Result: AU_
      * _Parse Query String_
      * _Call Fetch URL – Retrieve Authentication Token_
           * _Call Fetch URL 2nd Time to verify Error Issued_
      * _Read State API Document LMS.launchdata (verify structure)_
           * _Verify Launch Data Parameters from course structure are the same_
      * _Write Initialized Statement (success)_
      * _Present AU UI to learner (with results of checks)_
           * _OK/Failed list_
4. **Action: Send &quot;Pass&quot; (Button)**
      * _Result: AU_
           * _Write Passed Statement (Success)_
5. **Action: Exit AU  (Button)**
      * _Write AU specific State API Document (state Id = AUtest, Registration, ActivityId, Actor)_
      * _Write Terminated Statement (Success)_
      * _Return To LMS (Use Return URL if provided or Close The AU window)_
      * _Result: LaunchConsole (LMS)_
           * _Satisfied Statement Issued – At Course Level_
           * _Verify Abandon Statement not issued for each session_
           * _After a reasonable period of time_

### Individual AU Test (Abandoned – AU crash After Launch)

Scope:

- Simple Launch (Abandoned – AU crash After Launch)

Setup:

- Course Structure
- Fully qualified URL to content
- LaunchData= AU specific parameters
- Moveon=Completed

Procedure:

1. **Add setup data – import course Structure**
2. **Register Learner in course, etc.**
3. **Action: Launch AU**
      * _Result: LaunchConsole (LMS)_
           * Launched Statement Issued
           * Write State API Document LMS.launchdata
           * Redirect Browser to AU URL +cmi5 Query string
      * _Result: AU_
           * Parse Query String
           * Call Fetch URL – Retrieve Authentication Token
           * Call Fetch URL 2nd Time to verify Error Issued
      * _Read State API Document LMS.launchdata (verify structure)
           * Verify Launch Data Parameters from course structure are the same
           * Write Initialized Statement (success)
      * _Present AU UI to learner (with results of checks)
           * _OK/Failed list_
4. **Action: Close AU (Abnormally Exit)**
5. **Action: Re-Launch AU (new session)**
      * _Result: LaunchConsole (LMS)
           * Abandoned Statement Issued
           * Launched Statement Issued
           * Write State API Document LMS.launchdata
           * Redirect Browser to AU URL +cmi5 Query string
      * _Result: AU_
           * Parse Query String_
           * Call Fetch URL – Retrieve Authentication Token
           * Call Fetch URL 2 __nd__ Time to verify Error Issued
           * Read State API Document LMS.launchdata (verify structure)
           * Verify Launch Data Parameters from course structure are the same
      * Write Initialized Statement (success)
      * Present AU UI to learner (with results of checks)
           * OK/Failed list
6. **Action: Exit AU  (Button)**
      * Write AU specific State API Document (state Id = AUtest, Registration, ActivityId, Actor)
      * Write Terminated Statement (Success)
      * Return To LMS (Use Return URL if provided or Close The AU window)
      * Result: LaunchConsole (LMS)
           * Verify No Satisfied Statement_
           * Verify Abandon Statement not issued for second session
           * After a reasonable period of time

### Individual AU Test (2 AU Course - Abandoned)

Scope:

- Simple Launch (abandoned)

Setup:

- Course Structure – 2 AUs
- Fully qualified URL to content
- LaunchData= AU specific parameters
- Moveon=Completed, Completed

Procedure:

1. **Add setup data – import course Structure**
2. **Register Learner in course, etc.**
3. **Action: Launch AU 1**
      * _Result: LaunchConsole (LMS)_
           * Launched Statement Issued
           * Write State API Document LMS.launchdata
           * Redirect Browser to AU URL +cmi5 Query string
      * _Result: AU_
           * Parse Query String_
           * Call Fetch URL – Retrieve Authentication Token
           * Call Fetch URL 2 __nd__ Time to verify Error Issued
           * Read State API Document LMS.launchdata (verify structure)
           * Verify Launch Data Parameters from course structure are the same
           * Write Initialized Statement (success)
      * Present AU UI to learner (with results of checks)
           * OK/Failed list
4. **Action: Close AU 1 (Abnormally Exit)**
5. **Action: Launch AU2 (new session)**
      * _Result: LaunchConsole (LMS)_
           * Abandoned Statement Issued (for AU1 session)_
           * Launched Statement Issued (AU2 Session)_
           * Write State API Document LMS.launchdata_
           * Redirect Browser to AU URL +cmi5 Query string_
      * _Result: AU_
           * Parse Query String
           * Call Fetch URL – Retrieve Authentication Token
           * Call Fetch URL 2 __nd__ Time to verify Error Issued
           * Read State API Document LMS.launchdata (verify structure)
           * Verify Launch Data Parameters from course structure are the same
           * Write Initialized Statement (success)
      * Present AU UI to learner (with results of checks)
           * OK/Failed list
6. **Action: Exit AU (Button)**
      * WWrite AU specific State API Document (state Id = AUtest, Registration, ActivityId, Actor)
      * Write Terminated Statement (Success)
      * Return To LMS (Use Return URL if provided or Close The AU window)
      * _Result: LaunchConsole (LMS)
           * Verify No Satisfied Statement
           * Verify Abandon Statement not issued for second session
           * _After a reasonable period of time_

# Individual AU Test (Terminate – Then write more)

Scope:



Setup:

- Course Structure (1 AU)
- Fully qualified URL to content
- LaunchData= AU specific parameters
- Moveon=Completed

Procedure:

1. **Add setup data – import course Structure**
2. **Register Learner in course, etc.**
3. **Action: Launch AU**
     * _Result: LaunchConsole (LMS)_
          * Launched Statement Issued
          * Write State API Document LMS.launchdata
          * Redirect Browser to AU URL +cmi5 Query string
     * _Result: AU_
          * Parse Query String
          * Call Fetch URL – Retrieve Authentication Token
           * Call Fetch URL 2nd Time to verify Error Issued
     * Read State API Document LMS.launchdata (verify structure)
     * Verify Launch Data Parameters from course structure are the same
     * Write Initialized Statement (success)
     * Present AU UI to learner (with results of checks)
     * OK/Failed list
4. **Action: AU Terminate Button (Issue Terminate)**
     * _Result: AU_
          * Issue Terminate Statement
          * Then – Issue Completed Statement (after reasonable time – as defined in setup)
5. **Action: Re-Launch AU (new session**
     * Result: LaunchConsole (LMS)
          * Abandoned Statement Issued
          * Launched Statement Issued
          * Write State API Document LMS.launchdata
          * Redirect Browser to AU URL +cmi5 Query string
     * _Result: AU_
          * Parse Query String
          * Call Fetch URL – Retrieve Authentication Token
          * Call Fetch URL 2nd Time to verify Error Issued
          * Read State API Document LMS.launchdata (verify structure)
          * Verify Launch Data Parameters from course structure are the same
          * Write Initialized Statement (success)
          * Present AU UI to learner (with results of checks)
          * OK/Failed list
6. **Action: Exit AU  (Button)**
     * Write AU specific State API Document (state Id = AUtest, Registration, ActivityId, Actor)
     * Write Terminated Statement (Success)
     * Return To LMS (Use Return URL if provided or Close The AU window)
     * Result: LaunchConsole (LMS)
          * Verify No Satisfied Statement
          * Verify Abandon Statement not issued for second session
          * After a reasonable period of time



*Disclaimers/Limits**

Because compliance cannot be verified – it does not mean that an LMS (or AU) is not cmi5 conformant.

Test suite AU failure to execute due to software/environment conflicts…

**&quot;Reasonable Time&quot; set by TestSuite parameters. Procedure will specify)**

Rationale: How long a learner user would expect to wait for LMS corrective action due to AU failure - up to 3 seconds