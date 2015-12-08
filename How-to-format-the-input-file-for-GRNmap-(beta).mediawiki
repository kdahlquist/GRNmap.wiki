== production_rates sheet ==

This sheet contains initial guesses for the production rate parameters, ''P'', for all genes in the network.  Assuming that the system is in steady state with the relative expression of all genes equal to 1, (P/2) - lambda = 0, where lambda is the degradation rate, is a reasonable initial guess.  The sheet should contain three columns (from left to right) entitled, "SystematicName", "StandardName", "production_rate".  The first 2 columns are identifiers that the user will use to identify a particular gene. The "production_rate" column should then contain the initial guesses for the ''P'' parameter as described above.  The genes should be listed in the same order in all the sheets in the Excel workbook.

== degradation_rates sheet ==

This sheet contains degradation rates for all genes in the network, which are provided by the user.  Currently, the Dahlquist Lab is using data based on published protein half-life data from [http://www.pnas.org/content/103/35/13004 Belle et al. (2006)]. We converted the half-life data values to the degradation rates by taking the natural log of the half-life and dividing by 2.  The sheet should contain two columns (from left to right) entitled  "SystematicName", "StandardName", and "degradation_rate".  The first 2 columns are identifiers that the user will use to identify a particular gene. The "degradation_rate" column should then contain the degradation rate for the corresponding gene as described above. The genes should be listed in the same order in all the sheets in the Excel workbook.

== Expression Data Sheets for Individual Yeast Strains ==

Expression data can be provided for either a single strain or multiple strains of yeast (for example, the wild type strain and a transcription factor deletion strain). Each strain will have its own sheet in the workbook. Each sheet should be given a unique name that follows the convention "STRAIN_log2_expression", where the word "STRAIN" is replaced by the strain designation, which will appear in the optimization_diagnostics sheet.  The sheet should have the following columns in this order:
# "id": list of all genes. The genes should be listed in the same order in all the sheets in the Excel workbook.
# The next series of columns should contain the expression data for each gene at a given timepoint given as log2 ratios (log2 fold changes).  The column header should be the time at which the data were collected, without any units.  For example, the 15 minute timepoint would have a column header "15" and the 30 minute timepoint would have the column header "30".  GRNmap supports replicate data for each of the timepoints.  Replicate data for the same timepoint should be in columns immediately next to each other and have the same column headers.  For example, three replicates of the 15 minute timepoint would have "15", "15", "15" as the column headers.
# If data are provided for multiple strains, each strain should have data for the same timepoints.

For example, the 21-genes_50-edges_Dahlquist-data_MM_estimation.xls and 21-genes_50-edges_Dahlquist-data_Sigmoid_estimation.xls input workbooks found in the test_files > data_samples directory on GitHub has the following STRAIN_log2_expression sheets:

=== wt_log2_expression sheet ===
Log2 fold change expression data from the BY4741 wild type strain at 15, 30, and 60 minutes of cold shock.

=== dcin5_log2_expression sheet ===

Log2 fold change expression data from the BY4741 ''CIN5'' deletion strain at 15, 30, and 60 minutes of cold shock.

=== dgln3_log2_expression sheet ===

Log2 fold change expression data from the BY4741 ''GLN3'' deletion strain at 15, 30, and 60 minutes of cold shock.

=== dhmo1_log2_expression sheet ===

Log2 fold change expression data from the BY4741 ''HMO1'' deletion strain at 15, 30, and 60 minutes of cold shock.

=== dzap1_log2_expression sheet ===

Log2 fold change expression data from the BY4741 ''ZAP1'' deletion strain at 15, 30, and 60 minutes of cold shock.

== network sheet ==

Adjacency matrix representation of the gene regulatory network.  The columns correspond to the transcription factors and the rows correspond to the target genes controlled by those transcription factors.  A “1” means there is an edge connecting them and a “0” means that there is no edge connecting them.  
* The upper-left cell (A1) should contain the text “targets/regulators”. This text is there as a reminder of the direction of the regulatory relationships specified by the adjacency matrix.
* The rest of row 1 should contain the names of the transcription factors that are controlling the other genes in the network, one transcription factor name per column.
* The rest of column A should contain the names of the target genes that are being controlled by the transcription factors heading each of the columns in the matrix, one target gene name per row. 
* The transcription factor names should correspond to the "id" in the other sheets in the workbook.  They should be capitalized the same way and occur in the same order along the top and side of the matrix.  The matrix needs to be symmetric, i.e., the same transcription factors should appear along the top and left side of the matrix.  The genes should be listed in the same order in all the sheets in the Excel workbook.
* Each cell in the matrix should then contain a zero (0) if there is no regulatory relationship between those two transcription factors, or a one (1) if there is a regulatory relationship between them. Again, the columns correspond to the transcription factors and the rows correspond to the target genes controlled by those transcription factors.

== network_weights sheet ==

The same format as the “network” sheet above.  These are the initial guesses for the estimation of the weight parameters, ''w''. Since these weights are initial guesses which will be optimized by GRNmap, the content of this sheet can be identical to the network sheet.

== optimization_parameters sheet ==

The optimization_parameters sheet should have the following:
* alpha: Penalty term weighting (from the L-curve analysis)
* kk_max: Number of times to re-run the optimization loop. In some cases re-starting the optimization loop can improve performance of the estimation.
* MaxIter: Number of times MATLAB iterates through the optimization scheme. If this is set too low, MATLAB will stop before the parameters are optimized.
* TolFun: How different two least squares evaluations should be before the program determines that it is not making any improvement
* MaxFunEval: maximum number of times the program will evaluate the least squares cost
* TolX:  How close successive least squares cost evaluations should be before the program determines that it is not making any improvement.
* Model: = Sigmoid (case-insensitive) if sigmoidal model, =MM (case-insensitive) if Michaelis-Menten model
* estimate_params =1 if want to estimate parameters and =0 if the user wants to do just one forward run
* make_graphs =1 to output graphs; =0 to not output graphs
* fix_P =1 if the user does not want to estimate the production rate, ''P'', parameter, just use the initial guess and never change; =0 to estimate
* fix_b =1 if the user does not want to estimate the ''b'' parameter, just use the initial guess and never change; =0 to estimate
* expression_timepoints: A row containing a list of the time points when the data was collected experimentally.  Should correspond to the timepoint column headers in the STRAIN_log2_expression sheets.
* Strain: A row containing a list of all of the strains for which there is expression data in the workbook.  Should correspond to the "STRAIN" portion of the names of the STRAIN_log2_expression sheets for each strain.
* simulation_timepoints: A row containing a list of the time points at which to evaluate the differential equations to generate the simulated data.  This does not need to correspond to the actual measurement times, but should be in the same units (e.g. minutes).

== threshold_b sheet ==

These are the initial guesses for the estimation of the ''threshold_b'' parameters.  There should be two columns.  The left-most column should contain the header "id" and list the standard names for the genes in the model in the same order as in the other sheets.  The second column should contain the initial guesses, typically all 0.