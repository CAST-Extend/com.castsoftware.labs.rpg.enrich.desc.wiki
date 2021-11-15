Welcome to the com.castsoftware.labs.rpg.enrich.desc wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)

<a name="introduction"></a>
# Introduction 
This extension provides enrichment of RPG objects for application running on IBM i.   

<a name="situation"></a>
# In what situation should you install this extension?
When your application contains RPG , CLP programs running on IBM i (aka AS/400, System i), and target use case is Knowledge Discovery with CAST Imaging.   An extra information, brought in a CSV file can be added to enrich the properties of RPG objects (Programs, Printer files, Display files, Physical files, Logical files, ...).    
  


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions 8.3.3 and above. And will be also in future versions.   
It has been tested with AIP 8.3.36 and AIP 8.3.39.   
It relies on Extension SDK.    

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS 3 | CSS 4| PostgreSQL 10+ on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.  
This configuration is plug-and-play. 

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

Using command `Display File Description (DSPFD)`, **Extract** the list of RPG programs, Display Files, Printer Files, Physical Files, Logical Files, ... into a **CSV file with 3 columns**:   

| Column name       | type   | Description |
| ------------------|:------:|-------------|
| MLNAME            |char(10)|The member name.|
| MLSEU             |char(10)|The legacy SEU attribute column. See MLSEU2 for current value.| 
| MLMTXT            |char(50)|Member text description. This is the added property, when the MLNAME match a source file delivered and analyzed| 

Deliver RPG source files, SQL source files, and a CSV file extracted from IBM iSeries, and placed at the root of the source code delivery.      
Perform a normal SQL Analyzer analysis (Product extension), combined with a normal IBM RPG Analyzers analysis (Product extension).  

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
At End of analysis (SQL Analyzer and IBM RPG Analyzers will have already run), the Extension point End Application is launched.   
There the `com.castsoftware.labs.rpg.enrich.desc` extension will save PDM description taken from CSV file for the matching RPG objects of same name.  

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:   
Application Extension log : check for any syntax error   (Python Traceback) 
     this log is stored in Log folder, along with the RPG and Mainframe jobs logs  

Application Extension log location (when run from CMS):
![CMS execute Analysis task dialog](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.tools.for.ibm.i/main/Run_analysis_pointer_to_log.png)

Sample log with correct execution and object matched   
screen-shot to add.   


<a name="expect"></a>
# What results can you expect?
New properties named "PDM description" will be created for each objects stored as a member in iSeries libraries.  

<a name="links"></a>
## List of links between custom objects

Not applicable. 

<a name="graphical"></a>
## Sample graphical view in Enlighten

Not applicable.   

<a name="rules"></a>
## List of quality rules
none


<a name="KnownIssues"></a>
# Known issues

- none.         

<a name="Limitations"></a>
# Limitations and potential enhancements

- Object matching : assumption is made that **all object have a unique name**.  i.e. a Physical File won't have the same name as an RPG IV Program.   
- CSV search : search is limited to the root of the deploy folder   
- CSV Delimiter must be ';'  

<a name="RN"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version - KO  

## Version 1.0.1 Release Notes
* Bug Fix to prevent a Traceback 

## Version 1.0.2 Release Notes
* CSV file searched recursively - KO in env #2   

## Version 1.0.3 Release Notes
* Tested successfully on 2 different environments.    