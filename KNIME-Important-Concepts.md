# KNIME Important Concepts
This section briefly introduces concepts from KNIME which are related and important to PM4KNIME usage. More information about those concepts can be found on the given links from KNIME. 
## States of nodes in KNIME
There are four types states of nodes in KNIME.
* Not Configured in Red light:    
Add a new node to Workflow Editor
* Configured in Yellow light:   
After configuration, it changes from red to yellow. Some nodes have the status "configured" when they are created, or left from 
last configuration. 
* Executed in Green light:   
State after execution is successful. 
* Error in Red Cross:   
Some errors show during execution. 

Cancel the execution of node by **Reset**, the node changes from _**Executed**_ into _**configured**_.
#### Ports of Nodes

There are input ports and output ports for one node. The types of them are:
1. Data of Table in Black Triangle:
2. Model in Blue Rectangle:
3. Image in Green Rectangle:
4. Flow Variable in Red Circle:
5. Database Connection in Red Rectangle:
6. Database Query in Maroon Rectangle:

## FlowVariable 
#### Usage 
[https://www.knime.com/knime-introductory-course/chapter7/section1/creation-and-usage-of-flow-variables] 
##### Goal: Try to parameterize the automation of workflow. 
##### Types: There are two kinds of flow variables, 
 * **global flow variable** for the whole workflow 
 * **local flow variable** with explicit port to connect to node, it has effect on the **all nodes after the port connection**. 
 We can also transfer data value into flow variable by using node _**Table Row to Variable**_ is used to define new flow variables.
 The names of flow variables are defined by the column names.
 
 But it remains to me some questions.
 1. For customized node, does the global flow variable work on it ?? 
 
  _Yes, it works. Global flow variabel is independent of nodes, it can be configured for each node._
  Hoever, when use it, make sure that it is meaningful. 
  
 2. For customized node, doese the local flow variable work on it?? 
 
 _Even the customized node has the flow port to accept the flow variable, but only one Inport and Outport_. 
 How to change it ?? Not claer.
 
 3. If yes for local flow variable, should we add extra port for them?? 
 
 4. If we need to add them, then how?? 
