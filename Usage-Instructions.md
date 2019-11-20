# Usage Instructions
 
In this section, we demonstrate the pm4knime usage by giving sample workflows. Firstly, node use cases are described. For the benefits of experiments in process mining, more advanced samples are presented with repetitive executions of workflows.  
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

## Node Use Cases
In this section, the regular demands on pm4knime from users are analysed and shown in pictures. Next, sample workflows in KNIME are provided to denote the usage. 
### 1. discover & save process model 
[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-simple-discover.PNG | width=400px| height=100px]]

One example workflow with PM4KNIME is shown below:

[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-simple-discover-wf.PNG | width=600px| height=250px]]
### 2. conformance checking 
[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-simple-conformance-check.PNG | width=400px| height=200px]]

One example workflow with PM4KNIME is shown below:

[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-simple-conformance-check-wf.PNG | width=600px| height=300px]]
### 3. manipulate log 
[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-simple-log-manipulation.PNG | width=500px| height=250px]]

One example workflow with PM4KNIME is shown below:

[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-simple-log-manipulation-wf.PNG | width=600px| height=400px]]
## Advance Use Cases
### 1. Repetitive Execution of Workflow
[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-advanced-loop.PNG | width=600px| height=150px]]

In [https://www.knime.com/nodeguide/control-structures/loops/example-for-recursive-replacement-of-strings] 
describes the use of loop to recursively execute the workflow. _**Recursive Loop Start/End**_ is used to build
the structure. For Recursive Loop End, there are at least 2 out ports, port 0 to output the data, other output ports data
will be passed again into the loop.

**Attention!!!** 

There are hidden flow variables in Node _**XX_Loop_Start/End**_. They are local flow variables and defined by the node. 
We can connect the other nodes to use the flow variables. Even output them into the data table. 


### 2. Parameter Optimization 
[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-advanced-optimization.PNG | width=600px| height=150px]]
### 3. Organization on Workflow 
[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-advanced-optimization.PNG | width=500px| height=200px]]

## Integration with KNIME
### 1. Integration in KNIME
[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-simple-integrate-in-knime.PNG | width=450px| height=150px]]
### 2. Work with Java Programming
[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-advanced-java-programming.PNG | width=450px| height=200px]]
### 3. Work with Python Programming
[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-advanced-java-programming.PNG | width=450px| height=200px]]
