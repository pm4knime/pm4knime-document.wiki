In this part, the demand to do experiment with different parameters settings is shown at first. Next, the concrete workflow is provided as one sample to solve a similar problem.
[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-advanced-loop.PNG | width=600px| height=150px]]

In [https://www.knime.com/nodeguide/control-structures/loops/example-for-recursive-replacement-of-strings] 
describes the use of loop to recursively execute the workflow. _**Recursive Loop Start/End**_ is used to build
the structure. For Recursive Loop End, there are at least 2 out ports, port 0 to output the data, other output ports data
will be passed again into the loop.

**Attention!!!** 

There are hidden flow variables in Node _**XX_Loop_Start/End**_. They are local flow variables and defined by the node. 
We can connect the other nodes to use the flow variables. Even output them into the data table. 

One sample from KNIME is given
[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-advanced-loop-wf.PNG | width=800px| height=400px]]

Steps to create the workflow above are 
1. Download the event log from 
