# Guideline for Normal User
This guideline is created for users who want to apply process mining techniques and accomplish their tasks with workflow management system KNIME. If you are not familiar with KNIME or process mining, those websites are recommended, e.g. [KNIME](https://www.knime.com/), [Process Mining](http://www.processmining.org/), [ProM](http://www.promtools.org/doku.php).

### Table of Contents  
**[Project Introduction](#introduction)**<br>
**[Installation Instructions](#installation-instructions)**<br>
**[Usage Instructions](#usage-instructions)**<br>

## Project Introduction
PM4KNIME is developed by PADS Aachen RWTH Aachen. As a community extension for KNIME, pm4knime integrates the ProcessMining tools from ProM into KNIME platform. Classical plugins from ProM are wrapped as node extensions in KNIME.
### Category 
![pm4knime category](https://github.com/pm4knime/pm4knime-document/blob/master/images/pm4knime-category.jpg)
* io 
Under io category, there are readers to import event log files in .xes format, Petri nets in .pnml, process tree in .ptml format. Correspondingly, there are writers to export those files into disk.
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
Conformance checking analyzes the deviations between a reference process model and observed behaviors driven from its execution. It evaluates the model in the listed perspectives.
Measurement | Input Type | Output Type | Reference
------------ | ------------- |------------ | ------------
 Fitness    | event log + Petri net | fitness value + projected model + alignment  |
 Performance  | event log   + Petri net | projected model | 
 Precision |event log   + Petri net | precision value | 

* log manipulation 
The input and output are of the same type in event log. Filtering log, sampling log, merge log and adding noises into log are common manipulation on log. 
* optional
This category marks the potential extension of pm4knime project. 

## Installation Instructions