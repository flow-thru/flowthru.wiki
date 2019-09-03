
## Dependencies 
- [Git](https://git-scm.com/downloads)
- [VS Code](https://code.visualstudio.com/download)
- [Node.js](https://nodejs.org/en/)
- [Go](https://golang.org/)
- [pgAdmin](https://www.pgadmin.org/)

## Running the Application

Open the cloned repository in VS Code by clicking **File** > **Open...**  

### Back End
Create a new terminal by clicking **Terminal** > **New Terminal**

In the Terminal, run
* `cd server` to change to the server directory
* `go run cmd/flowthru-server/main.go` to start the server application 

The server application will be running on http://localhost:3000

### Front End
Create a new terminal by clicking **Terminal** > **New Terminal**

In the Terminal, run
* `cd client` to change to the client directory
* `npm install` to install all of the Node dependencies 
* `npm start` to the client application

The client application will be running on http://localhost:5000