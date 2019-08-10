## Layers
flowthru follows the structure of a [multilayer architecture](https://en.wikipedia.org/wiki/Multitier_architecture). Specifically, it consists of:
- Presentation Layer
- Service Layer
- Business Logic Layer
- Data Access Layer

![](https://github.com/flow-thru/devops-design/blob/master/architecture/app.png)

### Presentation Layer
The presentation layer serves the purpose of providing the client's browser with the webpage and information. This information can include upcoming events, organization information, etc. and is obtained via the service layer

It utilizes React and the source code can be found in the [`client`](https://github.com/flow-thru/flowthru/tree/master/client) directory of the application.

### Service Layer
The service layer is what allows the exchange of information between the presentation layer and the business logic layer. It consists of [API endpoints](https://en.wikipedia.org/wiki/Web_API#Endpoints) that the presentation layer can send requests to in order to obtain information. 

The service layer is built using [Gorilla Mux](http://www.gorillatoolkit.org/pkg/mux) and can be found in the [`server/actions/app.go`](https://github.com/flow-thru/flowthru/blob/master/server/actions/app.go) file.

### Business Logic Layer
The business logic layer executes algorithms on data in order to ultimately provide the presentation layer with the correctly formatted data. It obtains its data from the data access layer.

The business logic layer can be found in the [`server/actions`](https://github.com/flow-thru/flowthru/tree/master/server/actions) directory

### Data Access Layer
The data access layer communicates with the database via SQL statements in order to obtain necessary data to fulfill a request. It further formats the data into structs so it can easily be handled by the business logic layer.

It utilizes [SQLX](https://github.com/jmoiron/sqlx) in order to execute SQL statements on the database. It can be found under the [`server/models`](https://github.com/flow-thru/flowthru/tree/master/server/models) directory.

## Layers in Action Example
Let's use the simple example where a button is clicked and the user is expected to see a list of events where their applied filters are taken into account. The layers work as follows:

>  Note how the layers are traversed from the **presentation layer** -> **service layer** -> **business logic layer** -> **data access layer** -> **business logic layer** -> **service layer** -> **presentation layer**

1. The **presentation layer** will display the button for the user to click. Once the user clicks the button, the presentation layer will make a request to the API endpoint `/get_events` and waits for its results.
2. This API endpoint was created from the **service layer**. The service layer mapped the `/get_events` endpoint to a function from the business logic layer called `get_filtered_events()`.
3. Since the `/get_events` endpoint is mapped to `get_filtered_events()`, the `get_filtered_events()` function in the **business logic layer** is executed upon the presentation layer's request. This function will first obtain event data  by calling a function named `get_events()` from the data access layer.
4. In the **data access layer**, the `get_events()` function will connect to the database, collect event data using SQL statements, format the event data into a data structure, and return said data structure to `generate_events()`
5. The `get_filtered_events()` function from the **business logic layer** will then continue executing and filter through the data obtained from the data access layer. This can include sorting the events so that the most relevant events are first, removing events that have already passed, etc.
6. `get_filtered_events()` then returns the filtered events to the **service layer**. The service layer then serves the request made by the presentation layer by providing the events
7. Once the events are obtained by the **presentation layer**, the presentation layer will be in charge of rendering the events on the page in a nice format