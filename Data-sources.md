Data sources are services which data can be used for metrics of your team performance.

At the moment Captain Bridge can aggregate data from the following services:
* [Atlassian Jira](https://github.com/panaetov/captain-bridge/wiki/Atlassian-Jira)
* [Gitlab](https://github.com/panaetov/captain-bridge/wiki/Gitlab)
* [Github](https://github.com/panaetov/captain-bridge/wiki/Github)
* [Telegram](https://github.com/panaetov/captain-bridge/wiki/Telegram)

# Indexing
Captain Bridge works with its own copy of data. Operations over indexed data made in Captain Bridge don't affect original data source.
For this, it periodically fetches data from data sources, normalizes it and saves to Mongo database. This procedure is named "indexing". 
Structure of indexed data is [here](https://github.com/panaetov/captain-bridge/wiki/Indexed-data).

Also, you can trigger indexing manually any moment clicking appropriate buttons of interface.
 
 