# Getting Started

To use RoboClerk the following steps should be taken:
* Create RoboClerk Docker Container
* Create RoboClerk directory structure and check into repo
* Configure RoboClerk
* Configure Plugins
* Edit item templates for your organization
* Edit template documents and check them into source control with the project source code
* Run RoboClerk (could be set up to run automatically with certain builds)
* The result asciidoc files are available after the run (asciidoc files can easily be made available via web interface)
* Convert the asciidoc files into other formats for sharing and collaboration

## Create RoboClerk Docker container

RoboClerk is written in .NET6 and is fully cross platform. The easiest way to build the software is using Visual Studio (Community). Open the solution file and build the entire solution in build configuration "ReleasePublish" that will create a `publish` directory just below the project directory into which the RoboClerk application and plugins will be published. In order to run the application standalone the .NET runtime needs to be installed. See [here](https://dotnet.microsoft.com/en-us/download) for instructions. The easiest, and best way to run RoboClerk is inside a docker container. A docker file is included in the repo. To create the docker container run the following docker command in the directory where the DockerFile is located:

`docker build -t roboclerk .`

To run RoboClerk from the container use the following command:

`docker run -a stdout -a stderr -v "<ROOT ROBOCLERK DIRECTORY>":/mnt --rm roboclerk dotnet /home/RoboClerk/RoboClerk.dll -c /mnt/Roboclerk_input/RoboClerkConfig/RoboClerk.toml -p /mnt/Roboclerk_input/RoboClerkConfig/projectConfig.toml`

Note that this assumes a standard RoboClerk directory layout as described further down in this document. The -c commandline option points RoboClerk to the general configuration file and the -p commandline option points RoboClerk to the project configuration file.

## RoboClerk Directory Structure

After building RoboClerk, the default directory structure can be found in the build directory. 

`<BASE REPO DIR>/RoboClerk/RoboClerk/bin/<BUILD CONFIG>/net6.0`

The default directory structure is as follows:

![Directory structure](images/directories.drawio.png)

Through the configuration file, this directory structure can be changed but to keep things simple and to facilitate running RoboClerk in a Docker container, ensuring that these directories exist and are mounted inside the container is important. 

It is recommended to check the directories shown above into a repo. The best place to put these directories depends on the project and the way the source code of the medical device is managed. One solution that seems to work well and provides a lot of flexibility is to create a separate repo for the documentation and add the main source code project repo as a [submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules). In this way documentation can still be linked to a particular version of the source code but changes to the documentation do not result in a changed source code repo. 

## Configuring RoboClerk

There are two configuration files in RoboClerk, one general one named "RoboClerk.toml" and a project specific one named "projectConfig.toml". Both configuration files have extensive comments in them to explain the various items. Below we will do a high level walk-through of the different options that need to be configured. 

### General Configuration File

Edit the general project file to indicate what data source plugins should be loaded. The following options are available:

* AzureDevOpsSLMSPlugin - a plugin that interfaces with the Azure DevOps SLMS
* RedmineSLMSPlugin - a plugin that interfaces with the Redmine SLMS
* DependenciesFilePlugin - a plugin that extracts dependencies from a text file produced during the build process
* UnitTestFNPlugin - a plugin that extract unit test documentation from the test function name in the source code. Note that the test function names need to follow a configurable pattern.
* AnnotatedUnitTestPlugin - a plugin that reads the unit test documentation from source code where unit test documentation is provided through a function annotation.

More documentation about each of the plugins is provided in the [plugin overview](PluginOverview). Next up is indicate the directories where plugins are located, the output directory where the output files will be placed and the logging level.

### Project Specific Configuration File

Second, edit the project specific file. This file must contain a list of all documents that RoboClerk needs to know about. Instructions are in the example project configuration file. 
Some organizations use names different than ISO62304 for certain important entities (e.g. System Requirement, Software Requirement, etc.). RoboClerk needs to know about these differences in order to provide output that is understandable in the project context. 
Not every organization wants to organize their traceability in the same way. RoboClerk's traceability is highly configurable. The configuration file contains an explanation of how to set up the trace config.
The final item in the project configuration file is the ConfigValues table. This table contains sets of values that can be substituted across the documentation. Using this mechanism, it is possible to create templates that are quickly customizable for different projects. For example, one of the values could be SoftwareName, this would substitute the SoftwareName tag across all templates with the value provided in this configuration file. Changing the name of the software in the documents now could occur in moments instead of through a search and replace process.

## Configuring Plugins

The plugin mechanism is how RoboClerk retrieves the information that it includes in the document templates. Each plugin has its own configuration file. Look in the "Configuration" subdirectory of the plugins directory to find the configuration files. Generally, only the plugins that have been selected as active in the RoboClerk configuration file should have their configurations edited. Use the comments in the configuration files of the individual plugins to understand how to make the edits.

## Edit The Templates

The templates form the basis on which RoboClerk builds the medical device documentation. If some documents are re-used across projects with only minor changes, you should consider making a set of master templates that can be shared among projects. This is pretty common with larger documents that describe the SDLC, configuration management and risk management approach followed in the project. 
Once you have your set of master templates, create a copy of the templates for your specific project and check them in to source control, ideally with the source code of the project. The templates are where you will create those parts of your documents that contain content that will not be automatically generated. Since the generated content for the documentation is in asciidoc format, it makes sense to use asciidoc to create the rest of your document as well. The asciidoc produced by RoboClerk can be processed in any way you want to achieve the desired output format. A great option to consider would be using [Pandoc](http://www.pandoc.org), in that case you can use all the asciidoc extensions that Pandoc supports.





WORK IN PROGRESS, CHECK BACK LATER