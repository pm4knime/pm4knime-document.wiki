# Installation Instructions
KNIME is installed at first to enable PM4KNIME usage. After installing KNIME, the PM4KNIME as one KNIME extension is installed separately by giving a link. KNIME Server supports workflow sharing and cooperation in KNIME, its use and installation are optional in this project.
#### ATTENTION!! 
If this is not your first time to install PM4KNIME, due to the modification of update site changes, some old update sites become invalid. Please make sure to delete those invalid update sites at first; Otherwise, there will be errors during installation or the installation is stuck. 

## KNIME Analaytic Platform Installation
This is the installation for the normal user of pm4knime. 
* [KNIME](https://www.knime.org) version 4.0 or higher 
The KNIME installation can be found in https://www.knime.com/installation. It includes three steps:
  * [Step 1](https://www.knime.org):  asks for the registration on KNIME to support future updates and help. You can skip it and go directly to 
  * [Step 2](https://www.knime.com/downloads/download-knime) : download the version for Windows 64x in default.
  * [Step 3](https://www.knime.com/next-steps): some guides on the basic usage on KNIME. After reading this instruction, you should be able to create a workflow in KNIME, and read CSV file into KNIME.

## PM4KNIME installation
The general installation for KNIME extension is described in the [link](https://www.knime.com/downloads/update). 
Here, we briefly specify those steps for PM4KNIME extension. 
 1. Goto **Help** > **Install new software..**, after running KNIME.
 2. Press **add** button, open Dialog **Add Repository**.
 3. Set the installation location for PM4KNIME.  
    As explained in the KNIME [link](https://www.knime.com/downloads/update), there are two ways to install community extension, one is with **url**, the other is with **local**. Because PM4KNIME is available on KNIME community, so we can use the default update site in KNIME, which is also shown in the screenshot.  
  KNIME Community Extension(Experimental) :  http://update.knime.com/community-contributions/4.1 

![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/PM4KNIME-set-community-extension-website.png)

If this website is not listed in "Available Software Sites", you can add the community experimental website by clicking on Add in the right panel and choosing  
 * **URL** installation
   1. Set Name = KNIME Community Extension(Experiemental)
   2. Set Location = `http://update.knime.com/community-contributions/4.1`
   3. Click "OK" to return the previous dialog **Available Software**   

 4. Click **Work with** to select the download location created before. Sometimes, 
it takes some time to show the extension from the location.  
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/PM4KNIME-install-feature.png)
 5. Follow the installation by clicking next.
 6. With **Security Warning**, click **install anyway** to continue the installation.
 7. Restart KNIME

### PM4KNIME Updates and Uninstall
After installation of PM4KNIME, if there is a new version available, it is recommended to update the installed version. The update can be done into ways:
 * With all updates into KNIME
  1. **File** > **Update KNIME**. It lists all the extensions for updates. Sometimes, it takes a long time to show.
  2. Choose PM4KNIME to update.
 * Specific update for PM4KNIME and Uninstallation
  1. **File** >  **Install KNIME Extension** 
  2. Choose the **what is already installed ** and click on it. It shows the installed extensions in KNIME.
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/PM4KNIME-update.png)

  3. Choose pm4knime Feature. At the bottom, three options are shown, **Update**, **Uninstall** and **Properties**.
  4. Click on **Update** and follow the instructions later to update PM4KNIME.  or
  5. Click on **Uninstall** and follow the instructions later to uninstall PM4KNIME. 

### Extension Screenshot
After restarting KNIME, if installation succeeds, it shows one category `Process Mining` in **Node Repository**. By clicking on the name, we can get an overview of this extension PM4KNIME. 
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/PM4KNIME-category-inKNIME.PNG)
On the right part of the KNIME, some details information is given on the `Process Mining`. 
![image](https://github.com/pm4knime/pm4knime-document/blob/master/images/pm4knime-category-description.PNG)

## KNIME Server Installation
### Requirments:
* academic license 
 to get the academic license, we need to provide the KNIME team with
  * Mac address of Computer
  * Contact person information, email address

### Knowledge
* to install KNIME Server, it is better to use a normal account, different as I thought before.  
* in the license there is one limit on the user number. Currently, the limit is 5.  The exact meaning is:
 * only 5 active users are allowed to log in KNIME Server. 
 * more than 5 users are allowed to register in KNIME Server
 * the active state of one user is marked since he/she logs in KNIME Server. It will turn into idle after one week.
*  there is also the possibility to apply for a license without 5 user limit. But at first, notated by people here, Let us start with 5. 
* the license is valid for one year. Before they expire, We need to contact KNIME team again to update the license. 
