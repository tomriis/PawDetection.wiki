**ManualOversightGUI**
Called from command line with combinations of the optional arguments: 'Images', 'pawCenters', 'input', and 'imNum'
```
pawCenters = ManualOversightGUI('Images', Images, 'pawCenters',pawCenters, 'imNum',30)
pawCenters = ManualOversightGUI('Images', Images, 'pawCenters',pawCenters)
pawCenters = ManualOversightGUI('input', VideoAnalysisOutputStruct)
```

Right arrow key --- next image
Left arrow key --- previous image
Spacebar --- relabel image using TotalManual.m

Outputs updated pawCenters when figure is closed.

Video Example:
[ManualOversightDemo.zip](https://github.com/tomriis/PawDetection/files/2275870/ManualOversightDemo.zip)