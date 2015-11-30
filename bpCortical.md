ENIGMA project for BP vs. HC cortical analysis

**Step 0: selecting the sample.  Lauren, as the rest of the procedures are so proscribed by the consoritum, this step is perhaps the single most important part to document carefully.  Need to orient (presumably naive) reader to what the input subject data was, what criteria you used to select subjects, and where imaging data is.  Ask yourself: could Rastko/Adon/Mack recreate your work from this documentation?**

Step 0: the sample
* All subjects combined from the day2/fndm/nodra/effort studies
* Freesurfer output: /import/monstrum/day2_fndm_nodra_effrt_struct_comb/freesurferResults
* * note that of the original 287, 16 subjects were moved to the excluded folder following quality checking
* For this project, only use those subjects which are BP or HC
* * subject list: /import/monstrum/enigma/ENIGMA_CORTICAL_BP_SZ/BP_ENIGMA/covariates/n146_bpEnigmaCortical_bblid_scanid.txt

Step 1: Extract and Organize Cortical Measures (FreeSurfer)

Download the script for extracting SurfaceArea and Thickness Values: extract.sh

* File location: /import/monstrum/enigma/ENIGMA_CORTICAL_BP_SZ/progs/extract.sh
* Save the extract.sh script in the Parent Folder with your FreeSurfer output. Open the extract.sh and edit
the for loop (line 6) so that the ls command selects the subject folder naming scheme used in your 
study

**Lauren: where is the final path to this script? What did you edit on line 6? Where is the data you are pointing it to?**

* run: sh extract.sh
* output: 2 csv files listing cortical thickness and surface area measures
  1. first row header describes extracted regions
  2. CorticalMeasuresENIGMA_ThickAvg.csv and CorticalMeasuresENIGMA_SurfAvg.csv
  3. if there were other files in your parent directory, make sure to remove those rows

**Critical: where is this output (CorticalMeasuresENIGMA_ThickAvg,CorticalMeasuresENIGMA_SurfAvg csvs)? I know you put this in your presentation, but please summarize what the results of your QA are  .**


Step 2: Quality Checking Cortical Measures
Outlier Detection
* generate a log file of preliminary outliers before beginning formal QA
* scripts: outliers.R (/import/monstrum/enigma/ENIGMA_CORTICAL_BP_SZ/progs)
* run: R --no-save --slave < outliers.R > outliers.log
External Surface Method
* create a webpage with lateral and medial snapshots of pial surface reconstructions colored with cortical labels
* scripts: fsqc.sh (/import/monstrum/enigma/ENIGMA_CORTICAL_BP_SZ/progs)
* create a scripts directory under your subjects directory, within it run: source /Parent_Folder/scripts/fsqc.sh

**Lauren: This "parent folder" looks like cut and paste.  Please provide actual paths to what you ran so someone else could reproduce your work.**

* the script will output for .tif files for each subject and a website called index.html
* view the images using: firefox index.html and scan each for poor labelling
  * refer to the desikan killiany atlas for proper labelling
* If cortical labels are bad:
  1. Open the data file CorticalMeasuresENIGMA_ThickAvg.csv and CorticalMeasuresENIGMA_SurfAvg.csv in Excel
  2. Mark poorly segmented cortical regions with "NA" (without the quotes) in BOTH CSV files
  3. If the whole subject is poorly segmented you can delete the subject's row from the data files or mark all of the entries in a subject's row with "NA".

**Lauren, would summarize the results of your QA here-- how many subjects were removed total? Of remaining subjects, what % of regions were removed individually?**


Step 3: Generate Summary Statistics and Histogram Plots
* scripts: ENIGMA_CortexROI_plots.R
* run in a folder with both of your csv files: R --no-save --slave < ENIGMA_CortexROI_plots.R (/import/monstrum/enigma/ENIGMA_CORTICAL_BP_SZ/final_output/SZ_histograms/)
* output: histograms and summary statistics for thickness and sa measures (series of PNG image files)

**Lauren, I am confused-- the path above seems to point to SZ_histograms. Did you make different histograms for the BP sample here?**

Step 4: Co-register FreeSurfer Output for Vertexwise Surface Analysis
* scripts: preproc_BP_HC.csh, subjects.fsgd template
  * /import/monstrum/enigma/ENIGMA_CORTICAL_BP_SZ/progs
* Move the script preproc_BP_HC.csh to the parent folder of your FreeSurfer output, and within this parent directory, create another folder for the surface script output
* open the preproc_BP_HC.csh script in any text editor and edit the environment parameters
  * setenv FREESURFER_HOME /usr/local/freesurfer-5.3.0_64bit
  * setenv SUBJECTS_DIR /usr/enigma/FSoutput
  * set outfolder="/usr/enigma/FSoutput/SURF"
* move subjects.fsgd to your output folder and create a dummy matrix (Assuming your output folder is one directory below the FreeSurfer parent folder)
* run: ls -d ../*/ | awk -F/ '{print "Input", $2, "BD", NR, "0"}' >> subjects.fsgd
* Open subjects.fsgd and remove all lines in the text file for subjects that were marked as poorly
segmented in the QC Steps
* run the script: tcsh preproc_BP_HC.csh subjects
  * should output a series of .mgh files


**Lauren, are these paths right? I.e.,"/usr/enigma/FSoutput/SURF"?  These seem to be on a local, machine-specific drive (i.e., not a networked filesystem monstrum, etc). Would place full path to output here and make sure this is accurate.  Also, would summarzie breifly what the output is so a naive visitor could get a sense of what was done here.**