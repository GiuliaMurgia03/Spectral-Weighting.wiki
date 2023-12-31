Welcome to the Spectral-Weighting wiki!

The weighted_merge works as follow: 

1. 1. Load the spectral cube fits files list;
1. 2. Open input fits files, and create an output fits file;
1. 3. For each input spectral cube compute the local weights spectral cube;
1. 4. Loop over all spectral channels c:
1. >     a) Read the local weights image
1. >     b) Compute the weighted average of the different images
1. >     c) Write the merge image into the corresponding channel of the output spectral cube
1. 5. Close input and output fits files;
    
