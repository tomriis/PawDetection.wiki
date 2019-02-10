
**Three steps to run program:**

```
Images = LoadVideo('your_bmp_images_folder');
output_structure = VideoAnalysis(Images, 'Params',{0,0,1});
% Then to verify the program checked the images correctly
paw_centers = ManualOversightGUI(output_structure);
```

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