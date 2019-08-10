There are many ways to contribute to the project: logging [bugs](https://github.com/flow-thru/flowthru/issues/new?assignees=&labels=&template=bug_report.md&title=), submitting [pull requests](https://github.com/flow-thru/flowthru/pulls), reporting [issues](https://github.com/flow-thru/flowthru/issues), and creating [suggestions](https://github.com/flow-thru/flowthru/issues/new?assignees=&labels=&template=feature_request.md&title=).

Before you contribute code, please read through [GitHub's Guide on Open Source contributions](https://opensource.guide/how-to-contribute/), flowthru's [CONTRIBUTING.md](https://github.com/flow-thru/flowthru/blob/master/CONTRIBUTING.md), and the Project Management section of the wiki. 

Once you have read through the links mentioned above, check out the [list of issues](https://github.com/flow-thru/flowthru/issues) and fork the repository to address an issue (see below for instructions on getting the project running). 

## Contributing Code
If you want to understand how flowthru works or want to debug an issue, you'll want to get the source, run it, and make modifications. 

### Dependencies 
- [Git](https://git-scm.com/downloads)
- [VS Code](https://code.visualstudio.com/download)
- [Node.js](https://nodejs.org/en/)
- [Go](https://golang.org/)
- [pgAdmin](https://www.pgadmin.org/)

### Setting Up Your Git Repository
First, [fork](https://help.github.com/en/articles/fork-a-repo) the flowthru repository. You can fork using [this link](https://github.com/flow-thru/flowthru/fork). 

Clone your forked repository by running the command:  
`git clone https://github.com/<USER_NAME>/flowthru.git`   
where <USER_NAME> is replaced with your GitHub username

Configure your git repository to have access to the official repository by running:  
`git remote add official https://github.com/flow-thru/flowthru.git`

If you ever need to sync your forked repository with the official repository, run the commands:
  1. `git fetch official`
  2. `git merge official/master`

You are now set to make changes to the codebase. If you plan on contributing significant changes, please discuss with the assignee of the issue first before starting to work on the issue. 

### Submitting Your Changes
Once you have applied changes to your fork, submit a pull request for a code review. Mention the issue number and link it when creating a pull request.

## Running the Application
Open the cloned repository in VS Code by clicking **File** > **Open...**  

### Back End
Create a new terminal by clicking **Terminal** > **New Terminal**

In the Terminal, run `cd server` to change to the server directory.

Start the server application with the command `go run main.go`

The server application will be running on http://localhost:3000

### Front End
Create a new terminal by clicking **Terminal** > **New Terminal**

In the Terminal, run `cd client` to change to the client directory.

Run the command `npm install` to install all of the Node dependencies.  

Start the client application with the command `npm start`.  

The client application will be running on http://localhost:5000