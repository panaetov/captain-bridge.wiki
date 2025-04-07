# Indexed data

## Collections

### Jira sprints
Stores information about sprints of Atlassian JIRA.

| Key    | Type |  Description|
| -------- | ------- |-|
| internal_id  | string | Unique identifier of sprint inside Captain Bridge database.
| name | string | Name of sprint |
| project | string   | Name of JIRA project. |
| sprint_id | int   | Identifier of sprint in Jira database. |
| start_date | date   | Start date of sprint. |
| end_date | date   | End date of sprint. |
| complete_date | date   | Date when sprint actually finished. |
| activated_date | date   | Date when sprint actually started. |
| goal | string |   Goal of sprint.
| board_names | Array of strings | List of names of boards of the sprint.
| board_ids | Array of integers | List of ids of boards of the sprint.
| issues | Array of strings | List of keys of issues of the sprint.
| jira_internal_id | string | Identifier of [JIRA](https://github.com/panaetov/captain-bridge/wiki/Atlassian-Jira)
| jira | [Object](#JIRA) | Jira object to which the sprint belongs.


### Jira issues
Stores information about issues of Atlassian JIRA.

| Key    | Type |  Description|
| -------- | ------- |-|
| internal_id  | string | Unique identifier of the issue inside Captain Bridge database.
| key | string | Key of the issue |
| summary | string | Summary of the issue |
| description | string | Description of the issue |
| project | string   | Name of JIRA project. |
| created | date   | When the issue was created |
| updated | date   | When the issue was updated last time |
| status | [Object](#Issue-status)   | Status of the issue |
| issue_type | [Object](#Issue-type)   | Type of the issue |
| assignee | [Object](#Person)   | Assignee of the issue |
| creator | [Object](#Person)   | Creator of the issue |
| reporter | [Object](#Person)   | Reporter of the issue |
| components | List of [Object](#Component)   | List of components of the issue |
| links | List of [Object](#Link)   | List of links of the issue to another issues|
| subtasks | List of strings   | Keys of subtasks of the issue|
| changes | List of [Object](#Changes)   | List of changes |
| comments | List of [Object](#Comment)   | List of comments |
| custom_fields | Object   | Custom fields of the issue |
| jira_internal_id | string | Identifier of [JIRA](https://github.com/panaetov/captain-bridge/wiki/Atlassian-Jira)
| jira | [Object](#JIRA) | Jira object to which the sprint belongs.

### Redmine issues
Stores information about issues of Redmine.

| Key    | Type |  Description|
| -------- | ------- |-|
| internal_id  | string | Unique identifier of the issue inside Captain Bridge database.
| id | string | ID of the issue |
| created | date   | When the issue was created |
| updated | date   | When the issue was updated last time |
| subject | string | Subject of the issue |
| description | string | Description of the issue |
| parent_id | string | ID of parent issue |
| assigned_to | [Object](#Attribute)   | Assignee of the issue |
| author | [Object](#Attribute)   | Author of the issue |
| project | [Object](#Attribute)   | Redmine project |
| tracker | [Object](#Attribute)   | Tracker |
| priority | [Object](#Attribute)   | Priority |
| status | [Object](#Attribute)   | Status of the issue |
| journals | List of [Object](#Journal)   | List of changes |
| status | [Object](#Attribute)   | Status of the issue |
| due_date | datetime OR NULL | Due Date
| done_ratio | float | Done ratio
| estimated_hours | integer | Estimated hours
| spent_hours | integer | Spent hours
| total_spent_hours | integer | Total spent hours
| total_estimated_hours | integer | Total estimated hours
| custom_fields_by_name | Object | Dictionary of custom fields' values where custom field's name is a key
| custom_fields_by_id | Object | Dictionary of custom fields' values where custom field's id is a key
| redmine_internal_id | string | Identifier of [Redmine](https://github.com/panaetov/captain-bridge/wiki/Redmine)
| redmine | [Object](#Redmine) | Redmine object to which the sprint belongs.


## Common data structures

### JIRA
Describes parameters of [JIRA](https://github.com/panaetov/captain-bridge/wiki/Atlassian-Jira).

| Key    | Type |  Description|
| -------- | ------- |-|
| internal_id  | string | Unique identifier of the JIRA inside Captain Bridge database.
| name  | string | Name of Jira.
| url  | string | URL of Jira.
| auth_method  | string | Authentication method (`token` or `login + password`).

### Redmine
Describes parameters of [JIRA](https://github.com/panaetov/captain-bridge/wiki/Atlassian-Jira).

| Key    | Type |  Description|
| -------- | ------- |-|
| internal_id  | string | Unique identifier of the JIRA inside Captain Bridge database.
| name  | string | Name of Jira.
| url  | string | URL of Jira.
| auth_method  | string | Authentication method (`token` or `login + password`).

### Issue status
| Key    | Type |  Description|
| -------- | ------- |-|
| id  | string | Unique identifier of status.
| name  | string | Name of status.
| description  | string | Description of status.

### Issue type
 Key    | Type |  Description|
| -------- | ------- |-|
| name  | string | Name of status.
| description  | string | Description of status.
| subtask  | bool | Flag that the issue is a subtask.

### Person
| Key    | Type |  Description|
| -------- | ------- |-|
| key  | string | Key of the person, e.g. JIRAUSER96973.
| name  | string | Name of the person, e.g. panaetov1.
| email  | string | Email of the person.
| display_name  | string | Human readable name of the person, e.g. Panaetov Alexey Alexeevich.
| active  | bool | Flag that the person is active employee.

### Component
| Key    | Type |  Description|
| -------- | ------- |-|
| id  | string | ID of component.
| name  | string | Name of component.

### Link
| Key    | Type |  Description|
| -------- | ------- |-|
| type  | string | Type of link, e.g. "is cloned by".
| issue  | string | Key of the linked issue.

### Change
| Key    | Type |  Description|
| -------- | ------- |-|
| issue  | string | Key of the changed issue.
| author  | [Object](#Person) | Person who made the change.
| created  | date | Date when the change was made.
| field  | string | Field that was changed.
| value_from_string  | string or null | Value before the change.
| value_to_string  | string or null | Value after the change.


### Comment
| Key    | Type |  Description|
| -------- | ------- |-|
| body  | string | Key of the linked issue.
| created | date   | When the comment was created |
| updated | date   | When the issue was updated last time |


### Attribute
| Key    | Type |  Description|
| -------- | ------- |-|
| id  | string | ID
| name | string   | Name
