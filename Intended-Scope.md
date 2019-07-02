For creating velocity models with seismic ambient noise, the following is a typical workflow:

1.  Download/get data
2. remove instrument response
3. Time Synchronize
4. Remove Mean/Trend, Lowpass to 1/2 nyquist, resample
5. Cut into windows
6. Custom Processing routines, possibly spectral whitening and/or temporal normalization
7. Cross-Correlation
8. Stack cross-correlations
9. Rotate stacked correlations to azimuth/back azimuths
10. Perform Frequency-time analysis to get group and phase velocities
11. Do your science (ex: inversion).

One way to visualize this is with a compute graph
[insert compute graph]

Anxcor's current scope expects the user to do 1-2, and 9-11. In the future we may expand anxcor's abilities to encompass 9 & 10.