(Those marked with '?' are variables we are unsure of at the moment):

__ReadInputSheet__
* global: Strain, adjacency_mat, degrate, prorate, log2FC, wtmat, expression_timepoints
* GRNstruct.microdata(index).data
* simulation_timepoints
* log2FC.t.indx == GRNstruct.microData.t.indx (?)
* GRNstruct.GRNParams.no_inputs, .is_forced, .num_forced
* GRNstruct.GRNParams.x0
* GRNstruct.GRNParams.positions
* _Move GRNstruct.GRNParams.nData and GRNstruct.GRNParams.minLSE_
* _Move GRNstruct.microData.avg/log2FC.avg and .stdev_

__LSE__
* global: b
* GRNstruct.locals.initial_guesses
* GRNstruct.locals.estimated_guesses
* GRNstruct.GRNOutput.SSE 

__general_least_squares_error__
* wts
* x0
* d

Unnecessary assignments? (ReadInputSheet/LSE)
* is_forced     = GRNstruct.GRNParams.is_forced;
* num_genes     = GRNstruct.GRNParams.num_genes;
* num_times     = GRNstruct.GRNParams.num_times; (???)
* degrate       = GRNstruct.degRates; (???)
* adjacency_mat = GRNstruct.GRNParams.adjacency_mat; (???)
* prorate       = GRNstruct.GRNParams.prorate; (???)
* wtmat         = GRNstruct.GRNParams.wtmat; (??)



