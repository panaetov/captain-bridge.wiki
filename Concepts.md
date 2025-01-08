
# Data sources
Capitain Bridge fetches data from various data sources and normalizes it, so you can use it in metrics, dashboards and planning.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/sources-1.png)

More about confuration of different data sources you may read in specific sections:

* [Jira](https://github.com/panaetov/captain-bridge/wiki/Jira)
* Github (TBD)
* Telegram (TBD)

After configuration is finished Captain Bridge starts to [indexify](https://github.com/panaetov/captain-bridge/wiki/Jira#indexing) sources periodically. Indexing means that all new data will be fetched, normalized and prepared for further interpretation.
  
# Where you can use your data?
### Metrics
Metrics is a tool for writing custom requests to data base which was formed during the process of indexing. Custom requests can be made using Mongo or Python and permit to collect and interprete any data you need and represent it the way you need. The result of such request is ready to be represented on [Dashboards](https://github.com/panaetov/captain-bridge/wiki/Dashboards) or to be used in [Plannings](https://github.com/panaetov/captain-bridge/wiki/Plannings).

### Dashboards
Dashboards is a tool to see your [metric](https://github.com/panaetov/captain-bridge/wiki/Metrics) results on a Gant diagram, table or timeseries depending on how each metric was formed. Read more about [dashboards](https://github.com/panaetov/captain-bridge/wiki/Dashboards).

### Planning
Capitan Bridge allows making your own tasks planning among employees and see them in calendar distributed by days. You can indicate issue size and velocities of employees and allow [plannings](https://github.com/panaetov/captain-bridge/wiki/Plannings) tool to count length of each task in the line, supposed finish day considering weekends and days off, as well as to inform you about days of overdue.