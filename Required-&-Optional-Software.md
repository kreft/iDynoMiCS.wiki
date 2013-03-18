## Required and Optional Software for Running iDynoMiCS ##

iDynomics requires the following:

### [Java Platform Development Kit (JDK) for developing, compiling and testing Java programs (we have developed under Java 6)](http://www.oracle.com/technetwork/java/javase/downloads/jdk-6u25-download-346242.html) ###

To determine whether a Java Virtual Machine is installed in your computer, open a Command Prompt/Terminal window (In Windows From the Start menu choose ‘Run’ and type ‘cmd’) and type ‘java –version’. If a Java run-time engine is installed, the screen should return a message stating what version of Java is installed.
If you do not have a Java runtime engine installed or if the version is earlier than 1.5, you will need to install the newest JVM from the link above

### [The Latest Release of iDynomics](https://github.com/kreft/iDynoMiCS/wiki/Downloading-the-code-to-run-iDynomics) ###

The iDynoMiCS code can be accessed in two different ways.

1. Download the latest stable release following the instructions in [Section A: Downloading the code to run iDynomics](https://github.com/kreft/iDynoMiCS/wiki/Downloading-the-code-to-run-iDynomics) . This is a zip file, and is a snapshot of iDynoMiCS at a particular time-point. This is the most stable version to use. Updates are released every so often. From version 1.2 onwards (coming mid-2013), iDynoMiCS will automatically check whether it is the latest version and if not offer you the opportunity to automatically upgrade to the latest version.

1. If you want to be at the 'bleeding edge', then you can download the version from the Github repository. This version will contain alterations and fixes that have yet to be rolled into a stable update. As this is the case, the version may not necessarily be as stable as the last stable release. However, if you wish to go down this route, follow the instructions in [Section B: Downloading the code to run iDynomics](https://github.com/kreft/iDynoMiCS/wiki/Downloading-the-code-to-run-iDynomics)

### [Matlab](http://www.mathworks.co.uk/products/matlab/) ###

The Matlab software requires a software license, though many universities have a site-license allowing use on your own computer; check with your IT department regarding Matlab availability. If you do not have access to Matlab, you may consider the open-source software [Octave](http://www.gnu.org/software/octave/) as an alternative.

In order to use the provided Matlab routines, you need to add the iDynoMiCS Matlab routines to your Matlab path. To do this, open Matlab and choose _**File -> Set Path**_. Press the _**Add with Subfolders**_ button, and choose the _**iDynoMiCS\results_analysis_matlab**_ directory. 

![Matlab](http://www.kieranalden.info/update/matlab1.jpg)

Verify that the folders are visible (as shown above), then click ‘Save’ and ‘Close’. Test that the path is correct by typing _**help showRunInfo**_ at the Matlab command line; there will be no error if the path was set correctly.

![Matlab](http://www.kieranalden.info/update/matlab2.jpg)

### [POV-Ray for rendering images (we have been using version 3.6)](http://www.povray.org/download/#binaries) ###

Install POV-Ray from the link above. When choosing the installation directory, it will make things easier later if you pick a path easy to write (e.g. C:\idynomics\povray). You can define the rendering settings using .ini files. One example can be seen in the file example_povray.ini that we have included in the "povray_ini_inc_files" folder within the iDynomics download. This example renders images in .png format and sets the width/height of the images to 780 pixels. You can load this file from PovRay, check under the _**Render**_ menu the option **Edit settings/render** and browse to the directory containing the example_povray.ini file. Then choose _**Set but don't Render**_ and PovRay will now use the settings contained in the ini file to render the images.

![PovRay1](http://www.kieranalden.info/update/povray1.jpg)

NOTE: Some people have reported trouble with using POV-Ray version 3.6 and QuietPOV on Windows Vista. If you are running Vista, it seems you must use POV-Ray version 3.5. Install the software in a folder other than Program Files, and before trying to run the software, browse to the installed directory and into the ‘bin’ directory (e.g. C:\idynomics\POV-Ray for Windows v3.5\bin). Then right-click on the file pvengine.exe, look in the menu _**Compatibility**_ and select **Make compatible for Win89/ME**, and allow all users full access. This procedure has solved the problem for some users.

QuietPOV is a GUI Extension for POV-Ray for Windows that allows the user to start and stop renders in POV-Ray from the command-line. As the name suggests, it stops POV-Ray from popping up the POV-Ray window in the foreground upon starting a new render. It is not necessary but makes using POV-Ray more tolerable. To install QuietPOV, run the QuietPOV-install.exe file. Then start POV-Ray from the Start menu, and check under the ‘GUI-Extensions’ menu that QuietPOV is enabled (as shown below). Finally, choose a default resolution to render your images (also shown below) and close POV-Ray. You can still perform your simulations without QuietPOV, recent releases of POV-Ray seem to be missing this GUI extension.

![PovRay1](http://www.kieranalden.info/update/povray2.jpg)
![PovRay1](http://www.kieranalden.info/update/povray3.jpg)

### [Eclipse Classic SDK (we have been using release 3.6)](http://www.eclipse.org/downloads/) ###

The Eclipse software is really only necessary if you are interested in exploring or further developing the iDynoMiCS source code. Download the newest stable release from the link above and install Eclipse into the directory of your choice (the local directory holding the iDynoMiCS software is fine). At the root of the eclipse directory, there is an executable file called _**eclipse.exe**_ that you will use to launch Eclipse. To create a desktop shortcut for this executable, right-click on the .exe file and choose _**Send to -> Desktop**_. You should also add a shortcut to your Start menu folder for convenience. 

When you first start Eclipse, the software will ask you to define your workspace; it is best to choose something simple like _**C:\java**_. After choosing the directory, close the introduction screen.

Now we need to create a new Java project based on the iDynoMiCS source code. To do this, click on **File -> New -> Java Project**; this will open a window where you will define the new project. Write _**iDynoMiCS**_, select the _**Create project from existing source**_ option, and browse to the _**iDynoMiCS**_ directory of the code you have downloaded. (See the image below for an example.) Finally, click the **Finish** button. Now in the left panel there should be a project with the ‘src’ and other directories contained inside.

There are other sections of this wiki that detail how to contribute to the development of iDynomics by making code changes within Eclipse and uploading these to the iDynomics repository. We don't cover this explicitly in the tutorial, but check out the other sections of the wiki for information on how to do this.

[IMAGE]

There is one additional setting to change in order to make use of Eclipse friendlier. From the _**Package Explorer**_ perspective on the left, click on the small downward arrow (called the _**View**_ Menu, shown in a red circle on the next figure) and choose _**Package Presentation -> Hierarchical**_. Then on the left side of the screen you have a browser to navigate easily through the packages, and on the right side you can find an outline which summarizes all the methods of the current class.

### [ImageMagick for modifying and converting output images and movies (used by some Matlab scripts)](http://www.imagemagick.org/script/binary-releases.php) ###

ImageMagick is a set of tools for manipulation of images, and is used by several Matlab routines in order to render simulation output and create animations of the biofilm state during a simulation. You may download an installer for the ImageMagick suite from the link above. Look for the _**Binary Releases**_ link on the left, and you can just choose their suggested download for your particular platform. It is okay to install to the default location.


## Optional Software

Also, you could use the following:
* [R for statistical computing (we have been using version 2.16)](http://www.r-project.org/)
* [SciTE, a text editor (good for xml, java, etc.)](http://www.scintilla.org/SciTEDownload.html)
* [Gifsicle for creating, cropping, optimizing animated gifs (we have been using version 1.62)](http://www.lcdf.org/gifsicle/)
* [IrfanView, a fast graphic viewer, converter, etc. for Windows](http://www.irfanview.com/)
