For GRNmap we will have the following file hierarchy and naming convention for test files.

* test_files
  * data_samples (Experimental data)
  * demo_files (Will be used for tutorials)
  * forward_tests (Forward simulation input data)
  * estimation_tests (Parameter optimization input data)

The sheets will have the following naming convention. Note that all the information is separated by underscores.

\<num_of_genes\>\_\<num_of_edges\>\_\<data_source\>\_\<model_used\>\_\<forward_vs_estimation\>\_\<fixb-1_vs_fixb-0\>_\<fixP-1_vs_fixP-0\>_\<graph_vs_no-graph\>

Here are some examples:

* 22-genes_47-edges_Dahlquist-data_Sigmoidal_estimation_fixb-0_fixP-0_graph.xlsx
* 22-genes_47-edges_Dahlquist-data_Sigmoid_forward_no-graph.xlsx
* 22-genes_47-edges_Dahlquist-data_MM_estimation_fixP-0_graph.xlsx

Note that the code will append the word "output" to the input filename to make the output.  We need to make an issue to not have it append the word "estimation" because it does it whether an estimation was really done or not.