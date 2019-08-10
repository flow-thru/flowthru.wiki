flowthru follows the structure of a [multilayer architecture](https://en.wikipedia.org/wiki/Multitier_architecture). Specifically, it consists of:
- Presentation Layer
- Service Layer
- Business Logic Layer
- Data Access Layer

![](https://github.com/flow-thru/devops-design/blob/master/architecture/app.png)

#### Presentation Layer
The presentation layer serves the purpose of providing the client's browser with the webpage and information. This information can include upcoming events, organization information, etc. and is obtained via the service layer

It utilizes React and the source code can be found in the [`client`](https://github.com/flow-thru/flowthru/tree/master/client) directory of the application.

### Service Layer
The service layer is what allows the exchange of information between the presentation layer and the business logic layer. It consists of [API endpoints](https://en.wikipedia.org/wiki/Web_API#Endpoints) that the presentation layer can send requests to in order to obtain information. 

The service layer is built using [Gorilla Mux](http://www.gorillatoolkit.org/pkg/mux) and can be found in the [app.go](https://github.com/flow-thru/flowthru/blob/master/server/actions/app.go) of the [server](https://github.com/flow-thru/flowthru/tree/master/server) directory

### Business Logic Layer
### Data Access Layer