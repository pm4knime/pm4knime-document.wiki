# How to manage the dependency?

This section describes the dependency management. It mainly focuses on the jar files from ProM. The other jar files can be done in a similar way. 

To import dependency from ProM, we need to do 
1. add dependency item into ivy.xml in project pm4knime-libs. 
2. run `<Ant>` on `<build.xml>` in project pm4knime-libs.
3. run the java class called `<GenerateDependencyItem.class>` to generate two files. One contains the name list of ProM jar files for the new node extension. The other one contains the necessary third-party dependency out of ProM. 
4. copy the libraries to the folder called lib in pm4knime-development.
5. copy the corresponding file to MANIFEST.MF in pm4knime-development in `<Bundle-ClassPath:>`
6. add items from third-party to `<Require-Bundle:>`

If native libraries are in need, we add their dependency by creating corresponding folders. 
* native codes for windows 
  1. add the native codes in folder os/win32/x86_64 
  
* linux 
* mac 
After this, check those folders in the build class path. 

