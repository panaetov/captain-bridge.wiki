**Captain Bridge** works with a copy of data fetched from data sources (while operations made in Captain Bridge don't affect original data of data sources).
For this, Captain Bridge periodically fetches data from data sources, normalizes it and saves to Mongo database. This procedure is named "`indexing`". 

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/indexing2.png)

Indexing starts periodically and automatically, but you can trigger indexing manually any moment clicking appropriate buttons on the form of data sources.

Also, see [structure of indexed data](https://github.com/panaetov/captain-bridge/wiki/Indexed-data).

