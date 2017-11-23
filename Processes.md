# Processing scripts

The application incorporates the following four processing scripts which are used to analyse single particle trajectory data. In this case, the data has been produced by MetaMorph software, a super-resolution acquisition software released by Molecular Devices. These scripts are designed to be run independently of each other and could be hooked up to a pipeline processing system if required.

An in-depth description of the processing steps is provided below.

## 1. Filter Data

For each cell, a data file containing the diffusion coefficients for each particle's trajectory is analysed.  
1. Diffusion coefficient (D) data is in the column header 'D(µm²/s)'. An additional column is created containing log10(D) values called 'log10D' (NB, these column headers can be configured in the application under 'D column label', 'Log column label'). 
1. Log10D data is filtered between (not inclusive of) the ranges specified in the configuration called 'Min limit' and 'Max limit'. The corresponding MSD data is also filtered.

* **Input files**: [Data Filename], [MSD Filename] (eg, AllROI-D.txt, AllROI-MSD.txt)
* **Output files**: [Filtered Filename], [Filtered MSD] (eg, Filtered_log10D.csv,Filtered_MSD.csv)

_([ ] reference the fields in the configuration panel of the application)_

## 2. Generate Histograms

For each cell, a relative frequency histogram is generated from the Log10D data.  The relative frequency is calculated as SUM( n/sum(n) )= 1 for comparative purposes.  
The binwidth can be specified in the configuration panel.
