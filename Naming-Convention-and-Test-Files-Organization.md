For GRNmap we will have the following file hierarchy and naming convention for test files.

* test_files
  * data_samples (Experimental data)
  * demo_files (Will be used for tutorials)
  * forward_tests (Forward simulation input data)
  * estimation_tests (Parameter optimization input data)

The sheets will have the following naming convention. Note that all the information is separated by underscores.

\<num_of_genes\>\_\<num_of_edges\>\_\<data_source\>\_\<model_used\>\_\<forward_vs_estimation\>\_\<input_vs_output\>.\<ext\>

Here are some examples:

* 21-genes_50-edges_Dahlquist-data_MM_forward_input.xlsx
* 4-genes_5-edges_artificial-data_Sigmoid_estimation_output.xlsx
* 5-genes_12-edges_lab-data_MM_forward_output.xls
