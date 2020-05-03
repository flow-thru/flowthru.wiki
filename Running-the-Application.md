All commands must be ran at the root directory

## Web App
#### Prerequisites
- [Node.js](https://nodejs.org/en/)

#### Running
```shell
$ make web-app-run  # Run the application
```

## Backend
#### Prerequisites
- [Go 1.14](https://golang.org/dl/)
- [Docker](https://www.docker.com/get-started)

#### Run Database
```shell
$ make database-build  # Create the database
$ make database-run    # Run the database
$ make database-stop   # Stop the database
$ make database-remove # Delete the database from your system
```

#### Run Backend
```shell
# Database has to be built and running
$ make backend-run     # Start the backend
```

## Extra
See [MakeFile](https://github.com/flow-thru/flowthru/blob/master/makefile) for more commands
