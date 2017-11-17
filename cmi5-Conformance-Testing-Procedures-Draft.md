## cmi5 Conformance Testing Procedures Draft

### Draft as of Nov 10, 2017

***



**LMS**

- (TestSuite) Create Test Course Structure(s)
  - Multiple course structures
    - ZIP Package vs XML only
    - Mix of Relative and Fully Qualified URLS
    - One for size test 1000 + AU&#39;s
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

***

### Small Test Course for LMS Testing

Total AU&#39;s 5

Total Blocks 1

**Block0 ?**

**Block1**

AU1

- launchMethod=&quot;OwnWindow&quot;
- masteryScore=&quot;0.8501&quot;
- moveOn=&quot;Passed&quot;
- &lt;url&gt;
- &lt;launchParameters&gt;
- &lt;entitlementKey&gt;

AU2

- launchMethod=&quot;OwnWindow&quot;
- moveOn=&quot; Completed &quot;
- &lt;url&gt;
- &lt;launchParameters&gt;
- &lt;entitlementKey&gt;

AU3

- launchMethod=&quot;OwnWindow&quot;
- masteryScore=&quot;0.8501&quot;
- moveOn=&quot;CompletedAndPassed &quot;
- &lt;url&gt;
- &lt;launchParameters&gt;
- &lt;entitlementKey&gt;

AU4

- launchMethod=&quot;OwnWindow&quot;
- masteryScore=&quot;0.8501&quot;
- moveOn=&quot;CompletedOrPassed &quot;
- &lt;url&gt;
- &lt;launchParameters&gt;
- &lt;entitlementKey&gt;

AU5

- launchMethod=&quot;OwnWindow&quot;
- moveOn=&quot;NotApplicable&quot;
- &lt;url&gt;
- &lt;launchParameters&gt;
- &lt;entitlementKey&gt;
