# KNIME Important Concepts
This section briefly introduces concepts from KNIME which are related and important to PM4KNIME usage. More information about those concepts can be found on the given links from KNIME. 
## How to create a workflow 
The exact information can be found with this [link](https://www.knime.com/getting-started). 

## States of nodes in KNIME
There are four types states of nodes in KNIME. 
* Not Configured in Red light:    Usually after adding a new node to Workflow Editor
* Configured in Yellow light:   After configuration, it changes from red to yellow. Some nodes have the status "configured" when they are created, or left from 
last configuration. 
* Executed in Green light:  State after execution is successful. 
* Error in Red Cross:   Some errors show during execution. 

![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/KNIME-states.PNG)

Cancel the execution of node by **Reset**, the node changes from _**Executed**_ into _**configured**_.
## Ports of Nodes

There are input ports and output ports for one node. The types of them are:
1. Data of Table in Black Triangle:
2. Model in Blue Rectangle:
3. An image in Green Rectangle:
4. Flow Variable in Red Circle:
5. Database Connection in Red Rectangle:
6. Database Query in Maroon Rectangle:

## FlowVariable 
Flow Variable is shown as one red circle in KNIME and usually used to configure parameters automatically. 
#### Usage 
[https://www.knime.com/knime-introductory-course/chapter7/section1/creation-and-usage-of-flow-variables] 
##### Goal: Try to parameterize the automation of workflow. 
##### Types: There are two kinds of flow variables, 
 * **global flow variable** for the whole workflow 
 * **local flow variable** with explicit port to connect to node, it has effect on the **all nodes after the port connection**. 
 We can also transfer data value into flow variable by using node _**Table Row to Variable**_ is used to define new flow variables.  The names of flow variables are defined by the column names.

## Loop Structure
The detailed information can be found in [KNIME Loop](https://www.knime.com/nodeguide/control-structures/loops). 
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/KNIME-loop.PNG)

Most important things to remember are: 
* In KNIME, it requires two nodes in pair to explicitly represent the loop start and loop end. The format for the pair is 
`XXX Loop Start` and `XXX Loop End`. 
* After execution Loop, the result from each iteration is summarized at the `XXX Loop End`. 
* Loop is usually used with Flow Variable to modify the node's settings. 

