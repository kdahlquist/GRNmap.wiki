__ReadInputSheet__
-
__The following are raw data that are assigned in readInputSheet using xlsread:__
* GRNstruct.microData(index).data,
* GRNstruct.degRates,
* GRNstruct.GRNParams.wtmat,
* GRNstruct.GRNParams.adjacency_mat,
* GRNstruct.GRNParams.prorate,
* b / GRNstruct.GRNParams.b,
* parms0

__The following arrays are taken directly from the "optimization_parameters" worksheet:__
* global variable: Strain, adjacency_mat, degrate, prorate, log2FC(index).data, wtmat, expression_timepoints
* simulation_timepoints

__The following are calculated:__
* GRNstruct.GRNParams.no_inputs, 
* GRNstruct.GRNParams.is_forced, 
* GRNstruct.GRNParams.num_forced,
* GRNstruct.GRNParams.x0,
* GRNstruct.GRNParams.positions,
* GRNstruct.microData.avg, 
* log2FC.avg, 
* GRNstruct.microData.stdev, 
* log2FC.stdev

__LSE__
-
__lse changes these values:__
* global: log2FC(index).simulation_timepoints,
* GRNstruct.locals.initial_guesses,
* GRNstruct.locals.estimated_guesses,
* GRNstruct.GRNOutput.SSE,

__general_least_squares_error__
-
__This routine changes the values of the following arrays:__
* global: wts, SSE

__Variables that can probably be parametrize:__
-
__Between readInputSheet and lse, the following assignments to global variables are repeated:__
* is_forced     = GRNstruct.GRNParams.is_forced;

__and the following might be unnecessary in readInputSheet:__
* num_genes     = GRNstruct.GRNParams.num_genes;
* num_times     = GRNstruct.GRNParams.num_times;
* degrate       = GRNstruct.degRates;
* adjacency_mat = GRNstruct.GRNParams.adjacency_mat;
* prorate       = GRNstruct.GRNParams.prorate;
* wtmat         = GRNstruct.GRNParams.wtmat;



