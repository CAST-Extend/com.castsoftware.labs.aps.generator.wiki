Welcome to the com.castsoftware.labs.aps.generator wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        

The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
   - [Use Cases](#usecases)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Source Preprocessing](#preprocessing)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This extension adds support for **Microfocus APS generator** source code.  
It modelize the main artifacts as following.
APS Application Definition file
APS Data definition file
APS Program file
APS Report file
APS Screen File
APS DDI Source file
APS User Macros

<a name="situation"></a>
# In what situation should you install this extension?
When your  application use Microfocus APS Generator.
You want links between these components and the cobol code.  

<a name="usecases"></a>
## Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits. Imaging is supported.
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)| 

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility
This extension is compatible with **all AIP versions 8.3.x**  


<a name="supporteddbms"></a>
# Supported DBMS servers (for Quality Rules)  

For memory : 
Oracle (SQL procedures in v0.5.0).   
CSS 2, 3 and 4 : TOBE.   

<a name="configuration"></a>
# Configuration instructions
Once registered, this extension is integrated into a manual process of a Universal Analysis.  

<a name="operation"></a>
# Operation instructions
<a name="preparation"></a>
## Source preparation and analysis configuration instructions

Source code should be delivered into separate folders for each type.

The source code need to be delivered in ASCII or UTF-8 encoding.
Each program / panel / report should come into a separate source files* with the following file extensions (they will be set by the preprocessor):   

| Source Type         | Required Extension|  Mandatory/Optional |  Comment                                                   |
| ------------------- | ----------------- |  ------------------ | ---------------------------------------------------------- |
| APS Appl Definition file    | *.AAP             |                     | See below sample screen-shot                               |
| APS Data      | *.ADS            |  Optional           | See below sample screen-shot                               |
| APS Program file     | *.APG           |  Optional           | See below sample screen-shot                               |
| APS Report | *.ARP             |                     | See below sample screen-shot                               |
| APS Screen | *.ASC            |                     | See below sample screen-shot                               |
| APS DDI | *.ADD            |                     | See below sample screen-shot                               |
| APS User Macros | *.AMC            |                     | See below sample screen-shot                               |


<a name="preprocessing "></a>
## Preprocessing  
Preprocessing with start_appl.py is required to get correct results.   

Create manually a **single Analysis Unit** for all the languages and select the **root** of source code in **Deploy folder**.  
CAST-MS screen-shot:   
![CMS AU](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/Create%20UA%20AU%20with%202%20languages.png)

<a name="analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
* The Universal Ananalyzer engine will run on the selected source code, and save objects in the Analysis Service.  
  * This task produces a log file, important to check.             

<a name="checks"></a>
## Checks to be performed upon analysis    

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Error should be fixed.
  * Warning messages should be explained or fixed         
  * Sample potential Warning messages:   
  `GUID duplicate found  Warning can be ignored.   


* Check Analysis Unit content
  * Check at least that the **AU content** has a reasonable number of APS Microfocus APS Generator objects, in line with the source code delivered.    
![AU content](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/AU%20content.png) 


- Use **UA Assistant** tool, Preview feature to test interactively a few source files (preprocessed ones).
- Adapt the LanguagePattern.xml's regexp if needed.   

<a name="expect"></a>
# What results can you expect?
Custom objects will be created in Analysis Service as follow:

<a name="objects"></a>
## List of custom objects
| ID          | Custom object type    | 
| ------------|:--------:|:----------------------|
| 3806005     | CallTo_APS_PROG_DEFN         |
| 3806006     | CallTo_APS_AMC_DEFN       |
| 3806007     | CallTo_APS_SCREEN           |
| 3806008     |  CallTo_APS_DATA_DEFN          |
| 3806009     |  CallTo_APSDDISRC      |
| 3806010     | CallTo_APS_RPT_DEFN         |
| 3809004     | APS_AMC_DEFN         |
| 3806004     | APS_APPL_DEFN           |
| 3804005     | APS_SCREEN_DEFN          |
| 3804006     | APS_SCREEN      |
| 3808004     |APS_DATA_DEFN      |
| 3803005     |APS_DDI_DEFN      |
| 3803006     | APSVSAM     |
| 3803007     |  APSVSAMDataview    |
| 3803008     |APSIMSDBD      |
| 3803009     |   APSIMSPSB   |
| 3805004     | APS_PROG_DEFN     |
| 3805006     |    APS_RPT_DEFN  |

<a name="links"></a>
## List of links between custom objects
| link type       | Caller type     | Callee type     | Detection pattern (as of v1.1.0)                                | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| callLink        | IDEAL Program   |  IDEAL Program  | USES-PROGRAM aProgram     (link removed since v1.2.1)           |
| callLink        | IDEAL Program   |  Cobol/Assembler/PLI Programs  | Matching Ideal Program(With Only PARAMETER-DATA) names with Cobol/ASM/PLI Programs          |
| callGotoLink    | IDEAL Program   |  1st IDEAL Procedure| 1st Procedure defined in the Ideal Program                  |
| callProgLink    | IDEAL Procedure |  IDEAL Program  | CALL aProgram                                                   |
| accessExecLink  | IDEAL Procedure |  IDEAL Procedure| DO aProcedure                                                   |
| includeLink     | IDEAL Program   |  IDEAL Panel    | USES-PANEL aPanel                                               |
| includeLink     | IDEAL Program   |  IDEAL Report   | USES-REPORT aReport                                             |
| accessWriteLink | IDEAL Procedure |  IDEAL Report   | PRODUCE aReport                                                 |
| useSelectLink   | IDEAL Program/IDEAL Procedure| DATACOM DataView |  CAST_READ_ACCESS*                                |
| useInsertLink   | IDEAL Procedure  |  DATACOM DataView | FOR[ \t]+NEW[ \t] aDataView                                  |
| useUpdateLink   | IDEAL Procedure  |  DATACOM DataView | CAST_WRITE_ACCESS*                                           |
| referLink       | IDEAL Procedure  |  DATACOM DataView | USES-DATAVIEW aDataView (link removed since v1.2.1)          |
| referLink (TO BE changed)       | IDEAL Procedure  |  DATACOM DataView | FOR[ \t]+(THE)*[ \t]*(FIRST|EACH)            |
| monitorLink     | IDEAL Procedure  |  DATACOM Key      | CAST_USE_INDEX*                                              |
| useSelectLink   | DATACOM DataView |  DATACOM Table    | -BTG ELEMENT, aTable                                         |
| useLink         | DATACOM DataView |  DATACOM Database | WIP, not yet implemented                                     |

BEGIN_PROGRAM and END_PROGRAM : these are the tags inserted by CAST preprocessor  to help the UA engine.       

<a name="graphical"></a>
## Sample graphical view in Enlighten
![3 programs](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/GV%20-%20call%20to%20program.png)

![Same with escalated links](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/main/GV%20-%20call%20to%20program%20escalated.png) 

![JCL_to_IDEAL](https://github.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/blob/main/JCL_to_IDEAL.png)


![Ideal_Program_Main_Procedure](https://github.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/blob/main/Ideal_Program_To_Ideal_MainProcedure.png)

![Ideal_to_cobol](https://github.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/blob/main/Ideal_to_Cobol.JPG)

![Ideal_to_Asm](https://github.com/CAST-Extend/com.castsoftware.uc.ca.ideal.and.datacom/blob/main/Ideal_to_Asm.JPG)

<a name="rules"></a>
## List of quality rules 

None


<a name="knownIssues"></a>
# Known issues
None

<a name="limitations"></a>
None
<a name="rn"></a>
# Release Notes
## Version 1.0.0