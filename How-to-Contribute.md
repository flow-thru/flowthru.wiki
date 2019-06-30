There are many ways to contribute to the project: logging bugs, submitting pull requests, reporting issues, and creating suggestions.

After cloning and building the milestone branch, check out the issues list. If you are contributing significant changes, please discuss with the assignee of the issue first before starting to work on the issue. Mention the issue number and link it when creating a pull request.

## Teams
Development performed on flowthru is split up into 4 different categories: front-end, back-end, databases, and devOps. Upon developing for these categories, it is important to keep security in mind.

In order to organize and to carry out development done in these categories, the flowthru GitHub organization has five teams to accomplish this:

#### Front-end
- Develops the client side of the application

#### Back-end
- Develops the server side of the application

#### Databases
- Designs and configures relational and non-relational data store models 

#### DevOps
- Manages servers, development pipelines, and deployment pipelines

#### Security
- Oversees development to ensure a secure and stable application

Refer to the [Toolchain](https://github.com/flow-thru/flowthru/wiki/Toolchain) Wiki Page if you would like to see which technologies are being utilized for each category.

If you would like to join one of these teams, please contact an administrator. Please note that it is not required for one to be in a team in order to contribute. Anyone who has read the [code of conduct](https://github.com/flow-thru/flowthru/blob/master/CODE_OF_CONDUCT.md) and the [contributing](https://github.com/flow-thru/flowthru/blob/master/CONTRIBUTING.md) page is allowed to contribute to the codebase. The formation of these teams is solely for organizational sake.

## Debugging and Running 
If you want to understand how flowthru works or want to debug an issue, you'll want to get the source, run it, and make modifications locally. 

### Dependencies 
- [Git](https://git-scm.com/downloads)
- [VS Code](https://code.visualstudio.com/download)
- [Node.js](https://nodejs.org/en/)
- [Docker](https://docs.docker.com/)

### Debug and Run Node Application
Clone the repository by running the command `git clone https://github.com/flow-thru/flow.git`  

Open the cloned repository in VS Code by clicking **File** > **Open...**  

Create a new terminal by clicking **Terminal** > **New Terminal**

In the Terminal, run the command `npm install` to install all of the Node dependencies.  

You can run the application in:
- Development mode: `npm run dev`
- Production mode: `npm run deploy`
- Test mode: `npm run test`

View the application by visiting `localhost:8080` in your browser

### Debug and Run Complete Application
Clone the repository by running the command `git clone https://github.com/flow-thru/flow.git`  

Open the cloned repository in VS Code by clicking **File** > **Open...**  

Create a new terminal by clicking **Terminal** > **New Terminal**

In the Terminal, run the command `docker build -t flow-node .` to build the Docker image.  

You can run the application in:
- Development mode: `docker run -p 8080:8080 -v $(pwd):/home/node/usr/src/app flow-node npm run dev`
- Production mode: `docker run -p 8080:8080 -v $(pwd):/home/node/usr/src/app flow-node npm run deploy`
- Test mode: `docker run -p 8080:8080 -v $(pwd):/home/node/usr/src/app flow-node npm run test`  

View the application by visiting `localhost:8080` in your browser

### Modes
