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


This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4| PG On Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 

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

| Source Type         | Required Extension|  Mandatory/Optional |  
| ------------------- | ----------------- |  ------------------ |
| APS Appl Definition file    | *.AAP             |                     | 
| APS Data      | *.ADS            |  |
| APS Program file     | *.APG           |  | 
| APS Report | *.ARP             |                     | 
| APS Screen | *.ASC            |                     | 
| APS DDI | *.ADD            |                     |
| APS User Macros | *.AMC            |                     | 


<a name="preprocessing "></a>
## Preprocessing  
Preprocessing with start_appl.py is required to get correct results.   

Create manually a **single Analysis Unit** for all the languages and select the **root** of source code in **Deploy folder**.  
CAST-MS screen-shot:   
![CMS AU](https://github.com/CAST-Extend/com.castsoftware.labs.aps.generator/blob/main/AU%20Selection.JPG)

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
![AU content](https://github.com/CAST-Extend/com.castsoftware.labs.aps.generator/blob/main/APS_generator_AU_Content.JPG) 


- Use **UA Assistant** tool, Preview feature to test interactively a few source files (preprocessed ones).
- Adapt the LanguagePattern.xml's regexp if needed.   

<a name="expect"></a>
# What results can you expect?
Custom objects will be created in Analysis Service as follow:

<a name="objects"></a>
## List of custom objects
| ID          | Custom object type    | 
| ------------|----------------------|
| 3806005     | CallTo_APS_PROG_DEFN|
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
| link type| Caller type     | Callee type     | Detection pattern (as of v1.1.0)    | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| callLink | APS_APPL_DEFN   |  CallTo_APS_PROG_DEFN  | Call from Application definition file to APS Program|
| callLink | APS_APPL_DEFN	 |  CallTo_APS_SCREEN  | Call from Application definition file to APS Screen|
| callLink	      | APS_APPL_DEFN	 |  CallTo_APS_RPT_DEFN| Call from Application definition file to APS Report|
| callLink	      | APS_APPL_DEFN	 |  CallTo_APS_DATA_DEFN  | Call from Application definition file to APS Data     |
| callLink	      | APS_APPL_DEFN	 |  CallTo_APSDDISRC| Call from Application definition file to APS DDI Source file    |
| callLink	      | APS_APPL_DEFN	 |  CallTo_APS_AMC_DEFN    | Call from Application definition file to APS User Macros |
| matchLink     | Cobol Program	 |  APS VSAM  | Match Link between Cobol Program and APS Vsam|
| matchLink  	| APS_PROG_DEFN	 |  Cobol Program  | Match Link between APS Program and Cobol Program   |
| callLink   | CallTo_APS_PROG_DEFN| APS_PROG_DEFN |  Call from CallTo_APS_PROG_DEFN to APS Program    |
| callLink   | CallTo_APS_AMC_DEFN  |  APS_AMC_DEFN | Call from CallTo_APS_AMC_DEFN to APS User Macros      |
| callLink   | CallTo_APSDDISRC  |  APSDDISRC | Call from CallTo_APSDDISRC to APS DDI Source file       |
| callLink   | CallTo_APS_DATA_DEFN  |  APS_DATA_DEFN | Call from CallTo_APS_DATA_DEFN to APS_DATA_DEFN |
| callLink   | CallTo_APS_AMC_DEFN |  APS_AMC_DEFN    | Call from CallTo_APS_AMC_DEFN to APS_AMC_DEFN|
| accessReadLink   | CallTo_APS_SCREEN  |  APS_SCREEN | accessReadLink between CallTo_APS_SCREEN andAPS_SCREEN|
| accessWriteLink   | CallTo_APS_SCREEN  |  APS_SCREEN | accessWriteLink between CallTo_APS_SCREEN and    APS_SCREEN|
| accessLink   | CallTo_APS_SCREEN  |  APS_SCREEN | accessLink between CallTo_APS_SCREEN and    APS_SCREEN|
| callLink   | CallTo_APS_RPT_DEFN  |  APSRPT | Call from callLink to APS Report   |

BEGIN_PROGRAM and END_PROGRAM : these are the tags inserted by CAST preprocessor  to help the UA engine.       

<a name="graphical"></a>
## Sample graphical view in Enlighten
![Complete_Flow](https://github.com/CAST-Extend/com.castsoftware.labs.aps.generator/blob/main/APS%20Generator%20complete%20flow.JPG)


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
Initial version created by Labs Community.
## Version 1.0.1
Updated Pre processor script
## Version 1.0.2
Updated Pre processor script

## Version 1.0.3
Added Linux compatibility