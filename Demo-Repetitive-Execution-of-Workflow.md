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

The goal of this workflow is to discover different process models in Petri net with different noise thresholds under the strategy `Inductive Miner -- Infrequent`.
Steps to create the workflow above are 
1. Download the event log `running-example.xes` from the PADS Server with the path `O:\Chair\PM4KNIME\PM4KNIME-Dataset\chapter_1.zip` and the parameter settings excel file 'demo-loop-discovery-noise-threshold.xlsx' from `O:\Chair\PM4KNIME\PM4KNIME-Dataset\ParameterSetting`. 'demo-loop-discovery-noise-threshold.xlsx' saves the different noise threshold for Inductive Miner. 
2. Import the event log file and the parameter settings file.
 * Import the event log with node **Event Log Reader**.
 * Import the Parameter settings file with node **Excel Reader(XLS)**.  The configuration looks in the following way.
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/XLSReader-configuration-01.PNG)

The noise-threshold can be seen through Preview Tab at the bottom, which helps read the parameter settings right.
3. Begin Loop with predefined `Loop Structure` in KNIME. `Loop Structure` requires the explicit **XX Loop Start** and **XX Loop End** nodes. The workflow between **XX Loop Start** and **XX Loop End** is the loop body and executed with the specified iterations. There are multiple nodes in KNIME. More information can be found with this [link](https://www.knime.com/nodeguide/control-structures/loops). 
 * In the current case, use the node **Table Row to Variable Loop Start**, which reads from the Data Table and generates the Flow Variable according to the column specification. In every loop, it reads the next row assigns the values to Flow Variables. 
 * Drag **Inductive Miner** into KNIME for the process discovery. As known, the discovery is repeated with different noise threshold settings. Therefore, it should be put into the right side of the loop node **Table Row to Variable Loop Start**. 
 * Configure the node **Inductive Miner**. 
  * Set the Inductive Miner strategy to be `Inductive Miner -- Infrequent`
  * Set the noise threshold by going the Tab FlowVariable and clicking the DropDown Box at NoiseThreshold. Choose the flow variable "noise-threshold". 
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/InductiveMiner-configuration-fv-01.PNG)
 After this, the configuration panel looks like this
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/InductiveMiner-configuration-fv-02.PNG)
 *  Export the Petri net with the node **Petrinet Writer**. To avoid the overwriting error happening with the same name for exporting Petri net. Different names should be given according to the noise threshold.
   * Drag **Create File Name** into KNIME to generate the file name for exporting the Petri net.  
   * Connect with the output port `Flow Variable` in Node **Table Row to Variable Loop Start** to get the `noise threshold` value. 
   * Configure the node with following settings.
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/FileName-configuration-01.PNG)
   It generates the one `Flow Variable` called `filePath`.
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/FileName-result-01.PNG)
   * Connect the output port `Flow Variable` in Node **Create File Name** to assign `filePath` to the Petri net file path 
4. End Loop with node **Variable Loop End**. This node requires the input type is `Flow Variable`. To output the filePath and noise threshold, we connect the output port of **Create File Name** with the input port of **Variable Loop End**.
 * Configure the **Variable Loop End** to specify its output data. Flow Variable `filePath`, `noise-threshold` and `RowID` are chosen. 
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/LoopEnd-Variable-configuration-01.PNG)
5. Execute the loop simply by clicking the last node **Variable Loop End**. Or click the Running button at the top menu. After execution, all the outputs from each loop is summarized at the output port of  **Variable Loop End**. The following figure shows one overview.
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/LoopEnd-Variable-result-01.PNG)
