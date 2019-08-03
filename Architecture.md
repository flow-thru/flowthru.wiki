flowthru follows the structure of a [multilayer architecture](https://en.wikipedia.org/wiki/Multitier_architecture). Specifically, it consists of:
- Presentation Layer
- Service Layer
- Business Logic Layer
- Data Access Layer

![](https://github.com/flow-thru/devops-design/blob/master/architecture/app.png)

#### Presentation Layer
The presentation layer serves the purpose of providing the client's browser with the webpage and information delivered form the service layer. This information can include upcoming events, organization information, etc.

It utilizes React and the source code can be found in the [`client`](https://github.com/flow-thru/flowthru/tree/master/client) directory of the application.