![minLSE Equation](https://github.com/kdahlquist/GRNmap/blob/beta/documents/minLSE%20equation.PNG)


Credit to Ben Fitzpatrick

MinLSE represents the least error our least squares error equation can achieve.

Where N stands for number of data points, g stands for genes, t stands for timepoint, f stands for flask, and the dot stands for all flasks at a given timepoint. X<sub>gtf</sub> stands for a given data point at a specific gene, timepoint, and flask. X<sub>gt.</sub> bar stands for the average of all flasks for a timepoint. 

Thus, X is summed over every flask, for every timepoint, for every gene and subtracted from the average of the timepoint, and squared. Finally, the entire result is multiplied by 1 over N where N is the number of data points.



