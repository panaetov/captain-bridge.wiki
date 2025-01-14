Plannings is a tool that automatically builds Gantt diagram and tracks overdue of issues assigned to your employees.

Finish dates of issues assigned to specific employee are calculated using
* individual velocity of the employee,
* complexity of assigned issues,
* day-offs of the employee.


All tasks collected from [data sources](https://github.com/panaetov/captain-bridge/wiki/Data-sources) from a data base in Captains Bridge, so that you may operate these tasks regardless of the main source. Plannings tool allows you to create a timeline of stack of each employee, automatically counts expected deadline for each task depending on employee velocity, task complexity and days off.

### How to create.
You should start from creation of [metric](https://github.com/panaetov/captain-bridge/wiki/Metrics) which counts a velocity of each employee.
After this metric is ready open Plannings tool and press "create".

Name: custom text field.

Velocity metric: choose your previously created metric which gives you the list of employees you will see in this particular planning and counts velocity of each employee.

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
