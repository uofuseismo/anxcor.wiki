
Crosscorrelation functions derived from Ambient Seismic Noise have broad applicability across geophysics,
from monitoring volcanic activity [[Lobkis and Weaver, 2001](https://scholar.google.com/scholar_lookup?hl=en&volume=110&publication_year=2001&pages=3011&journal=J.+Acoust.+Soc.+Am.&issue=6&author=O.+I.+Lobkis&author=R.+L.+Weaver&title=On+the+emergence+of+the+Green%27s+function+in+the+correlations+of+a+diffuse+field)],
to informing seismic vulnerability assessments [[Prieto, GA and Beroza GC 2008](https://scholar.google.com/scholar?cluster=4969353848435547473&hl=en&as_sdt=0,45)]. The advent of cheap geophones like the [Magseis-Fairfield Zland 3C](https://www.passcal.nmt.edu/content/fairfieldnodal-zland-3-channel-sensor)
have research departments and USGS offices flush with data. These data range from the gigabyte to multi-terabyte scale, and can be a pain to keep organized.

Typical crosscorrelation workflows include read/write operations at every step of signal processing. Even with downsampling and Signal-Noise Ratio data curation,
directories can easily become crowded with thousands of files. The problem is exacerbated by attempts to shove every bit of
meaningful metadata into file names, creating a logistical nightmare for all but those intimately familiar with the datasets.
Additional, the optimized code used to analyse these data often use workflows with a mish-mash of bash, tcsh, sac, fortran, and c scripts;
compiled codes with succinctly (but unreadable) defined variables, and few modularized functions. 

Solutions like [MS Noise](http://www.msnoise.org/), are excellent, well-cited, and stable. At the risk of introducing yet another
standard, we present ANXCOR as a possible solution for data scientists with limited knowledge of cluster compute workflows. 

We mitigate the above problems by 
using [xarray datastructures](http://xarray.pydata.org/en/stable/data-structures.html) for vectorized computations and metadata
persistence. Use of [dask](http://dask.org), [NumPy](http://www.numpy.org), and [SciPy](http://www.scipy.org), allows us to 
create an embarrassingly parallel compute graph. This allows computation to take place almost entirely in RAM, eliminating redundant file proliferation,
while allowing the user to select specific outputs to save to file.

Anxcor also provides abstract classes useful for the user who would like to implement their own correlation methods or
preprocessing steps. Because we defer all parallelization to be handled by [dask](http://dask.org), we can make such 
interfaces concise, readable, and highly modular. 

Because ANXCOR is aimed specifically at [python's datascience ecosystem](https://scipy-lectures.org/intro/intro.html), we believe
we can provide an approach to seismic ambient noise crosscorrelation that provides great utility to users already familiar 
with these packages.