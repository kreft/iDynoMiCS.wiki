## Introduction ##

The iDynoMiCS package provided has all files located in the directory _**iDynoMiCS**_ and its subdirectories. For those just exploring the use iDynoMiCS, this structure is perfectly adequate; however, we recommend that users who run many iDynoMiCS simulations store their protocol files in an entirely separate directory as simulations will produce GB of data so it is better to separate the code from the simulation output. For example, if you store data on drive “D:”, you could make a directory “D:\eclipse\iDynoMiCS” to keep the source code (within the Eclipse workspace if you are editing the source code with eclipse), and another directory “D:\runs” to put your protocol files so all simulation output will end up in subdirectories of “D:\runs”.

At the end of each simulation the state of the random number generator (described in more detail in the Supporting Information of [Lardon et al. 2011](http://dx.doi.org/10.1111/j.1462-2920.2011.02414.x)) is output as a “random.state” file in the same directory as the protocol file. Whenever a simulation starts, iDynoMiCS will look first for a random.state file in the same directory as the protocol file used to start iDynoMiCS, and will use it as the random seed if it is present; this is to allow multiple replicates of a simulation (with identical settings in the protocol file) to run with non-overlapping random numbers, being drawn from consecutive regions of the cyclic random number stream. Care should be taken that random.state files are not read in when the user does not desire them to be read in: a simple step is to store protocols in separate subdirectories.

## Running iDynoMiCS ##

There are two (main) ways to run iDynoMiCS simulations, depending on whether you want to use the Eclipse environment or not. We will show how to run iDynoMiCS using both methods:

* ### [Run using the RunIdyno.py File](https://github.com/kreft/iDynoMiCS/wiki/iDynoMiCS-using-RunIdyno.py) ###

* ### [Run using the Eclipse Environment](https://github.com/kreft/iDynoMiCS/wiki/iDynoMiCS-using-Eclipse) ###

***
### [Back to Tutorial Main Menu](https://github.com/kreft/iDynoMiCS/wiki/iDynomics-Tutorial) ###


