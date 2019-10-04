# Usage Instructions
 
In this section, we demonstrate the pm4knime usage by giving sample workflows. Firstly, node use cases are described. For the benefits of experiments in process mining, more advanced samples are presented with repetitive executions of workflows.  


## Node Use Cases
In this section, the regular demands on pm4knime from users are analysed and shown in pictures. Next, sample workflows in KNIME are provided to denote the usage. 
### 1. discover & save process model 
[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-simple-discover.PNG | width=400px| height=100px]]
### 2. conformance checking 
[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-simple-conformance-check.PNG | width=400px| height=200px]]
### 3. manipulate log 
[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-simple-log-manipulation.PNG | width=400px| height=100px]]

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
