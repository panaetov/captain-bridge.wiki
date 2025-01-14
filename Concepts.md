
# Data sources
Capitain Bridge fetches data from various data sources and normalizes it, so you can use it in metrics, dashboards and planning.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/sources-1.png)

More about confuration of different data sources you may read in specific sections:

* [Atlassian Jira](https://github.com/panaetov/captain-bridge/wiki/Atlassian-Jira)
* [Github](https://github.com/panaetov/captain-bridge/wiki/Github)
* [Gitlab](https://github.com/panaetov/captain-bridge/wiki/Gitlab)
* [Telegram](https://github.com/panaetov/captain-bridge/wiki/Telegram)

After configuration is finished Captain Bridge starts to [indexify](https://github.com/panaetov/captain-bridge/wiki/Indexing) sources periodically. Indexing means that all new data will be fetched, normalized and saved to mongo database.

Structure of normalized data is described [here](https://github.com/panaetov/captain-bridge/wiki/Indexed-data).
  
# [Metrics](https://github.com/panaetov/captain-bridge/wiki/Metrics)
Metrics is a tool for writing custom requests to indexed data which was formed during the process of indexing. Custom requests can be made using
* Mongo query syntax,
* Python script,
* HTTP RPC to user's url.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-1.png)

It allows you to transform normalized data representing it the way you need. The result of such request is ready to be represented on [Dashboards](https://github.com/panaetov/captain-bridge/wiki/Dashboards) or to be used in [Plannings](https://github.com/panaetov/captain-bridge/wiki/Plannings). Read more about [metrics](https://github.com/panaetov/captain-bridge/wiki/Metrics).

# [Dashboards](https://github.com/panaetov/captain-bridge/wiki/Dashboards)
Dashboards is a tool for presentation your [metric](https://github.com/panaetov/captain-bridge/wiki/Metrics)'s results in the form of diagram or table. Read more about [dashboards](https://github.com/panaetov/captain-bridge/wiki/Dashboards).

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/dashboards-1.png)

# [Plannings](https://github.com/panaetov/captain-bridge/wiki/Plannings)
[Plannings](https://github.com/panaetov/captain-bridge/wiki/Plannings) is a tool which shows when assigned issues will be finished so you can plan workload of your team. Planning requires you to indicate how to calculate size of issues and velocities of your employees. The tool automatically calculates durations of assigned issues and renders it on the calendar, taking into account weekends and days off. Also, the tool will inform you about overdue issues.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/planning-1.png)
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/planning-2.png)