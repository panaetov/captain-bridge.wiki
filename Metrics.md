Metrics is a tool for writing complex requests to [indexed data](https://github.com/panaetov/captain-bridge/wiki/Indexed-Data) which was formed during the process of [indexing](https://github.com/panaetov/captain-bridge/wiki/Indexing). 

# List of metrics

Go to _**Metrics**_ section in the main menu:

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-2.png)

# How to create

Click the button _**Create**_ above the list of existing metrics:

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-5.png)

After that the form of new metric will be opened. You need to fill it properly setting the following fields.

## Name
Defines the name of the metric.

Name can contain any symbols, but we recommend dividing parts of the name using symbol **slash (/)** so the final name has the form like `folder_1/folder_2/.../folder_n/name`. If you do this, metrics will be grouped by "folders" in the [list](#list-of-metrics).

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-6.png)
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-7.png)
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-8.png)
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-9.png)

## Terminal stage
Name of the stage of which output dataset becomes a result of this metric.

## Variables

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-10.png)

Variables are input parameters of request. You can read their values inside metric queries and make your metrics reusable for different input values.

Variables allow you to create more interactive and dynamic metrics. Instead of hard-coding things like project or teams names in your metric queries, you can use variables in their place.
Metric can have any number of variables. Initially it has two preset variables `datetime_from` and `datetime_to` which will be automatically set to chosen dates if metric is used on dashboard.

Also, variables are displayed as dropdown lists at the top of the [dashboard](https://github.com/panaetov/captain-bridge/wiki/Dashboards#defining-variables) containing metric. These dropdowns make it easy to change the data being displayed in your dashboard.

### How to use variables with [query](#query) action.
To access the variable `name-of-variable` you may put text `$$name-of-variable` in the body of query. During calculation this text will be replaced with the value of variable `name-of-variable`.

For instance,

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-11.png)

### How to use variables with [RPC](#rpc) action.
Variables' values are sent with HTTP request in json body. See [openapi specification](#openapi-specification-of-endpoint) of requests.

### How to use variables with [PYTHON](#python) action.
Variables' values will be available through global SCOPE variable.

For instance, look at how print values of variables:
```
for variable_name, variable_value in SCOPE.items():
    print(f"{variable_name} = {variable_value}")
```

## Stages
Calculation of request can be splited to several stages for simplicity of debugging similar to how the aggregation works in mongo ([Aggregation Operations](https://www.mongodb.com/docs/current/aggregation/)).

Every stage has a name. Stage accepts arbitrary number of input datasets and transforms them to one result dataset.

One of the stages must be marked as terminal. Output dataset of terminal stage becomes a result of this metric.
 
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/stages-principle-2.png)

### Name
Name of stage. Name must be unique among other names of stages.


### Inputs
Stage needs input data. You can specify any quantity of such datasets.
Input can be
* mongo collection created by [indexing](https://github.com/panaetov/captain-bridge/wiki/Indexed-data),
* resulted dataset of another stage of the same metric.

### Action type
Action type specify what operation will be applied to input datasets. Action type can be:

#### **query**

Stage will apply mongo [aggregation pipeline](https://www.mongodb.com/docs/current/core/aggregation-pipeline/) to input dataset. 

In example bellow stage will filter all issues created during chosen period:
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-12.png)
**Remember**: if you use action type `query`, then you can specify only one input, otherwise system does not give any  guarantees to what input query will be applied.


#### **rpc**

Stage will call specified URL sending input datasets and interpreting response as a resulted dataset.

In the example bellow stage will send all filtered issues from previous stage to endpoint using HTTP
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-13.png)

##### Openapi specification of endpoint:

```
openapi: 3.0.0
info:
  title: RPC action specification
  version: 1.0.0
paths:
  /your-plugin-path:
    post:
      summary: 
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Body'
        required: true
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema: {}
components:
  schemas:
    Body:
      properties:
        inputs:
          type: object
          title: Inputs
        variables:
          type: object
          title: Variables
        datetime_from:
          type: string
          format: date-time
          title: Datetime From
        datetime_to:
          type: string
          format: date-time
          title: Datetime To
      type: object
      required:
        - inputs
        - variables
        - datetime_from
        - datetime_to
      title: Body
```

#### **python**

Stage will run python code. Input datasets can be accessed via global variable INPUTS.
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-14.png)

### Debug
Button "Show result of this stage" prints logs and result of opened stage so you can debug your request. 

![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-15.png)
![](https://github.com/panaetov/captain-bridge-wiki/blob/main/metrics-17.png)

