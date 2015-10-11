This is a list of the global variables that GRNmap uses to pass values from each of its function and what each of the variables hold:

* adjacency_mat: adjacency matrix from worksheet "network" in Excel input spreadsheet; matrix form of gene regulatory network
* alpha: number that adjusts the penalty term so that estimation does not increase too much
* b: column vector; if parameter "Sigmoid" = 1, b reads from worksheet "threshold_b", else b becomes a column vector of zeros with the same dimensions as the degradation rates
* degrate: column vector that is read from Excel input spreadsheet in the worksheet "degradation_rates"
* fix_b: number that is read from Excel input spreadsheet in the worksheet "optimization_parameters"; if fix_b = 0, worksheet "optimized_threshold_b" is outputted, else b = threshold_b
* fix_P: number that is read from Excel input spreadsheet in the worksheet "optimization_parameters"; if fix_P = 0, worksheet "optimized_production_rates" is outputted else
* is_forced: column vector corresponding to which genes are being controlled by other genes (numbered in ascending order)
* log2FC: structure that contains the microarray data, timepoints (with repetitions), average, standard deviation, positions of deleted strain (if any), strain names, and simtime.
* num_genes: number that shows how many genes there are
* num_times: number that shows how many unique time points there are.
* prorate: column vector read from the Excel worksheet "production_rates"
* Sigmoid: number that shows which model to use (sigmoid or michaelis-menten)
* Strain: cell array that contains the name of each strain
* wtmat: matrix read from Excel input sheet "network_weights" whose values are the magnitude of the regulatory relationship between each genes
* expression_timepoints: row vector read from Excel input sheet "optimization_parameters" which contains each unique timepoints 
* lse.m:
* counter: number that shows how many iterations were made by the model until it stops estimating
* deletion: row vector the contains the position of the deleted genes
* lse_out: least squares error calculated for each iteration
* penalty_out: (appears here but calculated in general_least_squares_error)
* SSE: matrix (column vector for each strain) that represents the sum of squares error 
* penalty_out: number that contains the penalty value based on the equation
  * (wts'*wts + (b-bp)'*(b-bp) + sum(proratep(:))^2)/length(theta)  
* wts: column vector whose size shows how many edges there are 
* no_inputs: currently unknown