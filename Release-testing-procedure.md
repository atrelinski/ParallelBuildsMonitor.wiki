# Do it in order

# 0) Ensure that all bugs were addressed, no outstanding things to do "later"

# 1) Code

### - Run all unit tests

### - "Analyze -> Run Code Analysis"


# 2) Manual testing

### - Non-active PBM after VS and Build start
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


# 3) New Version

### - Prepare description and images for "marketplace"

### - Increase version

### - Supplement ReleaseNotes.txt

### - Supplement GettingStarted.txt  (not available in 1.7)


# 4) Publish

