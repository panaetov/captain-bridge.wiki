**Planning** is a tool that
1. predicts finish dates of issues,
2. renders automatic Gantt chart,
3. tracks overdue of issues assigned to your employees.

Finish dates of issues are calculated using
* individual velocities of employees,
* complexity of assigned issues,
* day-offs of employees.

# How to create a Planning.
Click button Create above the list of existing plannings.
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/plannings-3.png)

After that the form of new planning will be opened. You need to fill it properly setting the following fields.

## Name
That is the name of planning.

## Velocity metric
Choose [metric](https://github.com/panaetov/captain-bridge/wiki/Metrics) calculating velocities of employees.

Resulted dataset of metric must be a list of dictionaries with keys `name` and `velocity`, e.g.

```
[
    {
        "name": "Employee 1",
        "velocity": 10
    },
    {
        "name": "Employee 2",
        "velocity": 5
    },
    {
        "name": "Employee 3",
        "velocity": 5
    }
]
```

## Velocity period
Choose one from the list. This parameters defines variables [datetime_from and datetime_to](https://github.com/panaetov/captain-bridge/wiki/Metrics#variables) used for calcuating [velocity metric](#Velocity-metric).

Viz., `datetime_to` will be always current date and time, `datetime_from` is less by the value of velocity period.

 as period between now and now minux velocity period, e.g. 1 month.

```
datetime_to = date and time at the moment

datetime_from = datetime_to minus Velocity period
```


You should start from creation of [metric](https://github.com/panaetov/captain-bridge/wiki/Metrics) which counts a velocity of each employee.
After this metric is ready open Plannings tool and press "create".

Name: custom text field.

Velocity metric: choose your previously created metric which gives you the list of employees you will see in this particular planning and counts velocity of each Velocity metricemployee.

Velocity period: 

Issue size field:

Default issue size:

Terminal state: the name of state which Captains Bridge will collect from data source during indexing process and interpret as a signal to mark a task as done and stop its execution time.  

Assigned issues: after choosing the velocity metric the list of employees from it will be reflected in this section. To each employee you may add tasks which will form a timeline. You can add new tasks, delete them and change places. Each task has such parameters as 
Key, data source name, status, shirt summary, size, expected finish days amount (counts automatically), overdue (if any, counts automatically), time spent in percents (counts automatically). 

Gant: all your assigned issues schema you'll see on calendar as Gant. You can widen seen period by adding + 2 weeks before or after and then scroll it back and forward. 

Velocities: it is an additional tab to see the velocities of employees as a table.

Day-offs: here you can add and remove personal days-off of each employee or all of them in scope which will be reflected in calendar and affect expected time limits of tasks.

Don't forget to save your planning before exit.
