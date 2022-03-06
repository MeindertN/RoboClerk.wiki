# Getting Started

To use RoboClerk the following steps should be taken:
* Install RoboClerk
* Configure RoboClerk
* Configure Plugins
* Edit template documents and check them into source control with the project source code
* Run RoboClerk (could be set up to run automatically with certain builds)
* The result markdown files are available after the run (markdown files can easily be made available via web interface)
* Convert the markdown files into other formats for sharing and collaboration

## Installing RoboClerk

RoboClerk is written in .NET 6 and is fully cross platform. When building it from source, there is a build configuration ReleasePublish that will create a `publish` directory just below the project directory into which the RoboClerk application and plugins will be published. In order to run the application the .NET runtime needs to be installed. See [here](https://dotnet.microsoft.com/en-us/download) for instructions. The application can call post processing tools. Some examples of python scripts that I use for post-processing are provided in the source repository.     

## Configuring RoboClerk

There are two configuration files in RoboClerk, one general one named "RoboClerk.toml" and a project specific one named "projectConfig.toml". 
First, edit the general project file to indicate what data source plugins should be loaded, indicate the directories where plugins are located, the output directory where the output files will be placed and the logging level.
Second, edit the project specific file. This file must contain a list of all documents that RoboClerk needs to know about. Instructions are in the example project configuration file. 
Some organizations use names different than ISO 62304 for certain important entities (e.g. System Requirement, Software Requirement, etc.). RoboClerk needs to know about these differences in order to provide output that is understandable in the project context. 
Not every organization wants to organize their traceability in the same way. RoboClerk's traceability is highly configurable as long as the two sources of truth are the system and software level requirements, i.e. those two entities are at the source of all trace in the project. The configuration file contains an explanation of how to set up the trace config.
The final item in the project configuration file is the ConfigValues table. This table contains sets of values that can be substituted across the documentation. Using this mechanism, it is possible to create templates that are quickly customizable for different projects. For example, one of the values could be SoftwareName, this would substitute the SoftwareName tag across all templates with the value provided in this configuration file. Changing the name of the software in the documents now could occur in moments instead of through a search and replace process.

## Configuring Plugins

The plugin mechanism is how RoboClerk retrieves the information that it includes in the document templates. Each plugin has its own configuration file. Look in the "Configuration" subdirectory of the plugins directory to find the configuration files. Generally, only the plugins that have been selected as active in the RoboClerk configuration file should have their configurations edited. Use the comments in the configuration files of the individual plugins to understand how to make the edits.

## Edit The Templates

The templates form the basis on which RoboClerk builds the medical device documentation. If some documents are re-used across projects with only minor changes, you should consider making a set of master templates that can be shared among projects. This is pretty common with larger documents that describe the SDLC, configuration management and risk management approach followed in the project. 
Once you have your set of master templates, create a copy of the templates for your specific project and check them in to source control, ideally with the source code of the project. The templates are where you will create those parts of your documents that contain content that will not be automatically generated. Since the generated content for the documentation is in markdown format, it makes sense to use markdown to create the rest of your document as well. The markdown produced by RoboClerk can be processed in any way you want to achieve the desired output format. A great option to consider would be using [Pandoc](http://www.pandoc.org), in that case you can use all the markdown extensions that Pandoc supports.

### Working With RoboClerk Tags

To indicate where in the templates information should be inserted by RoboClerk, RoboClerk tags are used. There are two types of tags, inline and block. Inline RoboClerk tags are indicated with `@@` and can be used to insert data inline while block tags are indicated with `@@@` and are typically used to insert large blocks of information. 

#### Inline Tags

Examples of the use of inline tags in a markdown document:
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
An inline tag consists of a number of elements `@@<SOURCE>:<ENTITY ID>(<PARAMETER>)@@`.

* `<SOURCE>` indicates to RoboClerk where the data for this tag should be retrieved. 
* `<ENTITY ID>` is the identifier that RoboClerk uses to determine what data should replace the tag in the output document.
* `<PARAMETER>` is a comma separated list of parameters


#### Block Tags

Example of the use of a block tag in a markdown document:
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

#### Supported Sources

The following sources are currently supported by RoboClerk. Note that for some sources, using an inline tag can produce strange results because the contents of the tag are incorporated in the output text in-line. Inserting, for example, a complex table like a requirement using an inline tag will probably not result in valid markdown if there is test around the tag. 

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
* `Post` - This is a tag that indicates that a certain action or content needs to be generated in post processing. Markdown, while very powerful for such a simple markup language, does have a number of limitations that need to be resolved in post processing. RoboClerk inserts a string in the output that can be picked up by post processing software. E.g. `@@Post:TOC()@@` inserts a placeholder for a Table of Contents into the document. The supported post processing actions are:
    * `TOC` - Indicates the location where post processing scripts should insert a Table of Contents.
    * `REMOVEPARAGRAPH` - Indicates a paragraph that should be removed in post processing. 
    * `PAGEBREAK` - Indicates a location where a pagebreak should be inserted.  



WORK IN PROGRESS, CHECK BACK LATER