ENIGMA project for SZ vs. HC cortical analysis
Note: all scripts are under SZCortical in the ENIGMA repository

Step 1: Extract and Organize Cortical Measures (FreeSurfer)
Download the script for extracting SurfaceArea and Thickness Values: extract.sh
*path: /import/monstrum/enigma/ENIGMA_CORTICAL_BP_SZ/progs
* Save the extract.sh script in the Parent Folder with your FreeSurfer output. Open the extract.sh and edit
the for loop (line 6) so that the ls command selects the subject folder naming scheme used in your 
study
*run: sh extract.sh
*output: 2 csv files listing cortical thickness and surface area measures
**first row header describes extracted regions
**CorticalMeasuresENIGMA_ThickAvg.csv and CorticalMeasuresENIGMA_SurfAvg.csv
**if there were other files in your parent directory, make sure to remove those rows

Step 2: Quality Checking Cortical Measures
Outlier Detection
* scripts: outliers.R
* R --no-save --slave < outliers.R > outliers.log
External Surface Method
*scripts: fsqc.sh
* script fsqc.sh will create a webpage with lateral and medial snapshots of pial surface
reconstructions colored with cortical labels.
* If cortical labels are bad:
**Open the data file CorticalMeasuresENIGMA_ThickAvg.csv and CorticalMeasuresENIGMA_SurfAvg.csv in Excel
**Mark poorly segmented cortical regions with "NA" (without the quotes) in BOTH CSV files
**If the whole subject is poorly segmented (like in the example) you can delete the subject's row from the data files or mark all of the entries in a subject's row with "NA".

Step 3: Generate Summary Statistics and Histogram Plots
* scripts: ENIGMA_CortexROI_plots.R
* R --no-save --slave < ENIGMA_CortexROI_plots.R
* output: histograms and summary statistics for thickness and sa measures

Step 4: Co-register FreeSurfer Output for Vertexwise Surface Analysis
* scripts: preproc.csh, subjects.fsgd template
*create a dummy matrix: #Assuming your SURF folder in one directory below the FreeSrufer
output files (ie ../)
ls -d ../*/ | awk -F/ '{print "Input", $2, "BD", NR, "0"}' >> subjects.fsgd
*Remove all lines in the subjects.fsgd text file for subjects that were marked as poorly
segmented in the QC Steps
*run the script: tcsh preproc.csh subjects