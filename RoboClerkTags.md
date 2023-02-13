# Working With RoboClerk Tags

To indicate where in the templates information should be inserted by RoboClerk, RoboClerk tags are used. There are two types of tags, inline and block. Inline RoboClerk tags are indicated with `@@` and can be used to insert data inline while block tags are indicated with `@@@` and are typically used to insert large blocks of information. 

## Inline Tags

Examples of the use of inline tags in a asciidoc document:
```
## Demonstration
This is a demo of inline tags.
This next tag @@Config:SoftwareName()@@ will be replaced by the name of the software.  
This one by the version: @@Config:SoftwareVersion()@@
To trace a system requirement to the text, use a trace tag: @@Trace:SystemRequirement(id=12345)@@  
```
After running RoboClerk with "RoboClerk" as the SoftwareName and "0.1" as the SoftwareVersion the following output is produced:
```
## Demonstration
This is a demo of inline tags.
This next tag RoboClerk will be replaced by the name of the software. 
This one by the version: 0.1  
To trace a system requirement to the text, use a trace tag:
```
An inline tag consists of a number of elements `@@<SOURCE>:<ENTITY ID>(<PARAMETERS>)@@`.

* `<SOURCE>` indicates to RoboClerk where the data for this tag should be retrieved. 
* `<ENTITY ID>` is the identifier that RoboClerk uses to determine what data should replace the tag in the output document.
* `<PARAMETER>` is a comma separated list of parameters which can be empty. An example is @@SLMS:SoftwareRequirement(ItemId=1234)@@. This will match the software requirement with identifier 1234.


## Block Tags

Example of the use of a block tag in a asciidoc document:
```
# Manual Tests
@@@SLMS:SoftwareSystemTest(testCaseID=12345)
This is where the manual system level tests will be placed. 
@@@
```
After running RoboClerk the following output is produced:
```
# Manual Tests
+-------------------------+---------------------------------------------------------------------------+
| **Test Case ID:**       | [12345](https://example.slms.com/12345)
+-------------------------+---------------------------------------------------------------------------+
| **Test Case Revision:** | 004a
+-------------------------+---------------------------------------------------------------------------+
| **Parent ID:**          | [12344](https://example.slms.com/12344)
+-------------------------+---------------------------------------------------------------------------+
| **Title:**              |  Example title of a manual test case
+-------------------------+---------------------------------------------------------------------------+

+----------+--------------------+----------------------------------+---------------------+-----------------+
| **Step** | **Action**         | **Expected Result**              | **Actual Result**   | **Test Status** |
+----------+--------------------+----------------------------------+---------------------+-----------------+
| 1        | perform step 1     |                                  |                     |                 |
+----------+--------------------+----------------------------------+---------------------+-----------------+
| 2        | perform step 2     | the expected result              |                     |                 |
+----------+--------------------+----------------------------------+---------------------+-----------------+
```
The block tag has the same elements as the inline tag:
```
@@@<SOURCE>:<ENTITY ID>(<PARAMETERS>)
<OPTIONAL TEXT>
@@@
```

## Supported Sources

The following sources are currently supported by RoboClerk. Note that for some sources, using an inline tag can produce strange results because the contents of the tag are incorporated in the output text in-line. Inserting, for example, a complex table like a requirement using an inline tag will probably not result in valid asciidoc if there is test around the tag. 

* `Config` - RoboClerk looks in the project configuration file for the tag and pulls the text that will replace the tag from there. Here the `<ENTITY ID>` is the name of the configuration entry.
* `Trace` - RoboClerk interprets that inline tag as a trace link. The `<ENTITY ID>` for trace tags is the identifier of the type of entity that is being traced from (e.g. SWR for a software requirement). To indicate what precise item is traced, provide the `ID` as a parameter. 
* `Ref` - This is a document reference. Here the `<ENTITY ID>` is the identifier of the document. Documents are defined in the project configuration file. If, instead of the complete reference document title, one wants to refer to the abbreviation only, set parameter `SHORT` to `true`.
* `SLMS` - This is any information that is expected to be supplied by the Software Lifecycle Management System, the source of truth. `<ENTITY ID>` here refers to the identifier of the truth entity we are pulling from the SLMS. The truth entities are configured in the project configuration file. These truth entities can be referred to by their identifier, their abbreviation or their name. Examples could be `SWR` for software requirements or `SoftwareSystemTest` for all software system tests. The current list of entities that the SLMS supports are:
    * SystemRequirement - with the following parameters for filtering: `requirementID, requirementState, requirementRevision, requirementCategory`
    * SoftwareRequirement - with the following parameters for filtering: `requirementID, requirementState, requirementRevision, requirementCategory`
    * SoftwareSystemTest - with the following parameters for filtering: `testCaseID, testCaseState, testCaseRevision, testCaseAutomated`
    * SoftwareUnitTest - TBD
    * Risk - TBD
    * Anomaly - with the following parameters for filtering: `anomalyID, anomalyState, anomalyRevision, anomalyPriority`
* `Comment` - This is a tag that allows you to provide comments in template documents. This is handy to help people fill out the information in the templates that is not generated by RoboClerk. Everything in a comment tag will be removed form the final document.
* `Post` - This is a tag that indicates that a certain action or content needs to be generated in post processing. asciidoc, while very powerful for such a simple markup language, does have a number of limitations that need to be resolved in post processing. RoboClerk inserts a string in the output that can be picked up by post processing software. E.g. `@@Post:TOC()@@` inserts a placeholder for a Table of Contents into the document. The supported post processing actions are:
    * `TOC` - Indicates the location where post processing scripts should insert a Table of Contents.
    * `REMOVEPARAGRAPH` - Indicates a paragraph that should be removed in post processing. 
    * `PAGEBREAK` - Indicates a location where a pagebreak should be inserted.  