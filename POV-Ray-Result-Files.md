## 4(C): POV-Ray Files

### Render Files to Create Images

The .pov files written by iDynoMiCS may be rendered into images individually by right-clicking on the file in an explorer window and selecting the _**Render**_ command. (That this command is available of course requires that POV-Ray was installed correctly.) You may render multiple files sequentially in the same manner simply by selecting more than one command before selecting _**Render**_.

However, these files may also be rendered using a few Matlab routines. To use these routines, you must first open the _**getProgramPath.m**_ file located in the _**iDynoMiCS\results_analysis_matlab\routines_2d\utilities**_ directory and edit the paths to the **Pov-Ray**, **QuietPOV**, and **ImageMagick** software installations to match your computer’s configuration (where you installed the software). The example locations already in the file should give you an idea what the paths on your system might be.

After editing this Matlab file, you may create images from the .pov files using the createPics command, for example with a call such as:
_**createPics(‘all’);**_

Passing in the _**all**_ argument will render images for all .pov files in the current directory, and if none are present will first unzip the _**povray.zip**_ file to create the files. This routine will also accept _**last**_ or a number in order to render the last iterate or a particular iterate, respectively.

### Making Movies from Output Files

To make a movie from the .pov files, use the createMovie routine. For example, use the following command:
_**createMovie(‘myMovie.gif’);**_

where myMovie.gif is the name of the output movie file. Running the command like this will first create images from the .pov files (using createPics('all’)), but if you have previously rendered the images you may instead pass in ‘true’ for the second argument to use the already existing files:
_**createMovie(‘myMovie.gif’, ‘true’);**_

This routine will produce movie file formats ending in _**.gif**_, _**.avi**_, and _**.mpg**_. To produce a different output format simply change the name passed into the routine, for example:
_**createMovie(‘myMovie.avi’);**_

### Customising Images

If a simulation has been run and you would like to change the color of one or more species in the POV-Ray files (for example if you mistakenly set two species to be the same color), you may edit the _**sceneheader.inc**_ file and change the RGB components of the colors declared for each species.

***
### [Back to Result Files](https://github.com/kreft/iDynoMiCS/wiki/Result-Files) ###