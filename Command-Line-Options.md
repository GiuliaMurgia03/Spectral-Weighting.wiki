The user interacts with the code either with a command line or using a script (the ”pipeline”) where it is possible to set the parameters for the different functions and call the methods in a logical sequence. 

The command line options are:
*  SpectralWeighting -splat input.fits output.fits [bchan echan]
*  SpectralWeighting [-smooth sigma] -weighted_splat input.fits output.fits size [bchan echan]
*  SpectralWeighting -gaussian_smooth sigma input.fits output.fits
*  SpectralWeighting -local_noise input.fits output.fits size
*  SpectralWeighting [-smooth sigma] -local_weights input.fits output.fits size
*  SpectralWeighting -merge filelist.txt output.fits [bchan echan]
*  SpectralWeighting [-smooth sigma] -weighted_merge exponent filelist.txt output.fits size [bchan echan]
*  SpectralWeighting -simul noise_model outfile.fits nx ny nz nsources sigma_noise [rfi_infile]
*  SpectralWeighting -sum input1.fits input2.fits outfile.fits [f1 f2]
*  SpectralWeighting -add_line input.fits xp yp channel peak width
*  SpectralWeighting -get_spectrum input.fits output.txt [bchan echan]
*  SpectralWeighting -flag input.fits output.fits threshold [bchan echan]

Valid noise models are: white_noise, vertical_noise, horizontal_noise

