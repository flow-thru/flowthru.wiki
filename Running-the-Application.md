
## Dependencies
### Software
- [Node.js](https://nodejs.org/en/)
- [Go](https://golang.org/)
- [Docker](https://docs.docker.com/)
### Editors
These are not required, but recommended if you are unsure of what you are doing
- [VS Code](https://code.visualstudio.com/download)
- [pgAdmin 4](https://www.pgadmin.org/)
- [Postman](https://www.getpostman.com/)

## Running the Application

All instructions assume you are in the directory where you cloned the Flowthru repository

### Database
First, download PostgreSQL via Docker:  

`docker pull postgres`

Now create a directory to serve as the local host mount point for Postgres data files:  

`mkdir -p ~/docker/volumes/postgres`

Run the Postgres local server by running the following command:

```
docker run --rm -d --name pg-flowthru \
    --env-file ./database/env.list \
    -p 5432:5432 \
    -v $HOME/docker/volumes/postgres:/var/lib/postgresql/data \
    -v $PWD/database/init-user.sql:/docker-entrypoint-initdb.d/init-user.sql postgres
```

Wait 30 seconds for the server to start, then import the SQL file to assemble the database's tables by running the command:

```
docker container exec \
    -i pg-flowthru \
    psql -U flowthru_user flowthru_db < $PWD/database/init_tables.sql
```

To view the tables, launch pgAdmin, right click `Servers` > `Create` > `Server...`

Under General fill in the following:
* **`Name`**: flowthru

Under Connection, fill in the following:
* **`Host name/address`**: localhost
* **`Port`**: 5432
* **`Username`**: flowthru_user
* **`Password`**: flowthru

You can view the tables under `Servers` > `flowthru` > `Databases` > `flowthru_db` > `Schemas` > `public` > `Tables` on the sidebar.

### API

In the Terminal, run
* `cd server` to change to the server directory
* `go run cmd/flowthru-server/main.go` to start the server application 

The server application will be running on http://localhost:5000

### Front End

In the Terminal, run
* `cd client` to change to the client directory
* `npm install` to install all of the Node dependencies 
* `npm start` to the client application

The client application will be running on http://localhost:3000