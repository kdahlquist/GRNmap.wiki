Title: Restructuring the Data Architecture of GRNmap, a Gene Regulatory Network Modeling Application

→ From here… 

A gene regulatory network (GRN) consists of a set of transcription factors that regulate the level of gene expression encoding other transcription factors. The dynamics of a GRN describe how gene expression in the network changes over time. GRNmap is a complex MATLAB software package that uses ordinary differential equations to model the dynamics of medium-scale GRNs from budding yeast, Saccharomyces cerevisiae. The program estimates production rates, expression thresholds, and regulatory weights for each transcription factor in the network based on DNA microarray data, using forward simulations of model dynamics. 

→  … to here is stuff we’ve had from previous abstract(s) **Word Count = 90**

Since v1.0, the program has become more robust and user-friendly after we made design changes, added new features, fixed bugs, implemented a testing framework, and created documentation. Maintaining our project’s past test-driven development methodology and keeping with software engineering standards, we continued to create tests for all new changes and features to speed up debugging, prevent future code regressions, and ensure confidence amongst a rigorous amount of changes. These changes include accommodating disregarded data points and limiting runtime errors. The consequence is a revised data structure of nested matrices with a complete localization of global variables from multiple existing routines and a user interface that warns the user of inadequate data sets. The source code and executable (which contain demo files and can run without a MATLAB license) for the updated version 1.6(?) are available for download at http://kdahlquist.github.io/GRNmap/ under the BSD open source license.

**Total word count = 241**