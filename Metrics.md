Metrics is a tool for writing complex requests to indexed data which was formed during the process of indexing. 

### List of metrics

Go to _**Metrics**_ section in the main menu.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-2.png)

### How to create.

Click on button _**Create**_ above the list of existing metrics.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-5.png)

After that the form of new metric will be opened. You need to fill it properly setting the following fields.

#### Name
Field _Name_ obviously is a name of metric.

Name can contain any symbols, but we recommend dividing parts of the name using symbol **slash (/)** so the final name has the form like `folder_1/folder_2/.../folder_n/name`. If you do this, metrics will be grouped by "folders" in the [list](#list-of-metrics).

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-6.png)
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-7.png)
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-8.png)
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-9.png)


#### Variables
Variables are input parameters of request. You can read their values inside metric queries and make your metrics reusable for different input values.

Variables allow you to create more interactive and dynamic metrics. Instead of hard-coding things like server, application, and sensor names in your metric queries, you can use variables in their place.

Variables are displayed as dropdown lists at the top of the dashboard containing metric. These dropdowns make it easy to change the data being displayed in your dashboard.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-10.png)

Metric can have any number of variables. Initially it has two preset variables `datetime_from` and `datetime_to` which will be automatically set to chosen dates if metrics is used on dashboard.

#### Stages
Calculation of request can be splited to several stages similar to how the aggregation works in mongo ([Aggregation Operations](https://www.mongodb.com/docs/current/aggregation/)).

Every stage has a name. Stage accepts arbitrary number of input datasets and transforms them to one result dataset.

One of stages must be marked as terminal. Output dataset of terminal stage is a result of metric.
 
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/stages-principle-2.png)

