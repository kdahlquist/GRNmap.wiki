Once we have created a version of the software that we are ready to release, we have to take following steps. 

1. At this point we have updated the MATLAB code in the beta branch. [Merge](http://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) the beta branch with the master branch. You do this by first switching to the master branch, then using git merge to merge in the beta branch. Then, push your merge to master.

    ``` bash
    $ git checkout master
    Switched to branch 'master' 
    $ git merge beta
    $ git push

    ```

2. You should already be in the master branch at this point. Now we must create a tag. The version number convention that we follow is that the release versions of GRNmap will be of the form version x.a, where x is any number and a is any number, such as 1.10. Note that we cannot have a third number (as in "b" in x.a.b) in the semantic versioning because the MATLAB compiler does not support the third number and we need the both the code and the compiled version of that code to carry the same version number.

   You create a tag with the following code.
    ```bash
    # git tag [version name] [commit number]
    # example
    git tag "v1.0.6" 3fe4520093
    ```

   If we type git tag we should see the previous tags along with our new tag.

    ```bash
    $ git tag
    v1.0
    v1.2
    v1.4
    v1.6
    ```
3. Now that we have the tag we're almost ready for the release. Use MATLAB to [create an executable of the code](https://github.com/kdahlquist/GRNmap/wiki/How-To-Create-a-New-Executable-for-GRNmap-using-MATLAB-Compiler). Remember, we never commit this executable. Rather, we commit the different versions of the MATLAB code from which we can compile the executable.

4. Take the executable, the most recent version of the [MATLAB Runtime Compiler library](http://www.mathworks.com/products/compiler/mcr/), and any other files we want to include in the release and put them in a zip file. Here are instructions for zipping files in [Windows](http://windows.microsoft.com/en-us/windows-8/zip-unzip-files) and [Mac](http://support.apple.com/kb/ph4048). At minimum, we require the following files: 
    * GRNmap.exe
    * MyAppInstaller_mcr.exe
    * readme.txt
    * splash.png

5. Once we have the zip file, go to the GRNmap repository and go to the release sections. It should be in the ribbon close to the top of the page. Once you're in the Release Page, click on the "Draft a new release" button. Here, choose the tag we've just created in the master branch. The tag version should say something like vx.x@Target:master. Input the title and the description of the new version. Upload the zip file containing the executable into the section that says "Attach binaries by dropping them here or selecting them."

6. Save the release as a draft. When all team members are satisfied with the draft, release the draft by clicking on "Release Draft".

Note to update this page with checklist about updating About page, News page, Zenodo-derived DOI, etc. See https://github.com/dondi/GRNsight/wiki/Release-Procedure for reference.