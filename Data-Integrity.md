# Data Integrity 
The data integrity button for this GUI is aimed at correcting misplaced decimals in the output from MetaboAnalyst Volcano plots. 

### Functionality
This button allows the user to select a file that has been downloaded from Metabonanalyst which contains an extra decimal (ex. 1.0.1) making it impossible to advance to peaks to pathways analysis. The function that fixes the data integrity issue saves the corrected file to the same directory which contained the original volcano plot download file and appending a _corrected to the original file name.
