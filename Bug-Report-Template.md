This section provides the Email template to report bugs on PM4KNIME, aiming to benefit the easy communication and clear problem report. Before you report bugs, please make sure your current version the newest. To use the newest version, update or install it with the [instruction](https://github.com/pm4knime/pm4knime-document/wiki/Installation-Instructions).  

## PM4KNIME bug report in Email 
Email address: kefang.ding@pads.rwth-aachen.de

node ##XXX Node## with exception `Exception X`
#### The Exception Screenshot is: 
.....
#### The Example workflow is: 
 ......
#### More information in my KNIME Log: 
.....

Given one concrete example, the bug report on the node **Alignment Based Replayer(Default)** with exception `NullPointerException`. 

### PM4KNIME bug report 
node **Alignment Based Replayer(Default)** with exception `NullPointerException` 
#### The Exception Screenshot is: 
![Exception screen shot](https://github.com/pm4knime/pm4knime-document/raw/master/bugreports/BugReport-screenshot-01.png)
#### The Example workflow is: 
To do it, we need to export the workflow through the operation:
Click Workflow ==> Export KNIME Worflow ==> Choose path ==> Upload as an attachment.
![Export workflow](https://github.com/pm4knime/pm4knime-document/raw/master/bugreports/KNIME-export-wf.png)
#### More information in my KNIME Log: 
To find the knime.log which records the exception information during running KNIME, we can find the location from **KNIME Console** shown below.
![Export workflow](https://github.com/pm4knime/pm4knime-document/raw/master/bugreports/BugReport-defaultReplayer.png)
After finding the knime.log, add it as one attachment to Email. 

## PM4KNIME bug report in Github
Following the guide in github [how to create issue](https://help.github.com/en/github/managing-your-work-on-github/creating-an-issue), the steps to report bugs on pm4knime can be done with opening issue on the pm4knime/pm4knime-development. Concrete steps are:
1. Go to issue page of pm4knime/pm4knime-development

2. Create a new issue with clicking on "New issue"

3. Report the bug with the same template like in Email. 
#### The Exception Screenshot is: 
Drag the saved screenshot into the issue dialog. It will upload automatically. 
#### The Example workflow is: 
It can **not** be uploaded currently!!
#### More information in my KNIME Log: 
Drag the saved log into the issue dialog. It will upload automatically. 

Any report is welcome and will be take seriously. 