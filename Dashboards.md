# What are dashboards?
A dashboard is a way of displaying results of several [metrics](https://github.com/panaetov/captain-bridge/wiki/Metrics) in one place in the form of **charts** or **tables**.

# List of dashboards

Go to _**Dashboards**_ section in the main menu.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/dashboards-0.png)

# How to create
Click on button Create above the list of existing dashboards.
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/dashboards-2.png)

After that the form of new dashboard will be opened. You need to fill it properly setting the following fields and sections:

## Name
Field Name obviously is a name of dashboard. Name is the only required field, so you may save your dashboard after filling it and continue editing. Name can be changed any moment.

Name can contain any symbols, but we recommend dividing parts of the name using symbol slash (/) so the final name has the form like `folder_1/folder_2/.../folder_n/name`. If so, dashboards will be grouped by "folders" in the [list](https://github.com/panaetov/captain-bridge/wiki/Dashboards#list-of-dashboards).
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/dashboards-5.png)
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/dashboards-6.png)
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/dashboards-7.png)
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/dashboards-8.png)

## Metrics
In this section you can add and configure presentation view of metrics. 

#### Defining variables
In this section you can specify values for [variables](https://github.com/panaetov/captain-bridge/wiki/Metrics#variables) of metrics added to dashboard. List of variables contains variables of all added metrics. Every dashboard has at least 3 required variables:

* `datetime_from and datetime_to`

Define an interval of dates in which you want to see the result.

* `step`

It is an obligatory variable, but it works only for timeseries. Step means distance on the time axis. You should indicate its value in format like 7d (means 7 days), 5m (means 5 month) etc.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/dashboards-9.png)

#### Adding metrics
You should choose the metric which results you want to see on dashboard. You also may remove it any time and add more metrics. If you add more metrics, they will be added to the list, scroll it up and down to see all metrics you've added. 
One metric also can be used in different dashboards.
After choosing metric its variables will be automatically added to the list of [Variables](#variables).

Click on button "Add metric".
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/dashboards-10.png)

Choose your favourite metric using opened dialog window.
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/dashboards-11.png)

You've done it!
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/dashboards-13.png)

#### Refreshing
To rerender all charts and tables in the dashboard you need to manually click on the button "Refresh".
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/dashboards-14.png)

#### Switching between chart and table

At the moment metric's result may be presented in form of timeseries chart or table.
You can switch way of presentation by changing value of dropdown "Metric type".

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/dashboard-15.png)
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/dashboard-16.png)

Table presentation does not require specific format for metric's result.
At the same time timeseries chart requires for metric's result to be an array of dictionaries with at least two keys "label" and "value" where "values" are required to be numbers. Example of valid metric's result which can be represented on timeseries chart:
```
[
    {
        "label": "Employee Andrei",
        "value": 10
    },
    {
        "label": "Employee Vasily",
        "value": 1
    }
]
```
