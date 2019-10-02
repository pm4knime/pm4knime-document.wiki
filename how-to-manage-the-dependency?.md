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


## Knowledge
###### ivy, ant and maven difference
Cited from the [website](https://ant.apache.org/ivy/m2comparison.html)
> Apache Maven is a software project management and comprehension tool, whereas Apache Ivy is only a dependency management tool. Ant is the popular build management tool. Ivy and Ant are highly integrated.

###### ivy
`ivy.xml` is used to declare minimal dependencies. Its format is 
```
<ivy-module version="2.0">
    <info organisation="XXX" module="XXX" revision="latest">
    	<description>
    		Version VERSION
    	</description>
    </info>
    <configurations>
   		<conf name="default" extends="lib" />
   		<conf name="lib" />
    </configurations>  
    <dependencies defaultconf="default">
        <dependency org="prom" name="ProM-Plugins" rev="latest" changing="true" transitive="true" />
    	<dependency org="prom" name="Log" rev="latest" changing="true" transitive="true" />
        .........
    </dependencies>
</ivy-module>
```

###### maven build
When maven works with OSGi-Bundles and Eclipse Plugins, two possible building methods. 
* POM-first  
Plugin maven-bundle-plugin from Apache Felix helps generate the Mainfest data for OSGi, according to pom.xml file.
* Mainfest-first 
The other way around. Tycho works in the rule of Mainfest-first. One advantage from this method is that we can develop plugins in the eclipse environment like before, except for one additional pom.xml in project.
 

###### 
