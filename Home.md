# Planned changes
List of planned changes to PBM
Random order


## 1) Copy to Clipboard
![CopyToClipboard](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/CopyToClipboard.png)


## 2) Sorting
![Sorting](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/Sorting.png)


## 3) Solution name in saved file name
![SlnInSavedFile](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/SlnInSavedFile.png)


## 4) Save as .csv
![SaveAsCsv](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/SaveAsCsv.png)


## 5) Shortcuts
![KeyBoardShortcuts](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/KeyBoardShortcuts.png)


## 6) Dark theme for menu


## 7) Menu as standard menu not as pop-up context menu


## 8) Marking critical path
Painting critical path in yellow color


## 9) Add Solution name and time to graph
![AddSolutionNameAndTimeInFirstRow](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/AddSolutionNameAndTimeInFirstRow.png)


## 10) Add tooltip explaining meaning done numbers
![Done](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/Done.png)


## 11) Add number of cores in CPU graph


## 12) Add average for HDD
Is it possible?


## 13) Add traditional/SSD info in HDD graph
Is it possible?


## 14) Showing "Build Timing" under tool tip
Menu Tools → Options → Projects and Solutions → VC++ Project Settings → Build Timing should work.
Mostly care about values:
- linking time
- compilation time
- post build step time
Not shown below

Build timing is:
```1>------ Rebuild All started: Project: junk-finddir, Configuration: Debug Win32 ------
1>C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\IDE\VC\VCTargets\Microsoft.Cpp.WindowsSDK.targets(46,5): error MSB8036: The Windows SDK version 10.0.16299.0 was not found. Install the required version of Windows SDK or change the SDK version in the project property pages or by right-clicking the solution and selecting "Retarget solution".
1>Done building project "junk-finddir.vcxproj" -- FAILED.
1>
1>Project Performance Summary:
1>      160 ms  C:\Nauka\junk-finddir\junk-finddir\junk-finddir.vcxproj   1 calls
1>
1>Target Performance Summary:
1>        0 ms  BeforeCppClean                             1 calls
1>        0 ms  BeforeResolveReferences                    1 calls
1>        0 ms  _PrepareForReferenceResolution             1 calls
1>        0 ms  _PrepareForBuild                           1 calls
1>        0 ms  Clean                                      1 calls
1>        0 ms  CppClean                                   1 calls
1>        0 ms  PGInstrumentedClean                        1 calls
1>        0 ms  AfterCppClean                              1 calls
1>        0 ms  GetResolvedWinMD                           1 calls
1>        0 ms  PlatformPrepareForBuild                    1 calls
1>        0 ms  AfterClean                                 1 calls
1>        0 ms  CleanPublishFolder                         1 calls
1>        0 ms  PrepareProjectReferences                   1 calls
1>        0 ms  _SplitProjectReferencesByFileExistence     1 calls
1>        0 ms  BeforeClean                                1 calls
1>        0 ms  BeforeRebuild                              1 calls
1>        0 ms  CleanReferencedProjects                    1 calls
1>        0 ms  GetReferenceAssemblyPaths                  1 calls
1>        1 ms  GetFrameworkPaths                          1 calls
1>        2 ms  _GetProjectReferenceTargetFrameworkProperties   1 calls
1>        2 ms  AssignProjectConfiguration                 1 calls
1>        2 ms  _PrepareForRebuild                         1 calls
1>        2 ms  SetBuildDefaultEnvironmentVariables        1 calls
1>        4 ms  _PrepareForClean                           1 calls
1>        6 ms  CoreClean                                  1 calls
1>        8 ms  SetTelemetryEnvironmentVariables           1 calls
1>       21 ms  _CheckWindowsSDKInstalled                  1 calls
1>       26 ms  ResolveProjectReferences                   1 calls
1>       41 ms  CoreCppClean                               1 calls
1>       42 ms  _CheckForInvalidConfigurationAndPlatform   1 calls
1>
1>Task Performance Summary:
1>        0 ms  ReadLinesFromFile                          1 calls
1>        0 ms  RemoveDuplicates                           1 calls
1>        1 ms  AssignProjectConfiguration                 1 calls
1>        1 ms  MakeDir                                    2 calls
1>        1 ms  MSBuild                                    1 calls
1>        1 ms  FindUnderPath                              2 calls
1>        2 ms  Delete                                     4 calls
1>        3 ms  WriteLinesToFile                           2 calls
1>        3 ms  Message                                    2 calls
1>        4 ms  SetEnv                                     7 calls
1>       20 ms  VCMessage                                  1 calls
1>       38 ms  CppClean                                   1 calls
========== Rebuild All: 0 succeeded, 1 failed, 0 skipped ==========
```

## 15) Saving "Build Timing" to csv
See point "Showing "Build Timing" under tool tip"




