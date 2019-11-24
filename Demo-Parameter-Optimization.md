This part demonstrates the demand to optimize one measurement based on parameters. In the example listed below, fitness is chosen as the object function. The parameters on model discover are the variables affecting the fitness. 
One concrete workflow is provided as one sample to meet this demand. 

[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-advanced-optimization.PNG | width=600px| height=150px]]

In the concrete example listed below, Inductive Miner Infrequent is the discover algorithm, the deciding factor is the noise threshold. Now, we want to optimize fitness and get the corresponding noise threshold. 
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-advanced-optimization-wf.PNG)

Steps to achieve this goal is
1. Download the event log `repairExample.xes` and `repairExampleSample2.xes` from the dataset `Chapter_8` with the [link on github](https://github.com/pm4knime/pm4knime-document/blob/master/dataset/chapter_8.zip). `repairExample.xes` is used to discover a Petri net while `repairExampleSample2.xes` is used to as the input event log for conformance checking.
2. Import the event log `repairExample.xes` and `repairExampleSample2.xes` into the KNIME. 
3. Begin Optimization Loop.
 * Use node **Parameter Optimization Loop Start** to begin the loop. Set the parameters in its configuration. Here, `noise-threshold` is set from 0 to 1 with step size 0.1 and Search strategy `Brute Force` is chosen.
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/Optimization-configuration-01.PNG)

 #### Attention! Now only numeric is accepted as a parameter. 
 * After execution, it generates the `noise-threshols` as one Flow Variable. 
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/Optimization-result-01.PNG)

 * Use **Inductive Miner** and set its strategy as `Inductive Miner -Infrequent` and its noise threshold as Flow Variable `noise-threshold`. 
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/InductiveMiner-configuration-fv-02.PNG)

 * Connect node **Alignment-Based Repalyer(Default)** with the output port of **Event Log Reader** for `repairExampleSample2.xes` and the output port of **Inductive Miner**. 
 * Configure the node as its default value. 
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/ReplayerDefault-configuration-02.PNG)

 * Connect node **Fitness Checker** with the alignment result. After execution, it gives out the fitness information. 
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/Fitness-result-02.PNG)

 * Set the object function. As shown in the fitness result, there are multiple measurements. Among those values, the one `Trace Fitness` is the object function. To get only this value, rows are filtered at first and the chosen one is converted into a Flow Variable. 
  * Filter row with **Row Filter**. Only `Trace Fitness` is included in the result. Firstly, the column to filter is chosen. Then the matching criterial is chosen. The configuration looks like in the figure below. 
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/RowFilter-configruation-01.PNG)
  * After filtering, we have only one row as output. 
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/RowFilter-result-01.PNG)
  * Change the row to Flow Variable by node **Table Row to Variable**. The reason is that the current **Parameter Optimization Loop End** only accepts the Flow Variable as input parameter. 
 * Configure the node **Parameter Optimization Loop End** by choosing the object function as `Value` like the following figure. 
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/Optimization-configuration-02.PNG)
4. End the loop and execute the whole process by executing the last node or clicking the run button above. It outputs the result in two tables, one is the `Best Parameter` while the other is `All parameter` with all information of parameters and their result. 
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/Optimization-result-02.PNG "All parameter result")
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/Optimization-result-03.PNG "Best parameter result")


