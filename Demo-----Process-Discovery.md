In this part, the demand to discover a process model is shown at first. Next, the concrete workflow  is provided as one sample to solve a similar problem.
[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-simple-discover.PNG | width=400px| height=100px]]

One example workflow with PM4KNIME is shown below:

[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-simple-discover-wf.PNG | width=600px| height=250px]]

The following steps will guide you to accomplish the task and discover a Petri net from an event log. 
1. Download the event log in XES file from the PADS Server with the paath `O:\Chair\PM4KNIME\PM4KNIME-Dataset\chapter_1.zip`. Extract it in a local folder. In this exercise, the event log running-example.xes is used.
2. Create a workflow in KNIME called "PM4KNIME-Release-01-WF-Discovery".
3. Import the event log running-example.xes
    * Drag the node **Event Log Reader** from the category **ProcessMining->IO** or by searching the related name, like "Event" in Node Repository. 

  ![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/KNIME-search-node.PNG "Node Search in KNIME")

    * Configure the **Event Log Reader** with the path to file running-example.xes and click OK to close the dialog.
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/LogReader-configuration-01.PNG "Event Log Reader COnfiguration Dialog")

    * Execute the node by right-clicking the node and choosing **Execute** option.
    * Inspect the event log by choosing the Output port, which is always located as the last option by right-clicking. 
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/LogReader-result-summary.PNG "Event log Overview")

Click the graph to show different perspectives on the event log. 
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/LogReader-result-trace-01.PNG "Event Log with Traces")

4. Drag the node **Inductive Miner** into the KNIME and connect it with the output port of the event log. 
   * Configure the settings with the following values.
  > Select Inductive Miner Type: Inductive Miner - Infrequent
    Write the Noise Threshold: 0.2
    Select Event Classifier: Event Name
 ![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/InductiveMiner-configuration-01.PNG "IM Configuration")

   * Click OK to close the configuration dialog. 
   * Execute the nodes. 
   * Check the generated Petri net in output port. An accepting Petri net is given as the result.
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/InductiveMiner-result-01.PNG "Generated Petri net from Inductive Miner")

5. Export the generate Petri net with node **Petrinet Writer**.
   * Connect the input port of **Petrinet Writer** with the output port of node **Inductive Miner**. 
   * Choose the file path, like

      `\Generated\running-im-pn.pnml`
   * Execute the node to save the Petri net. 

Following those steps, hopefully, you get more familiar with task of process discovery. More miners are found in the category "Process Mining->Discovery". The node and option settings descriptions are listed on the right site if you click the node. 
