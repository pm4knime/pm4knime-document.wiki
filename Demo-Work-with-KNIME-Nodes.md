In this part, the workflow which combines the KNIME and PM4KNIME nodes is listed, in order to demonstrate the benefits from the combination of KNIME and PM4KNIME. One demand is proposed in the next figure. 
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/demo-simple-integrate-in-knime.PNG)

Assuming the goal is to discover the relation of activity and its cost relation with the help of the decision tree. One concrete example is given in the following figure. 

![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/demo-simple-integrate-in-knime-wf-01.PNG)

The steps to build the workflow are listed below. 
1. Download the dataset from the [github link](https://github.com/pm4knime/pm4knime-document/blob/master/dataset/chapter_1.zip). Extrace the event log `running-example.xes`.
2. Import the event log into KNIME
3. Convert the event log into Data Table with all attributes. 
4. Filter the Data Table with node **Column Filter** and keep the attributes `Event Attribute#Costs` and `Event Attribute#concept:name` with the configuration. 
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/ColumnFilter-configruation-01.PNG)
After execution, it creates a new Data table with only two attributes.
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/ColumnFilter-result-01.PNG)
5. Change the type of `Event Attribute#Costs` into integer with node **String To Number**. 
6. Use **Rule Engine** to add cost category to the Data Table, which enables the usage of **Decision Tree Learner**. 
 * Search **Rule Engine** with Node Repository. **Rule Engine** takes the defined rules given from the user during configuration. Those rules are then applied to each row and the corresponding outputs are added to each row if the rules match. Details can be checked on its node description. One video on it can be found in this [link](https://www.knime.com/knime-introductory-course/chapter3/section4/data-manipulation-numbers-strings-rules).
 * Connect it with the output of **String TO Number**. 
 * Configure the node with settings. 
`If the cost < 200, it is low; else, high.`
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/RuleEngine-configuration-01.PNG)
 * After execution, it results in Data table shown below. 
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/RuleEngine-result-01.PNG)
7. Discover the relation of costs and activity with node **Decision Tree Learner** 
 * Search and drag the node **Decision Tree Learner** into KNIME
 * Configure the node with the following configuration.
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/DecisionTree-configuration-01.PNG)
 * Execute the nodes, it has two views to show the graphical result. 
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/DecisionTree-result-simple.PNG)
The complex model 
![image](https://github.com/pm4knime/pm4knime-document/raw/master/images/DecisionTree-result-complex.PNG)

The decision tree shows the activity `register request` costs low, while `reinitiate request` costs high. 
Could you find other relations?? 