# How to add node extension into project?

In KNIME, the development unit is called a node. We extend pm4knime functions by creating corresponding nodes. 
## KNIME Development Architecture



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

###### DataTable 
* There is no random access for predefined DataTable in KNIME. If we want to get the data from a DataTable, we can use the iterator method. The reason behind it is storage consideration. BufferedTable allows a chunk of data in memory but not all the table in memory, especially when data is big.
* DataTable must be created with ExecutionContext exe, and there are two ways to create a  DataTable. More information under this [link](https://www.knime.com/execute-0).

######  DataCell
* DataCell is like final variable. After declaring and initializing the value, it's impossible to change the value again, since there is no method for `setValue()`.
* MissingCell is compatible to all DataTypes, so if we want to find the exact DataType, we need to test 
```
 DataCell cell = row.getCell(i);
 if (!cell.isMissing()) {
                // do something...
 }
```

###### FlowVariable
To enable dialog parameters set with flow variables, those dialog parameters need to implement 
```
saveSettingsTo() ;
loadSettingsFrom();
```




