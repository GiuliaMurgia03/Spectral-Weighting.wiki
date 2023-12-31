Welcome to the Spectral-Weighting wiki!

The weighted_merge works as follow: 

1. Load the spectral cube fits files list;
2. Open input fits files, and create an output fits file;
3. For each input spectral cube compute the local weights spectral cube;
4. Loop over all spectral channels c:
>     a) Read the local weights image
>     b) Compute the weighted average of the different images
>     c) Write the merge image into the corresponding channel of the output spectral cube
5. Close input and output fits files;
    
