Title: Restructuring the Data Architecture of GRNmap, a Gene Regulatory Network Modeling Application

Trixie Anne M. Roque, Chukwuemeka E. Azinge, Justin Kyle T. Torres, John David N. Dionisio, Ben G. Fitzpatrick, Kam D. Dahlquist

__Draft #4__ (comments by @kdahlquist)

A gene regulatory network (GRN) consists of a set of transcription factors that regulate the level of expression of genes encoding other transcription factors. The dynamics of a GRN describe how gene expression in the network changes over time. GRNmap is a complex MATLAB software package that uses ordinary differential equations to model the dynamics of small- to medium-scale GRNs. The program estimates production rates, expression thresholds, and regulatory weights for each transcription factor in the network based on DNA microarray data, using forward simulations of model dynamics. Since our last major release, we have focused on changes that have made GRNmap a much more robust application. We revisited the design, implemented new features, fixed bugs, added new cases to the test suite, and improved documentation.  We localized extraneous global variables by grouping them into a single function call to limit their scope and prevent persistence between subsequent runs, which previously led to incorrect calculations. Additionally, we changed our simple two-dimensional matrix into a nested cell array of matrices to better handle inputs with missing values, which required a paradigm shift in how we constructed our data structure. We also implemented pre-allocation of arrays which makes the program run faster as MATLAB no longer needs to calculate matrix sizes at runtime and ensures matrix operations work smoothly as this method clears previously used data to prevent persistence between runs of differently-sized networks. The open source code and executable are available for download at http://kdahlquist.github.io/GRNmap/ under the BSD license.

**Word Count = 248**

Comments by @kdahlquist
* Since v1.4.4, we have focused on changes "under the hood" and not on things that affect the user experience, per se.
* This is important, GRNmap is not tied to yeast; it can be used with data from any species (it's also not tied specifically to microarray data, just to expression data provided in log2 fold change form).
* I like the detail of the technical section, I won't comment on wordsmithing it at this time.  I got it almost under the size limit by striking some of the release details.