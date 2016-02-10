Once we are satisfied with our MATLAB code, we can compile the GRNmap code into an executable which will be distributed on GitHub and our website.

To make the executable file for MATLAB:

1. Download all the MATLAB code for GRNmap and save in a single directory.

2. Open MATLAB and go to the directory titled "matlab".

3. Click on "Apps" at the top of the window and then click "Application Compiler".

4. Click the plus sign under "Main File" next to the pink textbox. A new window will pop-up.

5. Select the file "GRNmodel.m". Click "Open".

6. Replace the name "GRNmodel" with "GRNmap" and click the checkbox for "Runtime included in package". Don't worry about the version number dialog box. Use the default value, and manually change it to the appropriate version number after it has been compiled. We do this because the MATLAB compiler requires version numbers in major form.

7. Make sure that all the ".m" files are under "Files required for your application to run". If not, click on the plus sign at the lower right corner and add the files.

8. Click on the green check symbol named "Package".
