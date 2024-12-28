To start working with Capitain Bridge client needs to use data from [data sources](#data-sources) which will be represented in metrics, dashboards and planning. 
# Data sources
In Data sources choose a source you need:
![](https://storage.yandexcloud.net/captain-bridge/sources-1.png) 

Fill in form and save. More about this process you may read in [Jira](https://github.com/panaetov/captain-bridge/wiki/Jira).
Now having this data source you may [indexify](https://github.com/panaetov/captain-bridge/wiki/Jira#indexing) it which means to get all new data and changes from chosen data source to your Capitain bridge for further interpretation.

# Where you can use your data?
### Metrics
Metrics is a tool for writing custom requests to data base which was formed during the process of indexing. Custom requests can be made using Mongo or Python and permit to collect and interprete any data you need and represent it the way you need. The result of such request is ready to be represented on [Dashboards](https://github.com/panaetov/captain-bridge/wiki/Dashboards) or to be used in [Plannings](https://github.com/panaetov/captain-bridge/wiki/Plannings).

### Dashboards
Dashboards is a tool to see your [metric](https://github.com/panaetov/captain-bridge/wiki/Metrics) results on a Gant diagram, table or timeseries depending on how each metric was formed. Read more about [dashboards](https://github.com/panaetov/captain-bridge/wiki/Dashboards).

### Planning
Capitan Bridge allows making your own tasks planning among employees and see them in calendar distributed by days. You can indicate issue size and velocities of employees and allow [plannings](https://github.com/panaetov/captain-bridge/wiki/Plannings) tool to count length of each task in the line, supposed finish day considering weekends and days off, as well as to inform you about days of overdue.