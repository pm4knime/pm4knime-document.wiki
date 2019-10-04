# How to add node extension into project?

In KNIME, the development unit is called a node. We extend pm4knime functions by creating corresponding nodes. 
## KNIME Architecture
The following picture shows us the running mode of KNIME. 
![KNIME Running Mode](https://github.com/pm4knime/pm4knime-document/blob/master/images/KNIMEArch.png)


## KNIME Extension Wizard
Nodes are created by Node Extension Wizard in KNIME.  To use this wizard, we need to install it in Eclipse. 
### Installation 
link to install it ...
### Configuration
link is here

###### NodeType 
By choosing different node type, e.g. source, sink, or learner, it only changes the node color shown in KNIME platform.

###### Node Model
In `XXNodeModel` constructor, the statement 
```java
  super(i, j); // \(i, j \in N \), it is only used for DataTable type.
```
If we want to use customized PortObject, we need to list all the Type there, for example
```
  super(new PortObjectType{XLogPortObject.TYPE} , new PortObjectType{PetriNetPortObject.TYPE, XLogPortObject.TYPE}) 
```
If there is no input data, like source, or output data like sink, we give it null to the PortObjectType
```
  super(null , new PortObjectType{PetriNetPortObject.TYPE})  // or
  super(new PortObjectType{PetriNetPortObject.TYPE} , new PortObjectType[0])  // or
```
In `configure()`, correspondingly, there are different ways to create the new PortObject types.
 * new generated types are known and consistent with constructor OutputSpec
```
 new DataTableSpec[] { outSpec1, outSpec2};
```
 * new generated types are **not known** but consistent with constructor OutputSpec
```
 new DataTableSpec[5]; // or 
 new DataTableSpec[]{outSpec1, null}; // or 
```
 * new generated types are not consistent with constructor OutputSpec 
```
 throw Exception.
```
### Generated Screenshot
image is here

## Knowledge 





