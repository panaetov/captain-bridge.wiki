**Planning** is a tool that
1. predicts finish dates of issues,
2. renders automatic Gantt chart,
3. tracks overdue of issues assigned to your employees.

Finish dates of issues are calculated using
* individual velocities of employees,
* complexity of assigned issues,
* day-offs of employees.

# How to create a Planning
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

Viz., `datetime_to` will always be equal to current date and time, `datetime_from` is less by the value of velocity period than current date and time.


## Issue size field
What field of the [indexed issues](https://github.com/panaetov/captain-bridge/wiki/Indexed-Data#datasource_jira_issues_public) will be used as issue size.

Usually custom field `Story points` is used. Please, see this [example](https://github.com/panaetov/captain-bridge/wiki/Atlassian-Jira#example) to find out how to [index](https://github.com/panaetov/captain-bridge/wiki/Indexing) it.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/plannings-4.png)

## Default issue size
If the planning cannot determine size of the issue, e.g. value specified by `Issue size field` is empty, then this value will be used.

## Terminal states
List of finish statuses of issues. One status per line.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/plannings-5.png)

## Assigned issues
After choosing the [velocity metric](#Velocity-metric) the list of employees from it will be reflected in this section.
To each employee you may assign issues. For each issue there will be calculated the following fields:

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/plannings-6.png)


### Key 
Key of the issue.

### Jira
Datasource [Jira](https://github.com/panaetov/captain-bridge/wiki/Atlassian-Jira) of the issue.

### Status
Current status of the issue.

### Summary
Summary of the issue.

### Size
Size of the issue calculated using [issue size field](#Issue-size-field) and [Default issue size](#Default-issue-size). 

### Finishes in
Predicted finish date of the issue.

### Progress
Progress of the issue (in percent). Progress is recalculated every hour automatically, but you can set it manually any moment.

### Overdue
Show how many days the duration of the issue exceeds planned time, which is calculated using issue size and employee's velocity.

## Gantt
Gantt chart is rendered automatically in accordance with `Assigned issues` tab.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/plannings-7.png)

## Velocities
Tab shows current velocities of employees as a table according to the [velocity metric](#Velocity-metric).

## Day-offs
Tabs allows you to create off days (individual or team) which will be taken into account when calculating finish dates of issues.

# How progress is calculated
Every hour Captain Bridge purpose-built periodic job fetches first not finished issues assigned to every employees. After that, it recalculates progress and overdue of such issues taking into account
* individual velocities of employees,
* day-offs,
* sizes of such issues.
