Python extension in KNIME enables the python scripting. By importing python environment with different packages, it allows the python execution in such environments.  In a personal view, the configuration is the most complex part to import the Python scripting. After this, in the Python extension nodes, python scripts are like the normal ones. In this demo, we shows two parts of the Python usages. One is the basic Python scripting, the other focuses on the integration of pm4py into KNIME. 

First, to configure Python in KNIME by following this steps in the [link](https://docs.knime.com/2018-12/python_installation_guide/index.html). In brief summary, those steps are in need. 
1. Download and install Python with miniconda or Annaconda. 
Minicanda is chosen to benefit the integration of pm4py. The installation steps are the same as pm4py in this [link](http://pm4py.pads.rwth-aachen.de/installation/).
2. [Install the Python Extension in KNIME](https://docs.knime.com/2018-12/python_installation_guide/index.html#_installation) 
  > File=> Install KNIME Extension => Search Python Extension => Install
 
3. [Set the Python Environment](https://docs.knime.com/2018-12/python_installation_guide/index.html#_configure_the_knime_python_integration).  
 > File=>Perference => Search Python => Use the created env for pm4py. 

### the normal python scripting in KNIME, similarly like Java Snippet. 
[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-advanced-python-programming.PNG | width=400px| height=150px]]
A concrete workflow is shown in the next figure. 
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-advanced-python-programming-wf.PNG)

To create this workflow, those steps are in need:
1. Download the dataset `chapter_1` from the github [link](https://github.com/pm4knime/pm4knime-document/blob/master/dataset/chapter_1.zip) and extract it to get the CSV file `running-example.csv`.
2. Import CSV into KNIME with node **CSV Reader**.
3. Use node **Python Script** to add a category to the Data table. 
 * Configure the node **Python Script** with settings

```python
# Copy input to output
costValues = input_table['Costs']
print(costValues.mean())

print( len(costValues))
print("begin")
ctg = list()

for idx in range(0, len(costValues)) :
	# print(costValues[idx])
	if costValues[idx] > 250 :
		ctg.append("high")
	elif costValues[idx] > 100 :
		ctg.append("medium")
	else:  
		ctg.append("low")

print(len(ctg))
input_table['category'] = ctg

output_table = input_table.copy()
```

![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/PythonScript-configuration-01.PNG)

After execution, it outputs the result
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/PythonScript-result-01.PNG)

### Python scripting with pm4py
The task is to use the pm4py for process discovery. 
[[https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-advanced-python-programming-02.PNG | width=400px| height=150px]]
To simplify the workflow, the input and output are enclosed in Python Script. In this way, the concrete workflow looks like this. 
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/demo-advanced-python-programming-02-wf.PNG)

1. Drag node **Python Source** into KNIME 
2. Configure it like the following

```python
from pandas import DataFrame
from pm4py.algo.discovery.alpha import factory as alpha_miner
from pm4py.objects.log.importer.xes import factory as xes_importer
from pm4py.visualization.petrinet import factory as vis_factory
# Create empty table
output_table = DataFrame()

log = xes_importer.import_log('E:\\Datasets\\PM4KNIME\\Dataset\\Chapter_1\\running-example.xes')
net, initial_marking, final_marking = alpha_miner.apply(log)
gviz = vis_factory.apply(net, initial_marking, final_marking)
vis_factory.view(gviz)
```

 ![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/PythonSouce-configuration-01.PNG)
 
3. Execute the workflow, output the view of generated process model.
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/PythonSouce-result-01.PNG)

Here only the simply ussage case is shown to integrate pm4py into KNIME. Anyway, it is an interesting task and needs more exploration later. 
