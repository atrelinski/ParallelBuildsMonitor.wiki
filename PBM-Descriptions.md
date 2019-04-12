# 1) VSIX Schema:
https://docs.microsoft.com/en-us/visualstudio/extensibility/vsix-extension-schema-2-0-reference?view=vs-2017


## Description:
CURRENT: This Visual Studio extension vizualizes compilation process in form of horizontal bars diagram

UPDATED: Visualizes compilation process, with project dependencies, critical path and timings in Gantt chart and .csv form.


## Tags:
100 chars max

CURRENT: "none"

UPDATED: Compile, Build, Performance, Dependency, Critical Path, Gantt graph, Times, Total Time


## More Info URL:
CURRENT: "none"

UPDATED: https://marketplace.visualstudio.com/items?itemName=ivson4.ParallelBuildsMonitor-18691


# 2) Market Place
https://marketplace.visualstudio.com/items?itemName=ivson4.ParallelBuildsMonitor-18691

## Summary:
Need to be short begining the most important due to:
https://marketplace.visualstudio.com/search?target=VS&category=Tools&vsVersion=&subCategory=Build&sortBy=Downloads

CURRENT: This Visual Studio extension vizualizes compilation process in form of horizontal bars diagram

UPDATED: Visualizes compilation process, with project dependencies, critical path and timings in Gantt chart and .csv form.



## Categories:
CURRENT: Tools, Build,

UPDATED: Tools, Build, Performance, Other

A lot of similar extensions are also in "Other" category, so let's add it.



## Overview:
CURRENT: 
Parallel Builds Monitor window is available from menu: View->Other Windows->Parallel Builds Monitor.

This Visual Studio extension vizualizes compilation process in form of horizontal bars diagram. It allows you to compare build times of projects compiled concurently and optimize number of parallel builds.

It may be also used to check the current build status much easier than in Output window.


UPDATED: 

Parallel Builds Monitor is professional tool to track bottlenecks of Build process.

Main features are:
- live Gantt chart
- CPU and HDD Usage graphs
- Critical Path for build (project dependencies)
- Save graph as .png and .csv
- Show Elapsed Times for projects and whole compilation

![](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/pbm.PNG)

INSTALLATION:
1) Install Parallel Builds Monitor through Extensions and Updates in Visual Studio (in Tools menu) or by downloading from here and installing.
2) Show Parallel Builds Monitor by clicking: Visual Studio->Menu->View->Other Windows->Parallel Builds Monitor.



BUILD TIMING:

"Build Timing" option is feature that provide much more detailed info about time about steps of compilation process. It is available only for C++ projects and English version of Visual Studio.
It provide information about such steps like:
- compilation time
- linking time
- time spend on pre-build and post-build step
- and about 17th other steps that impact compilation process

![](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/BuildTimingCsv.png)

To have "Build Timing" times in report you must turn on Build Timing option by selecting: Menu Tools → Options → Projects and Solutions → VC++ Project Settings → Build Timing in Visual Studio.

