Overview

Executive Summary

SCORM is a technical standard developed by Advanced Distributed Learning Initiative (ADL) over 16 years ago that governs how online learning content and Learning Management Systems (LMSs) communicate with each other.  It is the mature de facto industry standard for e-learning interoperability the pre-dates mobile learning and IOT.

cmi5 is a new specification that was co-developed by ADL and the Aviation Industry Computer-Based Training Committee (AICC).  This new specification defines how &quot;LMSs launch content&quot; using the Experience API (xAPI) as the content-to-LMS communication layer.  cmi5 builds upon the lessons learned from AICC and SCORM specifications, address the limitations of each, and adds new capabilities.  cmi5 uses xAPI which was designed with both traditional and non-traditional learning methods (Social, Mobile, Simulations, VR etc.) in mind.  cmi5&#39;s use of xAPI enables the development of interoperable features well beyond the traditional LMS model.  cmi5 is a key component of an xAPI based learning ecosystem and an excellent starting point for organizations that wish to adopt xAPI.

cmi5 provides the following functionality that SCORM does not:

- **Richer Data Collection.** Record any data you want (and get it back!)- SCORM is limited to a &quot;list&quot; of data collected.  cmi5 is open-ended on the data you can collect.
- **Share Data more easily –** cmi5 uses a web service and data structure that allows easy integration with other systems/applications.
- **Distributed Content –** cmi5 content can reside anywhere, it allows for content as a service.
- **Elimination of &quot;Pop-up&quot; Windows -** eliminate pop-up blocker headaches)
- **Mobile app launch support –** cmi5 content does not require a browser.  Content could be a mobile app.



SCORM vs. cmi5 Comparison for L&amp;D Professionals

The following table provides a high level comparison of SCORM to cmi5 for learning &amp; development professionals who develop/deliver SCORM content.

| **Feature** | **SCORM** | **cmi5** | **Description** |
| --- | --- | --- | --- |
| Track &quot;anything&quot; | No | Yes | SCORM is constrained to a defined set of data elements.cmi5 allows you to define your own data elements in addition to predefined elements |
| Mobile Friendly | No | Yes | A mobile app cannot be tracked with SCORM, but can with cmi5. |
| Host content anywhere | No | Yes | All SCORM content must reside in the LMS, cmi5 has no such restrictions (content can be located anywhere). |
| Can you get your data? | No | Yes | Most LMSs do not expose all of the data collected with SCORM.With cmi5, you can access to all the data in standard way.You can make your own report writers. |
| Offline Friendly | No | Yes | SCORM requires a continuous connection to a LMS and cmi5 does not. It is therefore possible to design offline cmi5 content. |
| Extensibility | No | Yes | With cmi5, you can collect any data you want from your learning content.Your LMS will use an LRS to support cmi5.  With an LRS you can build a learning ecosystem beyond the LMS, easily connecting to other systems. |



SCORM vs. cmi5 Detailed Comparison

The following is a side-by-side comparison of SCORM to cmi5 at a detailed feature level.

| **Feature** | **SCORM** | **cmi5** | **Comments** |
| --- | --- | --- | --- |
| Content Package | YES | YES |
- SCORM has a package containing local content with an XML manifest that details course structure and all resources.
- cmi5 has an XML course structure that can reference remote or local content.
- Both have a ZIP file for transferring content (locally).
 |
| Objectives | YES | YES | SCORM has Objectives Metadata that can be used for sequencing logic (called &quot;simple sequencing&quot;).cmi5 has objective metadata that does not affect course behavior.   |
| Remediation | YES | NO | With SCORM remediation can be implemented by &quot;simple sequencing&quot; logic rules.cmi5 has no remediation rules.  Remediation is content and LMS vendor specific. |
| Prerequisites | Yes | No | With SCORM,  prerequisites can be implemented by &quot;simple sequencing&quot; logic rules.cmi5 has the notion of &quot;MoveOn&quot; criteria for completion of individual AU or groups of AU. |
| Content Launch | Yes | Yes | SCORM uses as JavaScript parent/opener with JavaScript communication object/API provided by the LMS. The LMS determines how the content is redirected/launched to (pop up window, iframe, re-direct). The Content must discover the object/API.cmi5 uses a lLaunch URL with parameters for Web services communication. The course structure settings determine windowing (&quot;own window&quot; or &quot;any window&quot;) used by the LMS to launch the content. The content uses query string parameters to discover thexAPI endpointfor recording data. |
| Communication Interface | Yes | Yes | SCORM uses a LMS-provided JavaScript runtime communication object/API that the content discovers and makes calls and receivesresponses..cmi5 uses a RESTfulRestfulwWeb sService (xAPI) that the content uses to send requests/receive responses with JSON data structures. |
| Course Metadata | Yes | Yes | SCORM has IMS manifest that uses the LOM metadata specification to describe content (SCO&#39;s).cmi5 has a Activity Definition, State API, cCourse sStructure file with defined content (AU) metadata and is extensible for content vendor-specific metadata. |
| Additional Authorization Protocols | No | Yes | All communication with JavaScript made injection very easy. Use of tokens and fetch URL is more secure. |
| Content Defined Data | No | Yes | SCORM data collection is restricted to No fields beyond those defined in data elements defined in the SCORM Data Model. With cmi5,there is a smaller set of defined data elements than SCORM and is highly extensible through the uUse of xAPI allows any data to be tracked.  These Statements would be cmi5-allowed. |
| Browser-less Capability | No | Yes | For all practical purposes, SCORM is dependent on browser delivery due to the use of JavaScript API/object for communication.  - Technically not possible. cmi5 uses a RESTful web service(- Use of xAPI)and allowsuse a a JSON data format,  and HTTP, neither of which rely on a browser. |
| Distributed Content | No | Yes | With All SCORM all content is required  needed to be located in the package and typic. With cmi5, no such restrictions. |
| Flexible Technology Stack | No | Yes | SCORM required JavaScript and XML. cmi5 only relies on HTTP, which would be hard to replace. |
| Data Access | No | Yes | In SCORM, the only specification protocol for returning data was available at Run-Time for the current user within current SCO only.  Access to data required access to the Database (which is outside the scope of SCORM.cmi5 uses xAPI which has querying (GET Requests) built-in to allow return of data.  LRSs cannot be write-only. All elements of data are exposed in a defined manner.). |
| Data Readability | No | Yes | Could not read SCORM data directly, reliance on Database. cmi5 – the xAPI based JSON / Document structure allows for common definition. |
| Data Portability | No | Yes | SCORM data did not allow for easy import/export.With cmi5 its (xAPI based) JSON structure allows for easy portability across known/popular database architectures and exported to other systems |
| Scalable Data Size | No | Yes | SCORM had a notion of controlling the size of data fields. cmi5 does not proscribe data size. |
| Centralized Content | No | Yes | SCORM didn&#39;t allow content to be distributed, much less allow it to be centralized.Cmi5 enables the notion of having a course in one location and accessed through multiple users and even through multiple authentication/authorizations. |
| Offline/Intermittent Play (Groundwork from Browserless Feature) | No | Yes | SCORM could only work offline if a custom player was used.  Content couldn&#39;t adjust to make this happen.cmi5 content can make an adjustment to work offline. |
| Instructor/Student &quot;Real-time&quot; Interactions | No | Yes | SCORM Instructors and Learners would be tracked completely separately with no means of data sharingCmi5 does not have specific feature for this, but use of xAPI allows for modular approaches that could enable sharing of information from the LRS.  |
| Flexible Content Types | No | Yes | SCORM classifications of content were &quot;SCO&quot; and &quot;asset&quot;xAPI allows for many activity types, which could allow (cmi5 doesn&#39;t implement this) specific behaviors for defined content types. |