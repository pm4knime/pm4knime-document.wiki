# PM4KNIME Features
As a community extension for KNIME, PM4KNIME integrates the classical ProM plugins into KNIME platform and brings process mining into the analytical workflow environment. In this way, it eases the users to conduct large-scale and repetitive experiments, reuse and share the process mining analysis by predefined configuration, and process data with existing operations in KNIME.

With respect to the PM4KNIME nodes functionality, we categorize the PM4KIME features in the following part:
### Category 
![pm4knime category](https://github.com/pm4knime/pm4knime-document/blob/master/images/pm4knime-category.jpg)
* io 
Under io category, there are nodes to read and write event log and process models. 

Node Name | Function| Input Type | Output Type 
------------ | ------------- |------------ | ------------
 Event Log Reader | read an event log in .xes,.mxml format with strategy of Open Naive or Lenient |file path | event log object in KNIME, shown with log view  | 
 Event Log Writer| write an event log into .xes,.mxml format |event log, file path |  | 
 Petrinet Reader/Writer  | read/write an Petri net in format .pnml from/to an local disk |file path  |Petri net is shown in an graph |
 Process Tree Reader/Writer  | read/write an proces tree in format .ptml from/to an local disk |file path  |Process tree |


* discovery 
Process discovery techniques derive visual models from event logs of information systems, aiming at a better understanding of real business processes. It includes classical process mining discovery algorithms. Their inputs and outputs are listed in the following table.

Algorithm Name | Input Type | Output Type | Reference
------------ | ------------- |------------ | ------------
 Alpha Miner     | event log  | Petri net  |
 Inductive Miner  | event log  |Petri net or Process Tree |
 Heuristic Miner  | event log  | C-Net  |
 Dfg Miner        | event log  | Directly-follows graph |
 ILP Miner        | event log  | Petri net |

* conformance checking 
Conformance checking analyzes the deviations between a reference process model and observed behaviors driven from its execution. Firstly, alignment-based replay is carried with inputs of an event log and Petri net. The replayed result is given in alignment. Based on the alignment, it evaluates the model in the listed perspectives.

Measurement | Input Type | Output Type | Reference
------------ | ------------- |------------ | ------------
 Fitness    | replayer result in alignment | fitness value + projected model  |
 Performance  |replayer result in  alignment | performance statistical info + projected model | 
 Precision |replayer result in alignment| precision statistical info | 

* log manipulation 
The input and output are of the same type in event log. Filtering log, sampling log, merge log and adding noises into log are common manipulation on log. 
* optional
This category marks the potential extension of pm4knime project. 