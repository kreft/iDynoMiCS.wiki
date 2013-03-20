## 2(B): Running iDynoMiCS from the Eclipse Environment

If you are viewing or developing the iDynoMiCS source code using Eclipse, you may run simulations through this environment as well. To do this, from the _**Run**_ menu select _**Run Configurations**_. In the left-side list highlight _**Java Application**_, and then click the upper-left icon (blank page with a plus symbol) to create a new application. You may name the application whatever you like, though it’s often best to have it match the project name. Then fill in the _**Project**_ field with your project name and the **Main class** field with _**idyno.Idynomics**_. (The next figure illustrates how the fields should be set.)

![EclipseRun1](http://www.biosciences-labs.bham.ac.uk/kreftlab/idynomics/tutorial_images/eclipse_run.jpg)

After creating the application, we will set some runtime options. To do this, select the _**Arguments**_ tab and in the _**VM arguments**_ box enter the following: _**-Xms300m -Xmx600m**_ (shown in the following figure). These options set the iDynoMiCS memory usage: 300 MB minimum and 600 MB maximum; you may wish to change these values depending on the performance capabilities of your system.

![EclipseRun2](http://www.biosciences-labs.bham.ac.uk/kreftlab/idynomics/tutorial_images/eclipse_run2.jpg)

No argument is required in the _**Program arguments**_ box, because when run iDynoMiCS will ask you to choose a protocol file.

![EclipseRun3](http://www.biosciences-labs.bham.ac.uk/kreftlab/idynomics/tutorial_images/eclipse_run3.jpg)

***
### [Back to Running a Simulation](https://github.com/kreft/iDynoMiCS/wiki/Running-a-Simulation) ###

