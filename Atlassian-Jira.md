Jira datasource describes a way to indexify data from [Atlassian JIRA](https://www.atlassian.com/software/jira).

# List of JIRAs
Go to `Data sources --> JIRA` section in the main menu.
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/jira-2.png)

# How to create
Click on button _**Create**_ above the list of existing data sources.

After that the form of new metric will be opened. It has the following fields and sections:

## Name
Name of the data source.

## URL
URL of the your JIRA interface, e.g. https://jira.your-company.eu/

## Authentication method
Choose one from the list. `Login + Password` or `Personal token` are those which you use to enter directly to your instance of [Atlassian JIRA](https://www.atlassian.com/software/jira). Captain Bridge will use them to enter and collect parameters of issues and sprints.

## Login and Password
If `Authentication method` is chosen as `Login + password` , then you need to specify login and password of user with sufficient priviledges for reading information about issues and sprints.

## Personal Token
If `Authentication method` is chosen as `Personal Access Token` , then you need to specify access token of user with sufficient priviledges for reading information about issues and sprints.

## Projects
Name of all projects you want Captain Bridge to collect information about. One project name per line.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/jira3.png)

## Custom fields
Captain Bridge [indexes](https://github.com/panaetov/captain-bridge/wiki/Indexing) many of main fields of [issues](https://github.com/panaetov/captain-bridge/wiki/Indexed-Data#datasource_jira_issues_public). But many clients have custom fields for issues. If so, and you want them to be indexed, then specify them in this section.

**Source field** - label of custom field in the interface of [Atlassian JIRA](https://www.atlassian.com/software/jira).

**Target field** - key of the field in the object `custom_fields` of [normalized issue](https://github.com/panaetov/captain-bridge/wiki/Indexed-Data#datasource_jira_issues_public)

### Example
Set field `Story Points` to 12
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/jira6.png)

and add field `Story Points` to the list of custom fields
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/jira9.png)

Wait 1 minute for indexing is finished. Indexed issue CB-47 will look like

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/jira8.png)

## Indexing
This section shows results of [indexing](https://github.com/panaetov/captain-bridge/wiki/Indexing).

Also, you can manually start indexing click buttons
* `Indexify JIRA` to indexify only changes from last indexing.
* `Indexify JIRA [last 3 month]` to indexify all changes for the last 3 months.
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/jira10.png)
