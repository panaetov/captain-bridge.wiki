**Captain Bridge** works with copy of data fetched from data sources. Operations over indexed data made in Captain Bridge don't affect original data of data sources.
For this, Captain Bridge periodically fetches data from data sources, normalizes it and saves to Mongo database. This procedure is named "indexing". 

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/indexing.png)

Structure of indexed data is [here](https://github.com/panaetov/captain-bridge/wiki/Indexed-data).

Also, you can trigger indexing manually any moment clicking appropriate buttons on the form of data sources.