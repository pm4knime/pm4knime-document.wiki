# How to release new version of this project

## Create Plugin project
The plugin folder includes the node extension source codes. After importing one jar files into lib, we need to include the jar files in the tab build of MANIFEST.MF, to include the new imported jars into the classpath. 

## Create Feature Project
Only feature can be installed in KNIME. Feature project wraps several eclipse plugins into one project.  There are two ways to develop nodes and management dependency. 
 * put all the dependent jar files with the node source codes. Therefore, there is only one included plugin in feature project.
 * split the jar library into one project and include those two plugins in feature project.
#### how to create a feature project?

## Create Project Website
Project website is created to release the features projects. It can contain several features there. 
 * configure the suitable operation systems.
 * rebuild the whole project 
#### How to create a website project?
#### How to test the website project locally? 
#### How to publish the website project online? 

## Make an Community Extension
To publish a community extension, those steps should be followed. 
1. prepare well the feature project and website project
2. Have an account in KNIME Forum 
3. Contact people in KNIME by email and provide the github project repository as well as the KNIME account. 
4. KNIME executes nightly build and manage project in Jenkin. 


