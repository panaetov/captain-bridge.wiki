# Indexed data

## Collections

### datasource_jira_sprints_public
Stores information about sprints in JIRA.

| Key    | Type | Default | Description|
| -------- | ------- |---- |-|
| internal_id  | string | | Unique identifier of sprint inside Captain Bridge database.
| name | string |  | Name of sprint |
| project | string |  | Name of JIRA project. |
| sprint_id | int |  | Identifier of sprint in Jira database. |
| start_date | date |  | Start date of sprint. |
| end_date | date |  | End date of sprint. |
| complete_date | date |  | Date when sprint actually finished. |
| activated_date | date |  | Date when sprint actually started. |
| goal | string |  | Goal of sprint.
| board_names | Array of strings | | List of names of boards of the sprint.
| board_ids | Array of integers | | List of ids of boards of the sprint.
| issues | Array of strings | | List of keys of issues of the sprint.
| jira_internal_id | string | | Identifier of [JIRA](https://github.com/panaetov/captain-bridge/wiki/Atlassian-Jira)
| jira | [Object](#JIRA) | | Jira object to which the sprint belongs.


## Common data structures

### JIRA
