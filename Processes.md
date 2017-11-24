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

For each cell, a relative frequency histogram is generated from the Log10D data.  The relative frequency is calculated as

 SUM( n/sum(n) )= 1 

for comparative purposes (binwidth dependent). The data is binned as "centre" binning, ie -1.6 bin is data from -1.7 to -1.5.  The binwidth can be specified in the configuration panel.

A histogram plot is also produced and saved as a PNG image file.  If the "Display Plots" checkbox is checked (default), the histograms will pop up during the processing and must be closed to continue. These are saved directly as PNG files.

* **Input files**: [Filtered Filename] (eg, Filtered_log10D.csv)
* **Output files**: [Histogram Filename] (eg, Histogram_log10D.csv)

## 3. Histogram Stats

Histogram files are compiled from all cells into a single CSV file ("All Statistics Filename" field in the configuration). Descriptive statistics (mean,std,count,sem,sum) are generated and added to the file. The data is separated by the groups specified in the configuration as "Group 1" and "Group 2" - these labels must appear in the file paths so that the data can be appropriately separated and two corresponding files are generated.  If a prefix has been supplied in the Files Panel, this will be prefixed to the filename.

For example, if data has Prefix=M18eos, group1=stim, group2=nostim, the output files will be:

* M18eosstim_AllHistogram_log10D.csv
* M18eosnostim_AllHistogram_log10D.csv

## 4. Compile MSD

MSD data is compiled from all cells into a single CSV file ("Avg MSD Filename" field in the configuration).  Similarly to compile histograms, descriptive statistics are calculated and added to the output file.

## Compare Groups

The datasets compiled for each group are compared with a Student's independent t-test as per the standard statistical function defined at [scipy.stats.ttest_ind](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind.html) and the results shown in the panel.  An interactive plot showing comparisons of the mean Log10(D), mean MSD, mean mobile/immobile ratios, mean areas.