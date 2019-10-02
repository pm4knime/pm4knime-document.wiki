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
In `<XXNodeModel>` constructor, the statement 
```java
  super(i, j); // \(i, j \in N \), it is only used for DataTable type.
```

### Generated Screenshot
image is here
