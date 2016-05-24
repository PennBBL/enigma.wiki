ENIGMA project for SZ vs. HC cortical analysis

Note: all scripts are under /data/joy/BBL/projects/enigmaSzBp/cortical/progs. However the covariates file does not work on chead. 

**Covariates**

Set-up Info
* file path: /import/monstrum/enigma/cortical/sz/covariates/n370_ENIGMA_covariates_04042016.csv
* script path: /import/monstrum/enigma/cortical/sz/covariates/n370_ENIGMA_covs_20160524.R
* input files: adminnew.csv, diagnosis.csv, sans.csv, wrat_scores_set1.csv, bblid_iq.csv, n370_enigma.csv, saps.csv, wratScores_set2.csv, medicine.csv, status_ageonset.csv, site.csv

Generate Covariates
* run n370_ENIGMA_covs_20160524.R in RStudio from the same directory as the input files
* original files pulled from Oracle via Lan (streamlined in code to create covariate file correlating with date of scan)
    * exception: WRAT scores pulled and manually converted to IQ scores using the WRAT 3 and WRAT 4 manuals
* SANS/SAPS conversion:
    * SANS: sum of items 1-7, 9-12, 14-16, and 18-21
    * SAPS: sum of items 1-6, 8-19, 21-24, and 26-33
* CPZ Equivalences: follow the Woods et al. 2005 conversion table
* AP refers to current antipsychotic use. Code: healthy controls=0, schizophrenia unmedicated=1, schizophrenia on atypical=2, schizophrenia on typical=3, schizophrenia on both atypical and typical=4
* Sex: Males=1, Females=2
* HAND is handedness: 0=Right, 1=Left, 2=Ambidextrous
* Site: 1 = 808922 - MGI2_PENN, 0 for all others


**Before Analyses**

Step 1: Extract and Organize Cortical Measures (FreeSurfer)

Download the script for extracting SurfaceArea and Thickness Values: extract.sh

* path: /data/joy/BBL/projects/enigmaSzBp/cortical/progs
* Save the extract.sh script in the Parent Folder with your FreeSurfer output. Open the extract.sh and edit
the for loop (line 6) so that the ls command selects the subject folder naming scheme used in your 
study
* run: sh extract.sh
* output: 2 csv files listing cortical thickness and surface area measures
  1. first row header describes extracted regions
  2. CorticalMeasuresENIGMA_ThickAvg.csv and CorticalMeasuresENIGMA_SurfAvg.csv
  3. if there were other files in your parent directory, make sure to remove those rows

Step 2: Quality Checking Cortical Measures
Outlier Detection
* generate a log file of preliminary outliers before beginning formal QA
* scripts: outliers.R (/data/joy/BBL/projects/enigmaSzBp/cortical/progs)
* run: R --no-save --slave < outliers.R > outliers.log
External Surface Method
* create a webpage with lateral and medial snapshots of pial surface reconstructions colored with cortical labels
* scripts: fsqc.sh (/data/joy/BBL/projects/enigmaSzBp/cortical/progs)
* create a scripts directory under your subjects directory, within it run: source /Parent_Folder/scripts/fsqc.sh
* the script will output for .tif files for each subject and a website called index.html
* view the images using: firefox index.html and scan each for poor labelling
  * refer to the desikan killiany atlas for proper labelling
* If cortical labels are bad:
  1. Open the data file CorticalMeasuresENIGMA_ThickAvg.csv and CorticalMeasuresENIGMA_SurfAvg.csv in Excel
  2. Mark poorly segmented cortical regions with "NA" (without the quotes) in BOTH CSV files
  3. If the whole subject is poorly segmented you can delete the subject's row from the data files or mark all of the entries in a subject's row with "NA".

Step 3: Generate Summary Statistics and Histogram Plots
* scripts: ENIGMA_CortexROI_plots.R
* run in a folder with both of your csv files: R --no-save --slave < ENIGMA_CortexROI_plots.R (/data/joy/BBL/projects/enigmaSzBp/cortical/sz/histograms)
* output: histograms and summary statistics for thickness and sa measures (series of PNG image files)

Step 4: Co-register FreeSurfer Output for Vertexwise Surface Analysis
* scripts: preproc_SZ_HC.csh, subjects.fsgd template
  * /data/joy/BBL/projects/enigmaSzBp/cortical/progs
* Move the script preproc_SZ_HC.csh to the parent folder of your FreeSurfer output, and within this parent directory, create another folder for the surface script output
* open the preproc_SZ_HC.csh script in any text editor and edit the environment parameters
  * setenv FREESURFER_HOME /usr/local/freesurfer-5.3.0_64bit
  * setenv SUBJECTS_DIR /usr/enigma/FSoutput
  * set outfolder="/usr/enigma/FSoutput/SURF"
* move subjects.fsgd to your output folder and create a dummy matrix (Assuming your output folder is one directory below the FreeSurfer parent folder)
* run: ls -d ../*/ | awk -F/ '{print "Input", $2, "BD", NR, "0"}' >> subjects.fsgd
* Open subjects.fsgd and remove all lines in the text file for subjects that were marked as poorly
segmented in the QC Steps
* run the script: tcsh preproc_SZ_HC.csh subjects
  * should output a series of .mgh files

**Effect Size Rankings for Population-based Cohorts**

Objective: association analysis for the cortical regions

Necessary files (all in same directory):
* CorticalMeasuresENIGMA_ThickAvg.csv
* CorticalMeasuresENIGMA_SurfAvg.csv
* Covariates.csv
  * /data/joy/BBL/projects/enigmaSzBp/cortical/sz/effectSizes/raw_files
* script: /data/joy/BBL/projects/enigmaSzBp/cortical/sz/effectSizes/progs/SZ_CortReg_20160420_share.R
  * Before running the code the first time, you need to download & install the ppcor package,
using the install.packages command. The R "library" command can then be used to make the package available within R
    * install.packages("ppcor")
    * library(ppcor)
  * run in R: source("SZ_CortReg_20160420_share.R")

Output
* EffectSizes and Models .Rdata files that just store effect sizes and full model statistics
* The model statistics can be used for follow-up analyses

**Associations of cortical gray matter thickness and negative/positive symptoms**

Necessary files
* CorticalMeasuresENIGMA_ThickAvg.csv
* Covariates.csv
  * /data/joy/BBL/projects/enigmaSzBp/cortical/sz/negpos/Covariates.csv
  * Need to copy this from monstrum after you generate it. 
* Script: 03b_negposSymp_full.R
  * /data/joy/BBL/projects/enigmaSzBp/cortical/progs
  * run: source('03b_negposSymp_full_20141103.R')

Output
* histogram_of_SANS_GLOBAL.png
* histogram_of_SAPS_GLOBAL.png
* asymmetry.png (hemisphere asymmetry check)
* RawMergedDMG.Rdata (basic summary statistics of demographics and other covariates)
* RawMergedCT.Rdata (basic summary statistics of cortical ROIs)
* correlations.Rdata (basic correlations between variables)
* lm_SANS_simple.Rdata (summary data of regressions)
* lm_SANS_site.Rdata (summary data of regressions, including site(s) as additional covariates)
* lm_SAPS_simple.Rdata
* lm_SAPS_site.Rdata