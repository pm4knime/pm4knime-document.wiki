In this part, the demand to do conformance checking is shown at first. Conformance checking needs a process model and an event log as inputs. But in reality, an event log is possibly not provided directly in .xes format, instead, in CSV file. The following concrete workflow is provided as one sample to deal with this situation.

[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-simple-conformance-check.PNG | width=400px| height=200px]]

One example workflow with PM4KNIME is shown below:

[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-simple-conformance-check-wf.PNG | width=600px| height=300px]]

To create the workflow shown above, the following steps are required. 
1. Download the CSV file from the PADS Server with the path O:\Chair\PM4KNIME\PM4KNIME-Dataset\chapter_1.zip. Extract it in a local folder. In this exercise, the event log running-example.csv is used.
2. Import the CSV file into KNIME with node **CSV Reader**.  The detail on this node can be found in the [link](https://nodepit.com/node/org.knime.base.node.io.csvreader.CSVReaderNodeFactory). 
  * Configure the settings like this dialog
 ![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/CSVReader-configuration-01.PNG)
  * Execute the node and get the Data table. 
 ![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/CSVReader-result-01.PNG)
3. Convert the Data table into event log  with the node **Table2XLog Converter**.
  * In the Option Tab, we set the necessary attributes to generate an event log. 
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/CSV2LogConverter-configuration-01.PNG)
  * In Choose attribute set Tab, we choose optional attributes for the event log.
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/CSV2LogConverter-configuration-02.PNG)
  * Execute the node and we get the event log. 
4. Import the Petri net which is generated from the last step. 
5. Replay the event log on Petri net
   * Connect the **Alignment-Based Replayer(Default)** with the event log and Petri net output. 
   * Configure the node with the settings
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/ReplayerDefault-configuration.PNG)
   * Execute the nodes and check the result in alignment
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/Alignment-result-01.PNG)
6. Check the fitness and precision on the Petri net and event. 
   * Connect the alignment result with **Fitness Checker**. Here no parameter is required. 
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/Fitness-result.PNG)
One view is provided to show the projection on Petri net. 
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/Fitness-result-view.PNG)
   * Connect the alignment result with **Precision Checker**, given the setting
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/Precision-configuration.PNG)
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/Precision-result.PNG)
