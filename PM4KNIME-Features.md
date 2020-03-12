# PM4KNIME Features
As a community extension for KNIME, PM4KNIME integrates the classical ProM plugins into KNIME platform and brings process mining into the analytical workflow environment. In this way, it eases the users to conduct large-scale and repetitive experiments, reuse and share the process mining analysis by predefined configuration, and process data with existing operations in KNIME.

With respect to the PM4KNIME nodes functionality, we categorize the PM4KIME features in the following part:
### Category 
![pm4knime category](https://github.com/pm4knime/pm4knime-document/blob/master/images/pm4knime-category.jpg)
* IO 
Under io category, there are nodes to read and write event log and process models. 

Node Name | Function| Input Type | Output Type 
------------ | ------------- |------------ | ------------|
 Event Log Reader | read an event log in .xes,.mxml format with strategy of Open Naive or Lenient |file path | event log object, shown with log view  | 
 Event Log Writer| write an event log into .xes,.mxml format |event log, file path |  | 
 Petrinet Reader/Writer  | read/write an Petri net in format .pnml from/to an local disk |file path  |Petri net is shown in an graph |
 Process Tree Reader/Writer  | read/write an proces tree in format .ptml from/to an local disk |file path  |Process tree |

* Conversion
It enables the data exchange of KNIME and ProM. What's more,  it provides the conversion of process models. More details are listed below.   

Node Name | Function| Input Type | Output Type 
------------ | ------------- |------------ | ------------|
 Table2XLog Converter | convert a data table, the default data type of KNIME, into the event log that is processed by ProM |data table | event log object| 
 XLog2Table Converter | convert an event log of ProM into DataTable format of KNIME |event log object| data table | 
 PT2PN Converter | convert a process tree into a Petri net |process tree object| Petri net | 

* Log Manipulation 
The nodes in this category manipulate an event log object and provides functionalities, like filtering, sampling, merging and classifying log. More details are listed below.

Node Name | Function| Input Type | Output Type 
------------ | ------------- |------------ | ------------|
 Filter Log By Length | filter the traces according to trace length.   |1 event log | 1 event log| 
 Filter Log By Frequency | there are two types of filter:  one works on the trace variant. if the trace variant is over the frequency threshold, all the traces in this variant meets the filter condition; one work on the whole event log by cumulative frequency. All trace variants are sorted w.r.t. frequency in descending order. Trace variants are accumulated until their sum meets the filter criteria. |event log | event log|
 Random Classify Log| randomly classify traces with different label in trace variances|event log | event log|  
 Sample Event Log| randomly sample traces in event log with a threshold in integer as absolute number or relative percentage|event log | event log|  
  Merge Event Log| merge event log on trace or event log, with ignoring  or substituting strategy for duplicated traces or events |2 event log | event log|  

* Discovery  

Process discovery mines visual process models from event logs that record the business execution, aiming at a better understanding of real business processes. PM4KNIME provides classical process mining discovery algorithms. Their types, inputs, and outputs are listed in the following table.

Algorithm Name | Input Type | Output Type |
------------ | ------------- |------------ |
 Alpha Miner     | event log  | Petri net  | 
 Inductive Miner  | event log  | process tree |
 Heuristics Miner  | event log  | Petri net *(generate a C-Net view) |
 ILP Miner        | event log  | Petri net | 
 DFM Miner        | event log  | directly-follows graph |
 DFM2PT Miner        | directly-follows graph  | process tree |

* conformance checking 
Conformance checking analyzes the deviations between a reference process model and observed behaviors driven from its execution. Firstly, alignment-based replay is carried with inputs of an event log and Petri net. The replayed result is given in alignment. Based on the alignment, it evaluates the model in the listed perspectives.

Measurement | Function |Input Type | Output Type |
------------ | ------------- |------------ | ------------|
 Alignment-Based Replayer| replay the event log into Petri net and get the optimal alignment for traces | event log + Petri net | replayer result in alignment  |
 Fitness  | based on the alignment, check the fitness that measures the matches of event log and process model  | replayer result in alignment | fitness value + projected model  |
 Performance | based on the alignment, calculate the performance according to time metrics, like throughput time, waiting time  |replayer result in  alignment | performance statistical info + projected model | 
 Precision |based on the alignment, check precision that measures how much the model allows more behavior than event log |replayer result in alignment| precision statistical info | 


* optional
This category marks the potential extension of pm4knime project. 