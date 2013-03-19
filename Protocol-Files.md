iDynoMiCS uses plain-text XML files in order to define the simulation to run; these files are called protocol files. In a protocol file, an XML mark-up is used to define the simulation parameters, including details such as run time, simulated solutes, simulated agents, and included reactions. In this section we describe how this mark-up is used. The overall simulation information is contained within the <idynomics> and </idynomics> opening and closing tags, and comments are specified with the following syntax: <!-- this is a comment -->.

We will go through each part of an example protocol file and explain what each part of the mark-up does. For more example protocol files useful as templates when defining your own simulations, look in the _**iDynoMiCS\protocol**_ directory. The included _**example_2D.xml**_ and _**example_3D.xml**_ files are also useful references in creating your own protocol files because they include extensive documentation of each part of the file. Note also in those files that many user-definable labels are prefixed with ‘_**My**_’ so that it is clear which labels are reserved and which are free; we follow that convention in this tutorial.

This is a large section of the tutorial and is split into the following sections. We suggest you work through each in order:
* Defining the Simulation
* Starting from Previous State Files
* Defining Solutes and Particle Types
* Defining the World
* Specifying Reactions
* Setting up the Solute Fields and Pressure Solvers
* Setting up the agentGrid
* Specifying Species

***
### [Back to Tutorial Main Menu](https://github.com/kreft/iDynoMiCS/wiki/iDynomics-Tutorial) ###