__NOTOC__
## Reading Input Sheets ##

### Recognizing Deleted Strains ###
#### General Overview ####
Users provide GRNmap with a list of strain names. Given an expression data sheet for a specific strain, GRNmap is able to automatically detect which gene/transcription factor has been deleted and automatically ignore the row for that gene/transcription factor if it is present. 
##### Tested Cases #####

###### Case Sensitivity ######
These tests ensure that the strain names are not case sensitive. Strain names can have completely different cases in the optimization_parameter sheet and the expression sheets and GRNmap will still recognize the correct gene/transcription factor to remove. 

A strain name can be in upper case, lower case, or mixed case. Each of the following tests describes a particular combination of strain names in the input workbook. For example, in the Excel workbook 'strain_names_mixed_case_in_optim_upper_case_in_expression_test_sheet.xlsx', the names of the strains will be in mixed case while the names in the expression sheets will be in upper case. 

 * 'strain_names_lower_case_in_optim_lower_case_in_expression_test_sheet.xlsx'
 * 'strain_names_lower_case_in_optim_mixed_case_in_expression_test_sheet.xlsx'
 * 'strain_names_lower_case_in_optim_upper_case_in_expression_test_sheet.xlsx'
 * 'strain_names_mixed_case_in_optim_lower_case_in_expression_test_sheet.xlsx'
 * 'strain_names_mixed_case_in_optim_mixed_case_in_expression_test_sheet.xlsx'
 * 'strain_names_mixed_case_in_optim_upper_case_in_expression_test_sheet.xlsx'
 * 'strain_names_upper_case_in_optim_lower_case_in_expression_test_sheet.xlsx'
 * 'strain_names_upper_case_in_optim_mixed_case_in_expression_test_sheet.xlsx'
 * 'strain_names_upper_case_in_optim_upper_case_in_expression_test_sheet.xlsx'


###### Ignoring Leading and Trailing Whitespace ######
GRNmap ignores leading and trailing whitespace. Even if a user accidentally adds a space after a gene name, GRNmap will still recognize the gene name. The following file is used to test for this behavior.

 * 'white_space_test_sheet.xlsx'

###### Ignoring Previous Parameter Which Specified The Row of the Gene to Delete ######


#### Sixteen ####
###### General Overview ######
Testing to ensure that the input sheet is formatted correctly.
###### Tested Cases ######
*Test to ensure that all necessary worksheets (production_rates, degradation_rates, wt_log2_expression, dcin5_log2_expression, network,network_weights, optimization_parameters, threshold_b, wt_log2_optimized_expression, optimized_production_rates, optimized_threshold_b, network_optimized_weights) are in the workbooks
*Test if "production_function" parameter is either "MM" (michaelis-menten) or "Sigmoid" (case-insensitive)
*Test if "production_function" parameter is not a number (redundant)
*Test if "production_function" parameter is read and is a property of GRNstruct
*Test if "simulation_timepoints" parameter is read and is a property of GRNstruct
*Test if "expression_timepoints" parameter is read and is a property of GRNstruct
*Test if "make_graphs" parameter is read and is a property of GRNstruct
*Test if "estimate_params" parameter is read and is a property of GRNstruct
*Test if "L_curve" parameter is read and is a property of GRNstruct
*Test if "L_curve" parameter is equal to 0 or 1
*Test if "Deletion" parameter does not exist in optimization_parameters worksheet