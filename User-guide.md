# User Guide

This is a multi-threaded application designed to automate analysis of CSV data.  The following guide is relatively independent of the actual data and processes incorporated in the application.  Further information on the specific processes is available [here](https://github.com/QBI-Software/MSDAnalysis/wiki/Processes).

## Welcome

![Welcome panel](https://github.com/QBI-Software/AutoAnalysis_SPT/blob/master/docs/MSDAnalysisGUI_v2_Welcome.PNG)

## Configure

![Config panel](https://github.com/QBI-Software/AutoAnalysis_SPT/blob/master/docs/MSDAnalysisGUI_v2_Config.PNG)

A range of configuration options include specifying data filenames to match and generate, column names for extracting data, groups, limits, threshold and binwidth options, etc.  There is also an option to split data by ROI as identified in the original tracking data by checking the "Group By ROI" box at the bottom.  A configuration set can be saved as a file and reloaded.

## Select Files

![Files panel](https://github.com/QBI-Software/AutoAnalysis_SPT/blob/master/docs/MSDAnalysisGUI_v2_Files.PNG)

Select a top level directory containing the required data files, provide a search text (Expt prefix) if only certain types of files are required (this will search both file path and filenames and can serve as a prefix for the data unless the box is cleared before running the processes), then click "AutoFind".  In addition, there is the Drag'n'Drop function for individual files. The files are matched to the 'Data Filename' set in the configuration. Checking the "AutoFind Match Any" box, will also match filenames containing 'Data Filename'.

Only files checked in the file list will be included in the analysis. Compiled batch output will be put in the output directory whereas individually processed files will be put in a subfolder ("processed") in the input directory structure. Files can be grouped according to the fields "Group1, Group2" set in the configuration by selecting the file, selecting the group from the dropdown and clicking "Assign".  If the group names are in the paths, they will be set automatically but this can be changed as mentioned.  The final file list can be saved for reloading at a later date.  

## Run Processes

![Process panel](https://github.com/QBI-Software/AutoAnalysis_SPT/blob/master/docs/MSDAnalysisGUI_v2_Process.PNG)

Each process is described with the required input files (which need to be available in the input directory structure) and the output files which it produces. These are multi-threaded processes which will run in sequence as listed and once running their progress can be monitored. A log file is produced in the user's home directory. Interactive plots can also be produced during processing.

## Compare Groups

![Compare panel](https://github.com/QBI-Software/AutoAnalysis_SPT/blob/master/docs/MSDAnalysisGUI_v2_Compare.PNG)

Once the appropriate files have been generated in the output folder, a statistical comparison of two groups can be run and an interactive plot generated.