# Known issues
#### A) Double new lines in ReleaseNotes.txt when accessing through VS -> Extensions
#### B) Missing GettingStarted.txt when accessing through VS -> Extensions
#### C) On some machines SDD/Rotational detection maybe is not working (no prof for this, just need to check)
#### D) Fix CPU inconsistency. In header there is "Cores: 2" in summary there is "Done (53% of 4 CPUs)"
#### E) Debug.Assert(false, "Missing project in finishedBuilds collection. Critical path will be drawn incorrectly!") followed by exception when: 1) Open VS 2) Start rebuild 3) Activate PBM window

.


# Planned changes to v1.8
Goal for v1.8 is: *A) Save reports for comparison after improvements B) Reveal bottlenecks and their causes*

List of planned changes to PBM in Random order


***


## 1) DONE: Create unit test to cover whole save to .csv


## 2) Create unit test to cover whole save to .png
Is it possible?


## 3) DONE: Solution name in saved file name
![SlnInSavedFile](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/SlnInSavedFile.png)


## 4) DONE: Save Critical Path to .csv
![SaveAsCsv](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/SaveAsCsv.png)


## 5) DONE: Dark theme for menu


## 6) DONE: Marking critical path
Painting critical path in yellow color


## 7) DONE: Add Solution name and time to graph
![AddSolutionNameAndTimeInFirstRow](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/AddSolutionNameAndTimeInFirstRow.png)


## 8) DONE: Add number of cores in CPU graph


## 9) DONE: Add traditional/SSD info in HDD graph


## 10) Verify if plugin doesn't slowdown build
Partially done. 1.7+ doesn't slow more than 1.7 (verified 2019-01-01)


## 11) DONE: Collecting CPU and HDD performance points in constant time intervals
Done in 1.7+ at 2019-01-01


## 12) Remove trailing zeros (0) in front of build project order number (e.g. "001>")


## 13) Run "Code Analysis" and fix errors/warnings


## 14) DONE: Better organize files and directories in Git


## 15) Update marketplace page


.

.

.

.


# Planned changes to v1.9
Goal for v1.9 is: *Usability and more data collection*

List of planned changes to PBM in Random order


***


## 1) Copy to Clipboard
![CopyToClipboard](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/CopyToClipboard.png)


## 2) Sorting
![Sorting](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/Sorting.png)


## 3) Save to .csv
- save projects build time
- save CPU and HDD performance data
- save all project dependencies

![SaveAsCsv](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/SaveAsCsv.png)


## 4) Shortcuts
![KeyBoardShortcuts](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/KeyBoardShortcuts.png)



## 5) Menu as standard menu not as pop-up context menu


## 6) Add tooltip explaining meaning "Done" numbers
![Done](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/Done.png)


## 7) Add average for HDD
Is it possible?


## 8) Showing "Build Timing" under tool tip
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
6>
6>Project Performance Summary:
6>        0 ms  H:\blablabla\bld\ZERO_CHECK.vcxproj   4 calls
6>    12720 ms  H:\blablabla\bld\submodules\VTK\ThirdParty\alglib\vtkalglib.vcxproj   1 calls
6>
6>Target Performance Summary:
6>        0 ms  _CheckForInvalidConfigurationAndPlatform   1 calls
6>        0 ms  MakeDirsForLib                             1 calls
6>        0 ms  ComputeReferenceLibInputs                  1 calls
6>        0 ms  ComputeLibInputsFromProject                1 calls
6>        0 ms  ComputeCLOutputs                           1 calls
6>        0 ms  ComputeRCGeneratedLibInputs                1 calls
6>        0 ms  ComputeRCOutputs                           1 calls
6>        0 ms  BeforeLib                                  1 calls
6>        0 ms  _ResourceCompile                           1 calls
6>        0 ms  AfterResourceCompile                       1 calls
6>        0 ms  BeforeResourceCompile                      1 calls
6>        0 ms  _ClCompile                                 1 calls
6>        0 ms  SelectClCompile                            1 calls
6>        0 ms  FixupCLCompileOptions                      1 calls
6>        0 ms  AfterRebuild                               1 calls
6>        0 ms  ComputeReferenceCLInput                    1 calls
6>        0 ms  ComputeCLInputPDBName                      1 calls
6>        0 ms  BeforeClCompile                            1 calls
6>        0 ms  BuildCompileTraverse                       1 calls
6>        0 ms  BuildGenerateSources                       1 calls
6>        0 ms  _BuildGenerateSourcesAction                1 calls
6>        0 ms  AfterBuildGenerateSources                  1 calls
6>        0 ms  DoLibOutputFilesMatch                      1 calls
6>        0 ms  _Midl                                      1 calls
6>        0 ms  PreLinkEvent                               1 calls
6>        0 ms  BuildLinkTraverse                          1 calls
6>        0 ms  Build                                      1 calls
6>        0 ms  FinalizeBuildStatus                        1 calls
6>        0 ms  AfterBuild                                 1 calls
6>        0 ms  BuildLink                                  1 calls
6>        0 ms  _BuildLinkAction                           1 calls
6>        0 ms  PostBuildEvent                             1 calls
6>        0 ms  PrepareForRun                              1 calls
6>        0 ms  CopyFilesToOutputDirectory                 1 calls
6>        0 ms  _CheckForCompileOutputs                    1 calls
6>        0 ms  _CopySourceItemsToOutputDirectory          1 calls
6>        0 ms  _Deploy                                    1 calls
6>        0 ms  _Appverifier                               1 calls
6>        0 ms  CreateSatelliteAssemblies                  1 calls
6>        0 ms  _GenerateSatelliteAssemblyInputs           1 calls
6>        0 ms  _BscMake                                   1 calls
6>        0 ms  ComputeCLCompileGeneratedSbrFiles          1 calls
6>        0 ms  ComputeCLCompileGeneratedXDCFiles          1 calls
6>        0 ms  RegisterOutput                             1 calls
6>        0 ms  _Manifest                                  1 calls
6>        0 ms  _ALink                                     1 calls
6>        0 ms  ComputeLegacyManifestEmbedding             1 calls
6>        0 ms  BuildCompile                               1 calls
6>        0 ms  AfterMidl                                  1 calls
6>        0 ms  WarnCompileDuplicatedFilename              1 calls
6>        0 ms  MakeDirsForMidl                            1 calls
6>        0 ms  GetReferenceAssemblyPaths                  1 calls
6>        0 ms  GetFrameworkPaths                          1 calls
6>        0 ms  ComputeMIDLGeneratedCompileInputs          1 calls
6>        0 ms  _RemoveNameMetadataFromProjectReferenceItems   1 calls
6>        0 ms  BeforeResolveReferences                    1 calls
6>        0 ms  _PrepareForReferenceResolution             1 calls
6>        0 ms  _PrepareForBuild                           1 calls
6>        0 ms  Clean                                      1 calls
6>        0 ms  CppClean                                   1 calls
6>        0 ms  AfterCppClean                              1 calls
6>        0 ms  BeforeCppClean                             1 calls
6>        0 ms  AfterClean                                 1 calls
6>        0 ms  CleanPublishFolder                         1 calls
6>        0 ms  CleanReferencedProjects                    1 calls
6>        0 ms  PrepareProjectReferences                   1 calls
6>        0 ms  _GetProjectReferenceTargetFrameworkProperties   1 calls
6>        0 ms  _SplitProjectReferencesByFileExistence     1 calls
6>        0 ms  AssignProjectConfiguration                 1 calls
6>        0 ms  CoreClean                                  1 calls
6>        0 ms  BeforeClean                                1 calls
6>        0 ms  _PrepareForClean                           1 calls
6>        0 ms  BeforeRebuild                              1 calls
6>        0 ms  _PrepareForRebuild                         1 calls
6>        0 ms  GetResolvedWinMD                           1 calls
6>        0 ms  PlatformPrepareForBuild                    1 calls
6>        0 ms  Rebuild                                    1 calls
6>        0 ms  PreBuildEvent                              1 calls
6>        0 ms  InitializeBuildStatus                      1 calls
6>        0 ms  AfterResolveReferences                     1 calls
6>        0 ms  ResolveAssemblyReferences                  1 calls
6>        0 ms  BuildGenerateSourcesTraverse               1 calls
6>        0 ms  ExpandSDKReferences                        1 calls
6>        0 ms  BeforeBuildGenerateSources                 1 calls
6>        0 ms  ResolveReferences                          1 calls
6>        0 ms  _CheckWindowsSDKInstalled                  1 calls
6>        0 ms  SelectCustomBuild                          1 calls
6>        0 ms  ComputeCustomBuildOutput                   1 calls
6>        0 ms  PrepareForBuild                            1 calls
6>        0 ms  _Xsd                                       1 calls
6>        0 ms  _SelectedFiles                             1 calls
6>        1 ms  AssignTargetPaths                          1 calls
6>        1 ms  AfterBuildGenerateSourcesEvent             1 calls
6>        1 ms  CopyFileToFolders                          1 calls
6>        1 ms  SetTelemetryEnvironmentVariables           1 calls
6>        1 ms  MakeDirsForBscMake                         1 calls
6>        1 ms  ComputeCLGeneratedLibInputs                1 calls
6>        1 ms  AfterLib                                   1 calls
6>        1 ms  ResolvedXDCMake                            1 calls
6>        1 ms  SetCABuildNativeEnvironmentVariables       1 calls
6>        1 ms  SetBuildDefaultEnvironmentVariables        1 calls
6>        1 ms  ResolveSDKReferences                       1 calls
6>        1 ms  AfterClCompile                             1 calls
6>        1 ms  MakeDirsForResourceCompile                 1 calls
6>        3 ms  AfterBuildCompileEvent                     1 calls
6>        4 ms  ComputeLibAdditionalOptions                1 calls
6>        4 ms  _Lib                                       1 calls
6>        4 ms  PGInstrumentedClean                        1 calls
6>        6 ms  _BuildCompileAction                        1 calls
6>        6 ms  GetCopyToOutputDirectoryXamlAppDefs        1 calls
6>        7 ms  CreateUnityFiles                           1 calls
6>        7 ms  _XdcMake                                   1 calls
6>       10 ms  MakeDirsForXdcMake                         1 calls
6>       32 ms  ResolvedLinkLib                            1 calls
6>       47 ms  GetCopyToOutputDirectoryItems              1 calls
6>       72 ms  CoreCppClean                               1 calls
6>       92 ms  ResolveProjectReferences                   1 calls
6>      348 ms  CustomBuild                                1 calls
6>      357 ms  MakeDirsForCl                              1 calls
6>     1105 ms  Lib                                        1 calls
6>    10558 ms  ClCompile                                  1 calls
6>
6>Task Performance Summary:
6>        0 ms  ResolveNonMSBuildProjectOutput             1 calls
6>        0 ms  GetOutOfDateItems                          2 calls
6>        0 ms  ReadLinesFromFile                          2 calls
6>        0 ms  FindUnderPath                              2 calls
6>        0 ms  RemoveDuplicates                           1 calls
6>        0 ms  MakeDir                                   11 calls
6>        0 ms  WriteLinesToFile                           3 calls
6>        0 ms  AssignProjectConfiguration                 1 calls
6>        0 ms  Touch                                      2 calls
6>        1 ms  CleanupOldUnityFiles                       1 calls
6>        1 ms  Message                                    3 calls
6>        1 ms  SetEnv                                     8 calls
6>        4 ms  Delete                                     6 calls
6>        5 ms  CreateUnityFile                            1 calls
6>        7 ms  AssignTargetPath                           6 calls
6>       72 ms  CppClean                                   1 calls
6>      167 ms  MSBuild                                    4 calls
6>      348 ms  CustomBuild                                1 calls
6>     1099 ms  LIB                                        1 calls
6>    10541 ms  CL                                         1 calls
========== Rebuild All: 0 succeeded, 1 failed, 0 skipped ==========
```

## 9) Saving "Build Timing" to csv
See point "Showing "Build Timing" under tool tip"


## 10) RAM usage


## 11) VS2019 support


## 12) Collecting CPU and HDD performance in separate thread and in constant time intervals


## 13) Show Elapsed Times for projects in progress


## 14) Show Elapsed Times even for very short project builds


## 15) Double click on Gantt 
Double click on Gantt move to Output/Build window to line with Task Performance, or project start line


## 16) Enable/Disable "Build Timings" in pup-up context menu
Do we need this?
Is slowdown is minimal, probably this is over-investing that need to be maintained.

## 17) PBM installation should enable "Build Timings"


## 18) Are we able to check how much time pre- and post- build step for C# project took?


## 19) Collect "Build Timing" in other languages than English


## 20) Capture "Build Timing" for "Target" and "Project" categories


## 21) Introduce Codding Standard and update sources
Names format for Methods, Method Arguments, Class Members, Local Variables

Method arguments as interfaces (currently Class.Method(Dictionary<int,int> arg), should be Class.Method(IDictionary<int,int> arg)

## 22) Pass BuildOrderNumber as "uint" not as "int"

.

.

.

# Ideas for v1.10
Possible Goal for v1.10 is: *Ability to collect data on servers (compilation without GUI)*

***

## 1) Can PBM be run on VS without GUI to collect data?
Compilation Server usage case


## 2) Store summary time for solution for all builds on particular machine 
Compilation Server usage case


## 3) What "calls" means in "Build Timing" output report?

