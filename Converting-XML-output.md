## 6. Converting XML Output into Plain Columns of Numbers

iDynoMiCS outputs files in XML form. This is fine for reading data into Matlab, but is difficult to get working with Octave, R, spreadsheets or other software. Thus a program has been written by Chinmay Kanchi in python to convert the XML files into comma-separated values (CSV) text files that can be read by basically any software. 

### Usage

Usage of this file is very simple: open a command prompt / terminal window (In Windows: Start → run → cmd). Call the xml2csv.exe executable, and pass it the directory containing the **agent_State.zip** and **env_State.zip** files. It will then create the CSV files in the current directory for you. 
There is a second, optional, argument, which is the character to be used for commenting out the text header in the CSV file, which otherwise consists solely of numbers. This allows you to comment out text headers if these would interfere with reading in the data in whatever software you use. For Matlab or Octave, use a percentage sign (%). If you are going to use R for processing, the comment character is a hash (#). For spreadsheets, you can leave this argument blank. However, if you use R, you will probably not want to comment out the header line as R will automatically assign the columns to the variable names it finds in the first line of the file.

If you are running this on Unix, or you wish to run the python script rather than the executable on Windows, please note that the _**beautifulsoup**_ and _**NumPy**_ packages are required.

One point of note: if a particular species does not have one of the fields (columns) that the other species have, this column will be left blank. This preserves similarity with the XML file, and prevents problems from different software packages having different notations for missing values such as NA (not available) or NaN (not any number).

***
### [Back to Tutorial Main Menu](https://github.com/kreft/iDynoMiCS/wiki/iDynomics-Tutorial) ###