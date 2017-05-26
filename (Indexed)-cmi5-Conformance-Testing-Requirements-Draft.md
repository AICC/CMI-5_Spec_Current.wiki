Structure

**Prerequisite xAPI Test (LMS/LRS)**

**Testing Scenarios (AU and LMS)**

 Test Scenario #1 – xxx

- Prerequisites
- Spec Requirements
- Procedure/Steps
  - When this is done, this happens, this is verified

**Testing Requirements List (AU and LMS)**

- Indexed
- Referenced by test scenarios
- External References to xAPI Testing Document

**Testing Requirements Document**

**1.0 Overview**

**1.1 Scope**

**2.0 References**

**3.0 Definitions**

* **cmi5\_3.0\_1**  Internationalized Resource Identifier (IRI): All id&#39;s must conform to RFC 3987

* **cmi5\_3.0\_2**  Learning Management System (LMS): Must be xAPI conformant (must pass ADL LRS conformance tests.)

* **cmi5\_3.0\_3**  Learning Management System (LMS): LRS must be integrated with LRS  _(comment – may be indirectly tested)_

3.1 Abbreviations and Acronyms

4.0 Conformance

4.1 Assignable Unit (AU)

4.2 Learning Management Systems (LMS)

* **cmi5\_4.2\_1**  Learning Management System (LMS): The LMS MUST be able to retrieve all Resource data (from the Statement API, etc, including attachments and extensions) about another distinct user across multiple sessions for that user.

4.3 Optional JSON Values

* **cmi5\_4.3\_1**  Learning Management System (LMS): The LMS MUST be able to retrieve all Resource data (from the Statement API, etc, including attachments and extensions) about another distinct user across multiple sessions for that user.

4.4 Courses

5.0 Conceptual Model: Informative

6.0 LMS Requirements

6.1 Course Structures

6.2 LMS State API Requirements

6.3 LMS Statement API Requirements

7.0 AU Requirements

7.1 AU Statement API Requirements

7.1.1 First Statement API Call

7.1.2 Last Statement Call

7.1.3 Types of Statements

8.0 Content Launch Mechanisms

8.1 Launch Method

8.2 Authorization Token Fetch URL

8.2.1 Overview

8.2.2 Definition: auth-token

8.2.3 Errors

8.2.3.1 Duplicate call to fetch URL

8.2.3.2 Error Values

8.3 Other Launch Environments

9.0 xAPI Statement Data Model

9.1 Statement ID

9.2 Actor

9.3 Verbs

9.3.1 Launched

9.3.2 Initialized

9.3.3 Completed

9.3.4 Passed

9.3.5 Failed

9.3.6 Abandoned

9.3.7 Waived

9.3.8 Terminated

9.3.9 Satisfied

9.4 Object

9.5 Result

9.5.1 Score

9.5.2 Success

9.5.3 Completion

9.5.4 Duration

9.5.4.1 AU statements that include duration

9.5.4.2 LMS statements that include duration

9.5.5 Extensions

9.5.5.1 progress

9.5.5.2 reason

9.6 Context

9.6.1 Registration

9.6.2 ContextActivities

9.6.2.1 cmi5 Category Activity

9.6.2.2 moveOn Category Activity

9.6.2.3 Publisher ID Grouping Activity

9.6.3 Extensions

9.6.3.1 session ID

9.6.3.2 masteryScore

9.6.3.3 launchMode

9.6.3.4 launchURL

9.6.3.5 publisherId

9.6.3.6 moveOn

9.6.3.7 launchParameters

9.7 Timestamp

10.0 xAPI State Data Model

11.0 xAPI Agent Profile Data Model

11.1 languagePreference

11.2 audioPreference

12.0 xAPI Activity Profile Data Model

13.0 Course Structure Data Requirements

13.1 Course Structure Data Model

13.1.1 Course Level Metadata

13.1.2 Block Metadata

13.1.3 Objective Metadata

13.1.4 AU Metadata

13.1.5 Vendor Specific Metadata (Extensions)

13.2 Course Structure XSD

14.0 Course Package

14.1 Course Packages in ZIP Format

14.2 Course Structure XML Without a ZIP File Package