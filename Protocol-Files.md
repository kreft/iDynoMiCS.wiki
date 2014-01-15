## 4. Protocol Files

iDynoMiCS uses plain-text XML files in order to define the simulation to run; these files are called protocol files. In a protocol file, an XML mark-up is used to define the simulation parameters, including details such as run time, simulated solutes, simulated agents, and included reactions. In this section we describe how this mark-up is used. The overall simulation information is contained within the `<idynomics>` and `</idynomics>` opening and closing tags, and comments are specified with the following syntax: `<!-- this is a comment -->`.

**From December 2013, we are encouraging users to generate their protocol files using the new [online protocol file generator](http://www.biosciences-labs.bham.ac.uk/kreftlab/iDynomics/protocolMaker/index.php). This eases the process of specifying a simulation. However, this does not replace the detail in this tutorial, and the two should be used together while you are becoming familiar with iDynoMiCS.**

We will go through each part of an example protocol file and explain what each part of the mark-up does. For more example protocol files useful as templates when defining your own simulations, look in the _**iDynoMiCS\protocol**_ directory. The included _**example_2D.xml**_ and _**example_3D.xml**_ files are also useful references in creating your own protocol files because they include extensive documentation of each part of the file. Note also in those files that many user-definable labels are prefixed with _**My**_ so that it is clear which labels are reserved and which are free; we follow that convention in this tutorial.

This is a large section of the tutorial and is split into the following sections. We suggest you work through each in order. If you are reading the PDF version of this tutorial on screen, clicking on the section will take you to the relevant page on the iDynoMiCS wiki on github. The information in this document is however the same as that found on the wiki.

### A. [Defining the Simulation-Protocol File Generator Screen 1](https://github.com/kreft/iDynoMiCS/wiki/Defining-the-Simulation---Protocol-File-Generator-Screen-1)
### B. [Starting from Previous State Files (Protocol File Generator Screen 1)](https://github.com/kreft/iDynoMiCS/wiki/Starting-from-Previous-State-Files)
### C. [Defining Solutes and Particle Types (Protocol File Generator Screens 2 & 3)](https://github.com/kreft/iDynoMiCS/wiki/Defining-Solutes-and-Particle-Types)
### D. [Defining the World (Protocol File Generator Screen 4)](https://github.com/kreft/iDynoMiCS/wiki/Defining-the-World)
### E. [Specifying Reactions (Protocol File Generator Screen 5)](https://github.com/kreft/iDynoMiCS/wiki/Reactions)
### F. [Setting up the Solute Fields and Pressure Solvers](https://github.com/kreft/iDynoMiCS/wiki/Solute-Fields-and-Pressure-Solvers)
### G. [Setting up the agentGrid (Protocol File Generator Screen 6)](https://github.com/kreft/iDynoMiCS/wiki/agentGrid)
### H. [Specifying Species (Protocol File Generator Screen 7)](https://github.com/kreft/iDynoMiCS/wiki/Species)

***
### [Back to Tutorial Main Menu](https://github.com/kreft/iDynoMiCS/wiki/iDynomics-Tutorial) ###