
# Data sources
Capitain Bridge provides access to data from various data sources. For this, it fetches data, normalizes it and saves to local database, so you can read it in metrics, dashboards and planning.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/sources-1.png)

More about confuration of different data sources you may read in specific sections:

* [Atlassian Jira](https://github.com/panaetov/captain-bridge/wiki/Atlassian-Jira)
* [Github](https://github.com/panaetov/captain-bridge/wiki/Github)
* [Gitlab](https://github.com/panaetov/captain-bridge/wiki/Gitlab)
* [Telegram](https://github.com/panaetov/captain-bridge/wiki/Telegram)

After configuration of datasource is finished Captain Bridge starts periodic [indexing](https://github.com/panaetov/captain-bridge/wiki/Indexing) of data from datasource. Indexing means that all new data will be fetched, normalized and saved to mongo database.

Structure of normalized data is described [here](https://github.com/panaetov/captain-bridge/wiki/Indexed-data).
  
# [Metrics](https://github.com/panaetov/captain-bridge/wiki/Metrics)
Metrics is a tool for writing complex requests to indexed data resulted by indexing. Custom requests can be made using
* Mongo query syntax,
* Python script,
* HTTP RPC to user's url.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-1.png)

Query constructor allows you to transform data in any way you need. The result of such request can be represented on [Dashboards](https://github.com/panaetov/captain-bridge/wiki/Dashboards) or to be used in [Plannings](https://github.com/panaetov/captain-bridge/wiki/Plannings). Read more about [metrics](https://github.com/panaetov/captain-bridge/wiki/Metrics).

# [Dashboards](https://github.com/panaetov/captain-bridge/wiki/Dashboards)
Dashboards is a tool for presentation your [metric](https://github.com/panaetov/captain-bridge/wiki/Metrics)'s results as a table or a chart. Read more about [dashboards](https://github.com/panaetov/captain-bridge/wiki/Dashboards).

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/dashboards-1.png)

# [Plannings](https://github.com/panaetov/captain-bridge/wiki/Plannings)
[Plannings](https://github.com/panaetov/captain-bridge/wiki/Plannings) is a tool which predicts finish dates of assigned issues, so you can plan workload of your team. Planning requires you to indicate how to calculate size of issues and velocities of your employees. The tool automatically calculates durations of assigned issues and renders it on the Gantt chart, taking into account weekends and individual days off. Also, the tool will inform you about overdue issues.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/planning-1.png)
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/planning-2.png)