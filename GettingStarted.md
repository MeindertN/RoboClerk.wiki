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

For windows this is simple, use the provided setup utility to install the software. Since the software itself does not change windows in any way, it is possible to build the software from source and publish it to a directory. As the software is written in .NET Core, there is a good chance that this second approach would work for Linux as well but this has not been tested. Please post an issue if you confirm RoboClerk works on Linux.

## Configure RoboClerk

There are two configuration files in RoboClerk, one general one named "RoboClerk.toml" and a project specific one named "projectConfig.toml". 
First, edit the general project file to indicate what data source plugins should be loaded, indicate the directories where plugins are located, the output directory where the output files will be placed and the logging level.
Second, edit the project specific file. This file contains a list of documents, not every document will apply to every project. Select those documents that you want RoboClerk to generate and fill in the title, the abbreviation and the filesystem location of the template. If the title location is empty, RoboClerk will ignore that particular document. If you provide a title without providing a filesystem location for the template, that document will be known to RoboClerk but will be treated as "missing".
Some organizations use names different than ISO 62304 for certain important entities (e.g. System Requirement, Software Requirement, etc.). RoboClerk needs to know about these differences in order to provide output that is understandable in the project context. 
Not every organization wants to organize their traceability in the same way. RoboClerk's traceability is highly configurable as long as the two sources of truth are the system and software level requirements, i.e. those two entities are at the source of all trace in the project. The configuration file contains an explanation of how to set up the trace config.
The final items in the project configuration file is the ConfigValues table.

WORK IN PROGRESS, CHECK BACK LATER