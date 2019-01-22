# Known issues
#### A) UNABLE TO FIX: Double new lines in ReleaseNotes.txt when accessing through VS -> Extensions
Tried double space, slash, linux endline, <br/>.
#### B) Missing GettingStarted.txt when accessing through VS -> Extensions
#### C) On some machines SDD/Rotational detection maybe is not working (no prof for this, just need to check)
#### D) Fix CPU inconsistency. In header there is "Cores: 2" in summary there is "Done (53% of 4 CPUs)"
#### E) Empty PBM pane, even when pane is visible.
*Path to reproduce:*
1) Close VS with PBM window opened, but not visible because grouped with Output pane, and output pane visible active. This is the most common configuration how developers leave VS (build is activated automatically by build process)
2) Open VS, do not activate PBM pane (it is next to Output pane)
3) Click rebuild
4) Wait until at least one project is finished, but not entire build.
5) Activate/Show PBM window

*Observed*:

PBM empty

Sometimes it is followed eg by:
Missing Debug.Assert(false, "Missing project in finishedBuilds collection. Critical path will be drawn incorrectly!") followed by exception when: 1) Open VS 2) Start rebuild 3) Activate PBM window

*Expected:*

Until PBM Pane is closed, it should draw graph. Doesn't matter if PBM pane is fully visible on screen or not.
#### F) DONE: Verify crash when resizing goes to 0
#### G) GettingStarted.txt in .vsixmanifest doesn't makes that GettingStarted.txt content is automatically shown after installation (Path: Close VS, install PBM, Open VS). Link in "Extensions and Updates.." just open Notepad with GettingStarted.txt.
#### H) "Clean Solution" change/break graph. It should clean it or leave unchanged, but instead it draw something strange (not corresponding to build). Oh.. wait! maybe it draw graph for cleaning process!?!? If that is the case Critical Path is wrong for it

.


# Planned changes to v1.8
Goal for v1.8 is: *A) Save reports for comparison after improvements B) Reveal bottlenecks and their causes*

List of planned changes to PBM in Random order


***


## 1) DONE: Create unit test to cover whole save to .csv


## 2) Create unit test to cover whole save to .png
Is it possible?

It is terribly needed, since .png now is pixel-perfect

## 3) DONE: Solution name in saved file name
![SlnInSavedFile](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/SlnInSavedFile.png)


## 4) DONE: Save Critical Path to .csv
![SaveAsCsv](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/SaveAsCsv.png)


## 5) DONE: Dark theme for menu


## 6) DONE: Marking critical path


## 7) DONE: Add Solution name and time to graph
![AddSolutionNameAndTimeInFirstRow](https://github.com/atrelinski/ParallelBuildsMonitor/blob/wiki/wiki/AddSolutionNameAndTimeInFirstRow.png)


## 8) DONE: Add number of cores in CPU graph


## 9) DONE: Add traditional/SSD info in HDD graph


## 10) Verify if plugin doesn't slowdown build
Partially done. 1.7+ doesn't slow more than 1.7 (verified 2019-01-01)


## 11) DONE: Collecting CPU and HDD performance points in constant time intervals
Done in 1.7+ at 2019-01-01


## 12) DONE: Saving "Build Timing" to csv
["Build Timing" Page](https://github.com/atrelinski/ParallelBuildsMonitor/wiki/%22Build-Timing%22)

Only VS English is supported!


## 13) DONE: Better organize files and directories in Git


## 14) Add Help page
Help or maybe "Help and FAQ".

Provide link under context menu

Suggested address: https://github.com/KrzysztofBuchacz/ParallelBuildsMonitor/wiki (page need to be created first)


## 15) DONE: Remove trailing zeros (0) in front of build project order number (e.g. "001>")


## 16) First experience
Is it possible just show PBM window instead of writing everywhere how to show it?


## 17) Show Slider
Show vertical slider even if not necessary - Gantt looking strange without it


## 18) DONE: Show Elapsed Times for projects in progress


## 19) Polishing
- remove comment about division by zero in catch{}
- add try{} catch{} for PBM initialization
- add caption to empty PBM on first run
- why PBM need to be clicked (opened first, but it is not enough) to collect data) - fix it


## 20) DONE: Polish Gantt chart
Now, Gantt is pixel-perfect: Margins, spacing, no blur (background drawn first), graph not cross vertical line, text not overlap vertical line, border around (for save and on screen) and so on.


## 12) Update Readme.md


## 30) Run "Code Analysis" and fix errors/warnings


## 31) Update marketplace page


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
["Build Timing" Page](https://github.com/atrelinski/ParallelBuildsMonitor/wiki/%22Build-Timing%22)


## 9) Pass BuildOrderNumber as "uint" not as "int"


## 10) RAM usage


## 11) VS2019 support


## 12) Collecting CPU and HDD performance in separate thread and in constant time intervals


## 14) Show Elapsed Times even for very short project builds


## 15) Double click on Gantt 
Double click on Gantt move to Output/Build window to line with Task Performance, or project start line


## 16) Enable/Disable "Build Timings" in pup-up context menu


## 17) PBM installation should enable "Build Timings"


## 18) Are we able to check how much time pre- and post- build step for C# project took?


## 19) Collect "Build Timing" in other languages than English


## 20) Capture "Build Timing" for "Target" and "Project" categories


## 21) Add BT remark to .csv report
When solution has c++ project and "Build Timing" is Off, add remark to .csv about enabling it


## 22) Introduce Codding Standard and update sources
Names format for Methods, Method Arguments, Class Members, Local Variables

Method arguments as interfaces (currently Class.Method(Dictionary<int,int> arg), should be Class.Method(IDictionary<int,int> arg)


## 23) Enable/Disable CPU and HDD Graphs
Do we need this?  
If slowdown is minimal, probably this is over-investing that need to be maintained.


## 24) AsyncPackage
Microsoft.VisualStudio.Shell.AsyncPackage  
How to convert `Package` to  `AsyncPackage`
https://docs.microsoft.com/en-us/visualstudio/extensibility/how-to-use-asyncpackage-to-load-vspackages-in-the-background?view=vs-2017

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

