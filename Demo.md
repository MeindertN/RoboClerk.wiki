# Demo

Setting up the demo is simple. First, follow the instructions in the [Redmine](Redmine) section to set up the demo Redmine server. Then, load the RoboClerk solution into Visual Studio and rebuild the debug version of the solution. Ensure that the RoboClerk project is set as the startup project. Press F5 to start debugging and start the demo. 
Within the RoboClerk project directory a directory `bin/Debug/net6.0` will be created. Within that directory there will be the RoboClerk executable and its dependencies, additionally a number of directories are of importance:
* `RoboClerk_input` - the input directory that has all the configuration files, templates and post processing scripts. This is the model for how a project directory would be structured, what files go where etc.
* `RoboClerk_output` - the output directory into which the result files will be placed.
* `plugins` - contains all the plugin files.

After the system completes running, you should find all the output files in the `RoboClerk_output` directory. If you only see the log file, most likely something went wrong. Check the log file to find out what. You can experiment with changing the template files in the `RoboClerk_input` directory and running RoboClerk again to see the effect on the final documentation.

## Using the Demo as a Starting Point

If you would want to take this demo/debug directory structure and use it as a model to build your own documentation pipeline, this could be done by copying the RoboClerk_input and RoboClerk_output directories to the top of your source tree. Assuming you are planning to use the RoboClerk docker to produce your documents, you would need to edit the configuration files so that the hard coded directory paths instead point to the appropriate path inside the container. For example, for `RoboClerk.toml`, the PluginDirs for my demo setup is set to:
```
PluginDirs = [ "I:/code/RoboClerk/RoboClerk/bin/Debug/net6.0//plugins" ]
```
To run it in the container, you will want to change this to:
```
PluginDirs = [ "/home/RoboClerk/plugins" ]
```
For the directories pointing to a location outside the container, this will depend on where the mount point is. I like to mount the directory containing `RoboClerk_input` and `RoboClerk_output` to the `/mnt` directory in the container. This means that configuration variables in `RoboClerk.toml` accessing either of these directories should be changed as follows:
```
PluginConfigurationDir = "/mnt/Roboclerk_input/PluginConfig"

OutputDirectory = "/mnt/Roboclerk_output"
```
You will have to make similar changes in the plugin configuration and project configuration files. Once you figure all changes have been made, try running RoboClerk from the docker container on your new directories and see if it works.