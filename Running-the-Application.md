
## Dependencies
### Software
- [Node.js](https://nodejs.org/en/)
- [Go](https://golang.org/)
- [Docker](https://docs.docker.com/)
### Editors
These are not required, but recommended if you are unsure of what you are doing
- [VS Code](https://code.visualstudio.com/download)
- [pgAdmin 4](https://www.pgadmin.org/)

## Running the Application

### Database
First, download PostgreSQL via Docker:  

`docker pull postgres`.

Now create a directory to serve as the local host mount point for Postgres data files:  

`mkdir -p ~/docker/volumes/postgres`

Run the Postgres local server by running the following command:

`docker run --rm --name pg-flowthru --env-file ./database/env.list -d -p 5432:5432 -v $HOME/docker/volumes/postgres:/var/lib/postgresql/data  postgres`

Now import the SQL file to assemble the database's tables by running the command:

`docker container exec -i pg-flowthru psql -U flowthru_user flowthru_db < ./database/flowthru_tables.sql`

To view the tables, launch pgAdmin.

### API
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