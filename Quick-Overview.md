Here's a quick overview of what anxcor can do.

Assuming you've already installed it according to the installation instructions, 

[still building]

## Basic Usage
We're gonna use obsplus to help us with loading waveform data, so go ahead install obsplus as indicated above.

Next, using your favorite editor, import the following:
```python
from obsplus.bank import WaveBank
from obspy.core import Stream, Trace
from anxcor.core import Anxcor, AnxcorDatabase
```
Anxcor needs to be provided AnxcorDatabase objects in order to access your data. So first, lets create one by encapsulating an obsplus wavebank. Our object needs to implement a get_waveforms() and a get_stations() method. We'll go ahead and instantiate this class with a directory link pointing to our seismic data on file. If there is a ton of data in this directory, it might take awhile to instantiate properly. Note that Anxcor expects you, the user, to remove the response from your data as desired. 
```python
class WavebankWrapper(AnxcorDatabase):

    def __init__(self, directory):
        super().__init__()
        self.bank = WaveBank(directory)
        import warnings
        warnings.filterwarnings("ignore")

    def get_waveforms(self, **kwargs):
        stream =  self.bank.get_waveforms(**kwargs)
        traces = []
        for trace in stream:
            data = trace.data[:-1]
            header = {'delta':np.floor(trace.stats.delta*1000)/1000.0,
                      'station': trace.stats.station,
                      'starttime':trace.stats.starttime,
                      'channel': trace.stats.channel,
                      'network': trace.stats.network}
            traces.append(Trace(data,header=header))
        return Stream(traces=traces)

    def get_stations(self):
        df = self.bank.get_uptime_df()

        def create_seed(row):
            network = row['network']
            station = row['station']
            return network + '.' + station

        df['seed'] = df.apply(lambda row: create_seed(row), axis=1)
        unique_stations = df['seed'].unique().tolist()
        return unique_stations
        
source_dir = '..path/to/your/seismic/data..'
bank = WaveBank(source_dir)
```
Now we can make our Anxcor object. We need to provide it a window_length in seconds. say.. 15 minutes.
```python
anxcor = Anxcor(window_length=15*60.0)
```
Anxcor applies this window to a list of starttimes provided by us, and can generate that list of windows if we provide it  start times, stop times, and window overlap percent. All times used by ancor are assumed to be UTCDateTime.timestamp seconds. See [UTCDateTime](https://docs.obspy.org/packages/autogen/obspy.core.utcdatetime.UTCDateTime.html) for more details. 

We'll get starttimes to correlate over an hour after the given starttime with 25% window overlap.
```python
# replace starttime_stamp with your specific starttime_stamp
starttime_stamp = 0.0
times = anxcor.get_starttimes(starttime_stamp, starttime_stamp + 4* 15*60, 0.25)
```
Now lets add the dataset and process the times! Each dataset provided to Anxcor requires an accompanying name to keep track of metadata. we'll call this name 'test' for now
```python
anxcor.add_dataset(bank, 'test')
result = anxcor.process(times)
```
If you want to parallelize this process using dask, provide a dask client:
```python
from dask.distributed import Client
client = Client()
result=anxcor.process(times,dask_client=client)
```
There you have it. Within a few seconds, anxcor will give you back a correlated, stacked, and combined [XArray DataSet](http://xarray.pydata.org/en/stable/data-structures.html#dataset). The Dataset has dimensions of channel, station_pair, and time. Attached metadata can be accessed via the ```.attrs``` property, and contains all relevant metadata extracted from the original crosscorrelations. 

if you'd rather have the data as an obspy stream, anxcor provides a conversion option:

```python
 streams = anxcor.xarray_to_obspy(result)
```
