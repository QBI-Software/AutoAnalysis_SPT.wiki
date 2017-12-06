# User Guide

This is a multi-threaded application designed to automate analysis of CSV data.  The following guide is relatively independent of the actual data and processes incorporated in the application.  Further information on the specific processes is available [here](https://github.com/QBI-Software/MSDAnalysis/wiki/Processes).

## Welcome

![Welcome panel](https://github.com/QBI-Software/MSDAnalysis/blob/master/docs/MSDAnalysisGUI_v1.1_Welcome.PNG)

## Configure

![Config panel](https://github.com/QBI-Software/MSDAnalysis/blob/master/docs/MSDAnalysisGUI_v1.1_Config.PNG)

All filenames, column names, groups, threshold and binwidth options can be specifically configured and multiple configurations saved and reloaded.

## Select Files

Select a top level directory containing the required data files and/or use the Drag'n'Drop for individual files. Only files checked in the file list will be included in the analysis. Compiled output will be put in the output directory whereas individually processed files will be put in a subfolder in the input directory structure. It is recommended to provide a prefix (which should be a known search text) to group experiments for later comparison.

## Run Processes

Each process is described with the required input files (which need to be available in the input directory structure) and the output files which it produces. These are multi-threaded processes which will run in sequence as listed and once running their progress can be monitored. A log file is produced in the user's home directory. Interactive plots can also be produced during processing.

## Compare Groups

Once the appropriate files have been generated in the output folder, a statistical comparison of two groups can be run and an interactive plot generated.