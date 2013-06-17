## iDynomics Tutorial: Introduction ##

![iDynomics Logo](http://www.biosciences-labs.bham.ac.uk/kreftlab/idynomics/images/iDynoMiCS_logo.gif)

The iDynoMiCS software simulates the growth of microbial communities. iDynoMiCS is written in Java, and uses XML protocol files that allow one to specify easily many different types of simulations. iDynoMiCS writes plain-text XML files as output, and these may be processed using any number of software tools (though we provide some general post-processing routines that run in Matlab and R). In addition to XML files, iDynoMiCS also writes files for POV-Ray, which is used to render 3-D images of the simulation. A ‘default’ installation of iDynoMiCS will require the following software:

* [A Java Virtual Machine](http://www.java.com/en/download/index.jsp): for running simulations
* [Matlab](http://www.mathworks.co.uk/products/matlab/): for post-processing of simulations results
* [POV-Ray](http://www.povray.org) (and the QuietPOV extension, if desired): for visualizing agent locations
* [Eclipse (Java Development Environment)](http://www.eclipse.org/): for viewing or modifying the iDynoMiCS source code
* [ImageMagick](http://www.imagemagick.org/script/index.php): for modifying output images and movies (used by some Matlab scripts)

In practice, only the first is truly required to run iDynoMiCS, though interpretation of simulation results requires the Matlab/POV-Ray combination or some other post-processing tools. Those interested in the particular details of modeling, or who wish to extend iDynoMiCS to model new problems, will benefit from installing Eclipse.

This tutorial describes the installation of the required software and how to run simulations. We will describe how to specify simulations using the XML protocol files, and will provide a brief introduction into post-processing simulation results using Matlab. This tutorial may have been constructed using Microsoft Windows, yet like any Java program, iDynoMiCS also runs on other operating systems including MacOS X and Linux. There are also Matlab, POV-Ray and Eclipse versions for those operating systems.

## Tutorial Sections  ##

### 1. [Required Installations](https://github.com/kreft/iDynoMiCS/wiki/Required-&-Optional-Software) ###
### 2. [Changes in Version 1.2](https://github.com/kreft/iDynoMiCS/wiki/Changes-in-Version-1.2) ###
### 3. [Running a Simulation in iDynoMiCS](https://github.com/kreft/iDynoMiCS/wiki/Running-a-Simulation) ###
### 4. [Protocol Files](https://github.com/kreft/iDynoMiCS/wiki/Protocol-Files) ###
### 5. [Result Files](https://github.com/kreft/iDynoMiCS/wiki/Result-Files) ###
### 6. [Matlab Routines to Analyse 2D Simulations](https://github.com/kreft/iDynoMiCS/wiki/Matlab-Routines) ###
### 7. [Converting XML Output into Plain Columns of Numbers](https://github.com/kreft/iDynoMiCS/wiki/Converting-XML-output) ###
### 8. [R Routines to Analyse 2D Simulations](https://github.com/kreft/iDynoMiCS/wiki/R-Routines) ###
### 9. [Automatic Update of iDynoMiCS](https://github.com/kreft/iDynoMiCS/wiki/Automatic-Update) ###
### 10.[Issues and Suggestions](https://github.com/kreft/iDynoMiCS/wiki/Issues-and-Suggestions) ###