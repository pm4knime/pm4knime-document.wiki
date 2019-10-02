# How to release new version of this project

## Create Plugin project
The plugin folder includes the node extension source codes. After importing one jar files into lib, we need to include the jar files in the tab build of MANIFEST.MF, to include the new imported jars into the classpath. 

## Create Feature Project
Feature project wraps several eclipse plugins into one project.  There are two ways to develop nodes and management dependency. 
 * put all the dependent jar files with the node source codes. Therefore, there is only one included plugin in feature project.
 * split the jar library into one project and include those two plugins in feature project.

## Create Project Website
Project website is created to release the project there. 
 * configure the suitable operation systems.
 * rebuild the whole project 
