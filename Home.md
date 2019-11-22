Welcome to the com.castsoftware.uc.nlog.blackboxes wiki!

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
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)

<a name="introduction"></a>
# Introduction 
This extension provides a blackbox file defining logging methods as target for **CWE-117: Avoid Log forging vulnerabilities** as well as for C/S link resolution inside the .NET analyzer.

<a name="situation"></a>
# In what situation should you install this extension?
When your .NET application uses NLog to write to log files.    

How can one notice such a configuration is required ?
When a NLog method is listed (or not) in the **.Net analysis log** in following 3 sections of log:    
DOTNET.0057:Starting to look for external link entry points (dataflow mode) for Sql access     
DOTNET.0057:Starting to look for external link entry points (dataflow mode) for Linq to Dataset access      
Starting to look for devirtualization entry points (User Defined methods)     

No implementation found for method "[nlog.fwe.csproj]NLog.Logger.Info([mscorlib]System.String)" at ...     

Note: Message 'No implementation found for method' meaning neither implementation **nor definition**, that is the external method is undefined, with consequnence in the searches...           

And same for **Security Analyzer log**, with following same messages:     
INFO  Method without neither implementation nor definition:    
...    
[nlog.fwe.csproj]NLog.Logger.Info([mscorlib]System.String)      
[nlog.fwe.csproj]NLog.Logger.ErrorException([mscorlib]System.String,[mscorlib]System.Exception)      
[nlog.fwe.csproj]NLog.Logger.Error([mscorlib]System.String,[mscorlib]System.Exception)     
[nlog.fwe.csproj]NLog.Logger.Error([mscorlib]System.String)        
[nlog.fwe.csproj]NLog.Logger.Warn([mscorlib]System.String)     
   

List of supported libraries and classes (partial support) for the last release :    

| Library name             | namespace or class               | promoted in AIP since V. |
| -------------------------|:-------------------------------- |:------------------------ |
| NLog                     | 6 x 47 methods of interface NLog.ILogger    | not yet       |


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **`nlog_2.1.0`** (version will vary) has been loaded correctly as follow:              

2019-11-22 15:57:59,545 [1] INFO  Adding blackbox C:\ProgramData\CAST\CAST\8.3\blackboxes\CPO\NLog.parame-WIP-.blackbox.xml
2019-11-22 15:57:59,548 [1] INFO  Validating nlog_2.2.0        


2) Check that the search **Process flaw 16 of 20: Log Forging** has couple of entrypoints (the number of calls to logging target methods (info, warn, debug, fatal, verbose, ...). This is the number of flaw searches.     
**`Tested= 0 entrypoints, Found= 0 flaws`**     would be the sign that either the application does not use NLog directly, or that the blackbox did not apply correctly.


<a name="expect"></a>
# What results can you expect?

Flaw search for QR "Avoid Log forging vulnerabilities" will be enabled for .NET applications using NLog library.     
Indeed, on-the-fly blackboxing is aware of these methods, but accurate C/S links and devirtualization was not.     

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- methods other than logging task should be defined as collection  
- complex signatures (see comments in .blackbox.xml file) not yet defined      


## Release Notes

## Version 2.1.0 Release Notes
*  Private version, unpublished     
*  Defines 78 target methods for LogForging : Debug x13, Error x13, Fatal x13 Info x13, Trace x13, Warn x13.

## Version 2.2.0 Release Notes
* Initial publication, after DataflowRunner 8.3.17 test : a little better (160 versus 156 entrypoints) than the blackboxing on-the-fly for CPO application     
* Defines 6 x 47 = 282 target methods for LogForging, for interface ILogger    

