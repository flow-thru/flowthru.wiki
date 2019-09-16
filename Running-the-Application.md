
## Dependencies
### Software
- [Node.js](https://nodejs.org/en/)
- [Go](https://golang.org/)
- [PostgreSQL 11](https://www.postgresql.org/download/)
### Editors
These are not required, but recommended
- [VS Code](https://code.visualstudio.com/download)
- [pgAdmin 4](https://www.pgadmin.org/)

## Running the Application

### Back End

#### Database
First, start your PostgreSQL server (this process will vary depending on the operating you are running) and launch pgAdmin.

On pgAdmin, right click `Servers` on the sidebar and click `Create` > `Server`.

Under General, fill the following fields:
* **`Name`**: flowthru

Under Connection, fill the following fields:
* **`Host name/address`**: localhost
* **`Port`**: 5432

Fill the **`Username`** with a valid role on your PostgreSQL server and click **`Save`**.

On the sidebar, right click **`Databases`** and click **`Create`** > **`Database...`**. Name the database 'flowthru'.

Right click the newly created database and click `Restore`.

Under General, for the `Filename` field, set 

#### API
Open the cloned repository in VS Code by clicking **File** > **Open...**  

Create a new terminal by clicking **Terminal** > **New Terminal**

In the Terminal, run
* `cd server` to change to the server directory
* `go run cmd/flowthru-server/main.go` to start the server application 

The server application will be running on http://localhost:5000

### Front End
Create a new terminal by clicking **Terminal** > **New Terminal**

In the Terminal, run
* `cd client` to change to the client directory
* `npm install` to install all of the Node dependencies 
* `npm start` to the client application

The client application will be running on http://localhost:3000