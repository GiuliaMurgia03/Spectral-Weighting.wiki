Welcome to the Spectral-Weighting wiki!

Spectral-Weighting can process spectral cubes in FITS format. 
The code has two main functionalities: simulations and spectral merging. 

The simulation mode is used to test the reliability of the merging algorithm. The code can create spectral cubes containing simulated sources, noise, and a random set of interferences of different intensities and spectral occupations. 

The spectral merging accepts as input a list of FITS cubes, each representing observations of the same sky region taken at different times. It provides as output a single cube representing the weighted average of the input cubes.

The weighted_merge works as follow: 

1. Load the spectral cube fits files list;
2. Open input fits files, and create an output fits file;
3. For each input spectral cube compute the local weights spectral cube;
4. Loop over all spectral channels c:
-   Read the local weights image
-   Compute the weighted average of the different image
-   Write the merge image into the corresponding channel of the output spectral cube
5. Close input and output fits files;

The user interacts with the code either with a command line or using a script (the ”pipeline”) where it is possible to set the parameters for the different functions and call the methods in a logical sequence. 

Here you can find the [command line options](https://github.com/GiuliaMurgia03/Spectral-Weighting/wiki/Command-Line-Options)

    