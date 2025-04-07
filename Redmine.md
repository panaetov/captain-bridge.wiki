# Prerequisites
Before adding a new data source, please, activate API integration in the settings of your Redmine instance.

For this, go to interface of your Redmine on https://your-redmine-url/settings?tab=api and set up all checkboxes.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/redmine-4.png)


# List of Redmines
Go to `Data sources --> Redmine` section in the main menu.
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/redmine-1.png)

# How to create
Click the button _**Create**_ above the list of existing data sources.

After that the form of new metric will be opened. It has the following fields and sections:

## Name
Name of the data source, custom text field.

## URL
URL of the your Redmine interface, e.g. https://redmine.your-company.eu/

## Authentication method
Specifies how Captain Bridge will be authenticated by Redmine during indexing when reading data of issues.
Choose one from the list: `Login + Password` or `Personal token`.

## Login and Password
If `Authentication method` is `Login + password` , then you need to specify login and password of user with sufficient priviledges for reading information about issues and sprints.

## Personal Token
If `Authentication method` is `Personal Access Token` , then you need to specify access token of user with sufficient priviledges for reading information about issues and sprints.

## Projects
Name of all projects you want Captain Bridge to collect information about. One project name per line, each name should be written equally to how it is written in data source.

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/redmine-2.png)

## Indexing
This section shows results of [indexing](https://github.com/panaetov/captain-bridge/wiki/Indexing).

Also, you can manually start indexing by clicking the buttons:
* `Indexify redmine` to indexify only changes from last indexing.
* `Indexify redmine [last 3 month]` to indexify all changes for the last 3 months.
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/redmine-3.png)
